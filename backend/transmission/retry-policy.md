# Component Spec: Retry Policy

> **Spec ID:** SDK-006.5
> **Parent Module:** SDK-006 (Transmission)
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** T6 (Transport Contract), T23 (Transport Implementation) — retry subsystem

---

## 1. Responsibility

**Does:**

- Decide, after each failed transmission attempt, whether another attempt should be made and how long to wait before making it.
- Classify errors into retryable and non-retryable categories so the `TransmissionActor` can distinguish transient network faults from permanent server rejections.
- Compute an exponentially growing wait duration capped at a configurable ceiling and randomised with ±10% jitter to prevent thundering-herd pile-ups when multiple SDK instances retry simultaneously.
- Expose a clean, injectable protocol boundary (`RetryPolicy`) so tests can replace the default policy with a deterministic stub without touching `NetworkTransport` internals.

**Does not:**

- Track per-payload attempt state — the `TransmissionActor` is responsible for counting attempts and passing the count into `nextDelay(attempt:error:)`.
- Handle HTTP 429 rate-limit backoff — that responsibility belongs exclusively to `RateLimiter` / `HTTPRateLimiter`. When a `.rateLimited` error is passed in, `RetryPolicy` returns `nil` immediately, signalling that the caller should hand off to `RateLimiter`.
- Schedule or execute the delay itself — the policy only returns a `Duration`; the `TransmissionActor` is responsible for sleeping (`Task.sleep(for:)`) before the next attempt.
- Know anything about payload content, session state, or plugin identity.

---

## 2. Public Interface

```swift
import Foundation

// MARK: - RetryPolicy

/// A strategy that, given a 1-based attempt number and the error that caused
/// the failure, returns the duration the caller should wait before making the
/// next attempt, or `nil` if no further attempts should be made.
///
/// Conforming types must be `Sendable` because `TransmissionActor` calls
/// `nextDelay(attempt:error:)` from its isolated executor, and the policy
/// instance is stored as a `let` constant that may be shared across actors.
public protocol RetryPolicy: Sendable {

    /// Returns the delay to wait before attempt `attempt + 1`, or `nil` if
    /// transmission should be abandoned.
    ///
    /// - Parameters:
    ///   - attempt: The 1-based index of the attempt that just failed.
    ///              `attempt == 1` means the first try failed.
    ///              `attempt == maxAttempts` means the last allowed try failed.
    ///   - error:   The error produced by the failed attempt.
    /// - Returns:   A positive `Duration` to wait before retrying, or `nil`
    ///              to abandon transmission permanently.
    func nextDelay(attempt: Int, error: Error) -> Duration?
}

// MARK: - ExponentialBackoffRetryPolicy

/// Default `RetryPolicy` implementation using exponential backoff with jitter.
///
/// **Delay formula:**
/// ```
/// rawDelay  = min(baseDelay * 2^(attempt - 1), maxDelay)
/// jitter    = Double.random(in: 0.9...1.1)
/// finalDelay = min(rawDelay * jitter, maxDelay)
/// ```
///
/// **Error classification:**
/// - Permanent failures (4xx except 429, encoding errors) → `nil` immediately.
/// - Rate-limit errors → `nil` immediately (routed to `RateLimiter` instead).
/// - Network errors, 5xx, WAL write failures → retryable up to `maxAttempts`.
/// - Unknown errors → retried by default (fail-safe).
///
/// **Value semantics:** `ExponentialBackoffRetryPolicy` is a `struct`.
/// It is lightweight (~24 bytes), copyable, and carries no mutable state.
/// Each call to `nextDelay` is a pure function of its inputs plus the system
/// PRNG for jitter; there is no shared mutable state.
///
/// **Concurrency:** Safe to call from any Swift Concurrency context.
/// `Double.random(in:)` uses a thread-safe system PRNG on all Apple platforms.
public struct ExponentialBackoffRetryPolicy: RetryPolicy, Sendable {

    // MARK: Stored properties

    /// Maximum number of attempts before giving up.
    ///
    /// When `attempt > maxAttempts`, `nextDelay` returns `nil`.
    /// Default: `3`.
    public let maxAttempts: Int

    /// Base delay for attempt 1.
    ///
    /// Subsequent attempts double this value: attempt 2 waits `2 * baseDelay`,
    /// attempt 3 waits `4 * baseDelay`, and so on (before jitter and capping).
    /// Default: `.seconds(1)`.
    public let baseDelay: Duration

    /// Hard ceiling on any single delay, applied before jitter.
    ///
    /// Even after jitter is applied the result is clamped to this value to
    /// prevent the jitter multiplier (up to 1.1) from pushing the delay above
    /// an intended ceiling. Default: `.seconds(30)`.
    public let maxDelay: Duration

    // MARK: Initialiser

    /// Creates a new policy with the supplied parameters.
    ///
    /// - Parameters:
    ///   - maxAttempts: Maximum number of attempts. Must be ≥ 1.
    ///                  Passing 0 is treated defensively as 1 (one attempt
    ///                  is always made before consulting the policy).
    ///   - baseDelay:   Base delay for the first retry.
    ///   - maxDelay:    Maximum delay for any single retry.
    public init(
        maxAttempts: Int = 3,
        baseDelay: Duration = .seconds(1),
        maxDelay: Duration = .seconds(30)
    ) {
        self.maxAttempts = max(maxAttempts, 1)
        self.baseDelay   = baseDelay
        self.maxDelay    = maxDelay
    }

    // MARK: RetryPolicy conformance

    /// Returns the jittered exponential delay for the next retry attempt,
    /// or `nil` if transmission should be permanently abandoned.
    ///
    /// **Decision order:**
    /// 1. If `attempt > maxAttempts` → `nil` (budget exhausted).
    /// 2. If `attempt <= 0` → treat as `1` (defensive guard against
    ///    misbehaving callers; still evaluates error classification).
    /// 3. Classify `error` via `isRetryable(_:)`:
    ///    - Non-retryable → `nil`.
    ///    - Retryable → continue.
    /// 4. Compute `rawDelay = baseDelay * 2^(attempt - 1)`.
    /// 5. Cap: `cappedDelay = min(rawDelay, maxDelay)`.
    /// 6. Jitter: `finalDelay = min(cappedDelay * Double.random(in: 0.9...1.1), maxDelay)`.
    /// 7. Return `finalDelay`.
    public func nextDelay(attempt: Int, error: Error) -> Duration? {
        let safeAttempt = max(attempt, 1)

        guard safeAttempt <= maxAttempts else { return nil }
        guard isRetryable(error) else { return nil }

        // Compute raw delay as seconds (Double) for precision during
        // multiplication. Duration arithmetic with large exponents can
        // overflow integer nanosecond representations.
        let baseSeconds = baseDelay.toSeconds()
        let maxSeconds  = maxDelay.toSeconds()

        let exponent   = Double(safeAttempt - 1)
        let rawSeconds = baseSeconds * pow(2.0, exponent)
        let capped     = min(rawSeconds, maxSeconds)

        let jitterFactor  = Double.random(in: 0.9...1.1)
        let jitteredSeconds = min(capped * jitterFactor, maxSeconds)

        return .seconds(jitteredSeconds)
    }

    // MARK: Private helpers

    /// Returns `true` when `error` represents a condition that may resolve
    /// on its own and is therefore worth retrying.
    ///
    /// Classification rules (evaluated in order):
    ///
    /// | Error | Retryable | Rationale |
    /// |---|---|---|
    /// | `TransportError.permanentHTTPError` | No | 4xx: server will always reject this payload |
    /// | `TransportError.encodingFailed` | No | Payload is malformed; re-encoding will produce the same result |
    /// | `TransportError.maxRetriesExceeded` | No | Already exhausted; do not double-count |
    /// | `TransportError.rateLimited` | No | Routed to `RateLimiter`; RetryPolicy must not override it |
    /// | `TransportError.walWriteFailed` | Yes | WAL failure does not prevent a retry of the network upload |
    /// | `URLError` where `code == .cancelled` | No | Explicit cancellation is intentional |
    /// | Any other `URLError` | Yes | Timeout, connectivity, DNS — all transient |
    /// | Unknown `Error` types | Yes | Fail-safe: unknown errors are assumed transient |
    private func isRetryable(_ error: Error) -> Bool {
        if let transportError = error as? TransportError {
            switch transportError {
            case .permanentHTTPError, .encodingFailed, .maxRetriesExceeded:
                return false
            case .rateLimited:
                // RateLimiter is responsible for this case; do not retry
                // through the backoff path.
                return false
            case .walWriteFailed:
                // WAL failure is a persistence concern, not a transmission
                // concern. The upload can still be attempted.
                return true
            }
        }

        if let urlError = error as? URLError {
            // .cancelled is an explicit stop signal; everything else
            // (timeouts, connectivity, DNS resolution) is transient.
            return urlError.code != .cancelled
        }

        // Default: retry unknown error types. This is intentionally
        // conservative — a missed retry on a transient error is more
        // harmful than an extra attempt on a permanent one, because
        // permanent errors are ultimately gated by `maxAttempts` anyway.
        return true
    }
}

// MARK: - Duration convenience (iOS 13–15 compatibility shim)

private extension Duration {
    /// Returns the duration as a `Double` number of seconds.
    ///
    /// `Duration` stores time as `(seconds: Int64, attoseconds: Int64)`.
    /// Converting to `Double` is sufficient for jitter arithmetic; the
    /// precision loss at nanosecond granularity is irrelevant for backoff
    /// delays in the 1–30 second range.
    func toSeconds() -> Double {
        let components = self.components
        return Double(components.seconds)
            + Double(components.attoseconds) * 1e-18
    }
}
```

> **Note on iOS 13–15 compatibility.** `Duration` is a Swift 5.7 type, available
> on iOS 16+. If the SDK must support iOS 13–15, the internal arithmetic should
> use `TimeInterval` (`Double`, seconds) throughout, and the public API should
> expose `TimeInterval`-returning overloads or use a type alias. The
> `RetryPolicy` protocol itself could be defined with `TimeInterval?` return type
> for that deployment range, with a bridging wrapper when running on iOS 16+.
> The current spec targets iOS 16+ as the baseline for Swift Concurrency
> (`actor`, `async/await`) which is already required by `TransmissionActor`.
> See Section 8 for a concrete iOS 13 fallback pattern.

---

## 3. Dependencies

| Dependency | Kind | Direction | Purpose |
|---|---|---|---|
| `TransportError` (SDK-006, same module) | `enum` | Inbound | Provides typed error cases for classification in `isRetryable(_:)` |
| `Foundation.URLError` | System framework | Inbound | Provides `URLError.Code` for network error classification |
| `Swift.Duration` | Standard library (Swift 5.7+, iOS 16+) | Used internally | Return type of `nextDelay`; used for `baseDelay` and `maxDelay` stored properties |
| `Swift.Double.random(in:)` | Standard library | Used internally | System PRNG for jitter factor computation |
| `RateLimiter` (SDK-006, same module) | Protocol | Coordinate boundary — no direct call | `RetryPolicy` deliberately does NOT call `RateLimiter`; it only classifies `.rateLimited` as non-retryable so `TransmissionActor` can route to `RateLimiter` instead |

No third-party dependencies. No cross-module imports beyond `Foundation`.

---

## 4. Data Flow

The following describes the decision path for a single call to `nextDelay(attempt:error:)`.

```
TransmissionActor
  │
  │  upload attempt N fails with `error`
  │
  ▼
RetryPolicy.nextDelay(attempt: N, error: error)
  │
  ├─ attempt > maxAttempts?
  │     YES → return nil  ──────────────────────────────────► TransmissionActor
  │     NO  → continue                                           abandons payload,
  │                                                              emits .permanentFailure
  ├─ isRetryable(error)?
  │     NO  → return nil  ──────────────────────────────────► (same as above)
  │     YES → continue
  │
  ├─ compute rawDelay
  │     rawDelay = baseDelay * 2^(attempt - 1)
  │
  ├─ cap rawDelay
  │     cappedDelay = min(rawDelay, maxDelay)
  │
  ├─ apply jitter
  │     jitterFactor  = Double.random(in: 0.9...1.1)
  │     finalDelay    = min(cappedDelay * jitterFactor, maxDelay)
  │
  └─ return Duration(finalDelay)  ────────────────────────► TransmissionActor
                                                              calls Task.sleep(for: finalDelay)
                                                              then retries upload
```

**Error classification sub-flow inside `isRetryable(_:)`:**

```
error
  │
  ├─ is TransportError?
  │     .permanentHTTPError  → false
  │     .encodingFailed      → false
  │     .maxRetriesExceeded  → false
  │     .rateLimited         → false  (RateLimiter's responsibility)
  │     .walWriteFailed      → true
  │
  ├─ is URLError?
  │     .cancelled           → false
  │     any other code       → true
  │
  └─ unknown type            → true   (fail-safe default)
```

**Caller integration sketch (`TransmissionActor`):**

```swift
// Inside TransmissionActor.drainAndUpload()
var attempt = 0
while true {
    attempt += 1
    do {
        try await upload(batch)
        break  // success
    } catch {
        if let delay = retryPolicy.nextDelay(attempt: attempt, error: error) {
            try await Task.sleep(for: delay)
            // loop and retry
        } else {
            // permanent failure — drop payload, remove from WAL
            break
        }
    }
}
```

---

## 5. Error Handling

The table below describes how `nextDelay(attempt:error:)` responds to every meaningful input combination.

| Input condition | Return value | Notes |
|---|---|---|
| `attempt <= 0` | Delay for attempt 1 (if error is retryable) | Defensive guard; `safeAttempt = max(attempt, 1)` |
| `attempt == 1`, retryable error | `~baseDelay ± 10%` | First retry delay |
| `attempt == 2`, retryable error | `~2 * baseDelay ± 10%` | Second retry delay |
| `attempt == 3`, retryable error | `~4 * baseDelay ± 10%` | Third retry delay (last with defaults) |
| `attempt > maxAttempts` | `nil` | Budget exhausted; caller emits `.permanentFailure` |
| `TransportError.permanentHTTPError` (any attempt) | `nil` | HTTP 4xx (non-429) is never transient |
| `TransportError.encodingFailed` (any attempt) | `nil` | Malformed payload; re-encoding cannot fix it |
| `TransportError.maxRetriesExceeded` (any attempt) | `nil` | Prevents double-counting; policy defers to attempt budget |
| `TransportError.rateLimited` (any attempt) | `nil` | `RateLimiter` owns this path; `RetryPolicy` steps aside |
| `TransportError.walWriteFailed` (any attempt within budget) | Positive delay | WAL failure is storage-side; the network upload is still worth retrying |
| `URLError.cancelled` (any attempt) | `nil` | Explicit cancellation is intentional; do not retry |
| Any other `URLError` (within budget) | Positive delay | Transient: timeout, DNS, connectivity loss |
| Unknown `Error` type (within budget) | Positive delay | Fail-safe: assumed transient; gated by `maxAttempts` |

---

## 6. Threading & Concurrency

- `ExponentialBackoffRetryPolicy` is a `struct` with only `let` stored properties of types `Int` and `Duration`, both of which are `Sendable`. The struct is therefore `Sendable` by construction and the compiler can verify this automatically (no `@unchecked Sendable` needed).

- `nextDelay(attempt:error:)` is a synchronous, non-mutating function. It may be called from any Swift Concurrency context, including `TransmissionActor`'s isolated executor, `@MainActor`, or an unstructured `Task`.

- `Double.random(in:)` internally uses a per-thread PRNG seeded by the OS on all Apple platforms (Swift runtime uses `arc4random` on Darwin). It does not require external synchronisation and is safe to call concurrently from multiple tasks.

- Because `nextDelay` carries no state, the same `ExponentialBackoffRetryPolicy` instance can be shared across multiple `NetworkTransport` instances (e.g., if the SDK is configured with multiple endpoints) without any synchronisation overhead.

- The `RetryPolicy` protocol itself imposes only `Sendable` conformance. A custom implementation backed by mutable state (e.g., an adaptive policy that learns from historical failure patterns) must provide its own synchronisation, typically via an `actor`-based wrapper or `NSLock`.

---

## 7. Performance Constraints

| Metric | Budget | Notes |
|---|---|---|
| `nextDelay` wall-clock time | < 0.01 ms | Pure arithmetic: one `pow`, one `min`, one `random`, zero allocations |
| Memory footprint per instance | ~24 bytes | Two `Duration` values (16 bytes each = 32 bytes total for attoseconds + seconds pair × 2) + one `Int` (8 bytes). Actual layout may be 40 bytes with padding; negligible regardless |
| Allocations per call | 0 | No heap allocation; all arithmetic on stack values |
| Call frequency | Bounded by `maxAttempts` × number of concurrent uploads | With default `maxAttempts = 3` and `maxBatchSize = 50`, the maximum call rate is 150 calls per flush cycle — negligible |

---

## 8. Platform-Specific Notes

### Duration vs. TimeInterval (iOS 13–15 support)

`Swift.Duration` requires Swift 5.7 and iOS 16. The `actor` keyword and `async/await` require Swift 5.5 and iOS 15. If the SDK minimum deployment target is iOS 13 (as noted in `00-shared-types.md`), the following adjustments are required:

**Option A — Minimum target iOS 16 (recommended for v2):**
Use `Duration` throughout. No workaround needed. `TransmissionActor` already uses Swift Concurrency, which itself requires iOS 15+; bumping to iOS 16 is a small additional constraint.

**Option B — Support iOS 13–15 with TimeInterval shim:**
Redefine the protocol and struct using `TimeInterval` (a `Double` measuring seconds):

```swift
// iOS 13-compatible variant
public protocol RetryPolicy: Sendable {
    func nextDelay(attempt: Int, error: Error) -> TimeInterval?
}

public struct ExponentialBackoffRetryPolicy: RetryPolicy, Sendable {
    public let maxAttempts: Int
    public let baseDelay: TimeInterval    // seconds
    public let maxDelay: TimeInterval     // seconds

    public init(
        maxAttempts: Int = 3,
        baseDelay: TimeInterval = 1.0,
        maxDelay: TimeInterval = 30.0
    )

    public func nextDelay(attempt: Int, error: Error) -> TimeInterval?
}

// At the call site in TransmissionActor, bridge TimeInterval → Duration:
if let delaySeconds = retryPolicy.nextDelay(attempt: attempt, error: error) {
    try await Task.sleep(for: .seconds(delaySeconds))   // iOS 16+
    // or on iOS 15:
    try await Task.sleep(nanoseconds: UInt64(delaySeconds * 1_000_000_000))
}
```

**Recommendation:** Target iOS 16+ for SDK v2. The `actor`-based `TransmissionActor` and background URLSession reconciliation both work best with the full Swift Concurrency model that ships complete on iOS 16. See Open Question #OQ-1 for team sign-off.

### Double.random(in:) availability

`Double.random(in:)` was introduced in Swift 4.2 (Xcode 10, iOS 8+) and is available on all iOS versions the SDK will ever target. No availability guards are needed.

### pow(_:_:) for exponent computation

`Foundation.pow(_:_:)` is available on all Apple platforms. For the small integer exponents used here (0, 1, 2 with default `maxAttempts = 3`), a direct multiplication loop is an equivalent and marginally faster alternative if the team prefers to avoid `Foundation` in this file:

```swift
// Foundation-free alternative to pow(2.0, exponent):
var multiplier = 1.0
for _ in 0..<(safeAttempt - 1) { multiplier *= 2.0 }
let rawSeconds = baseSeconds * multiplier
```

---

## 9. Testing Contract

### Mockable boundaries

`RetryPolicy` is injected into `NetworkTransport` (and stored by `TransmissionActor`) as `any RetryPolicy`. Any conforming type can be substituted in tests without recompiling `NetworkTransport`.

**Minimal test stub:**

```swift
/// Returns a fixed delay for every retryable error, or nil for permanent ones.
struct StubRetryPolicy: RetryPolicy {
    let fixedDelay: Duration?   // nil = "never retry"

    func nextDelay(attempt: Int, error: Error) -> Duration? {
        fixedDelay
    }
}

// Usage in transport unit tests:
let transport = NetworkTransport(
    configuration: config,
    walStore: InMemoryWALStore(),
    rateLimiter: StubRateLimiter(),
    retryPolicy: StubRetryPolicy(fixedDelay: .milliseconds(10))
)
```

**Controlled-jitter test subclass pattern:**

When testing `ExponentialBackoffRetryPolicy` itself (rather than `TransmissionActor` behaviour), jitter makes exact delay assertions fragile. Use the bounds from the table in Section 9.3 rather than exact values, or refactor jitter into an injectable closure:

```swift
// Testable variant with injectable random source
public struct ExponentialBackoffRetryPolicy: RetryPolicy, Sendable {
    // ...existing properties...
    internal var randomSource: @Sendable (ClosedRange<Double>) -> Double
        = { range in Double.random(in: range) }

    func nextDelay(attempt: Int, error: Error) -> Duration? {
        // ...same logic, using self.randomSource(0.9...1.1)...
    }
}

// In tests: inject a deterministic source
var policy = ExponentialBackoffRetryPolicy()
policy.randomSource = { _ in 1.0 }   // no jitter — exact delay assertions are safe
```

### Delay schedule reference table (defaults: base = 1 s, max = 30 s, jitter = ±10%)

| Attempt | Raw delay | Min (jitter –10%) | Max (jitter +10%) | Notes |
|---|---|---|---|---|
| 1 | 1.000 s | 0.900 s | 1.100 s | `1 * 2^0 = 1 s` |
| 2 | 2.000 s | 1.800 s | 2.200 s | `1 * 2^1 = 2 s` |
| 3 | 4.000 s | 3.600 s | 4.400 s | `1 * 2^2 = 4 s` |
| 4+ | — | — | — | `attempt > maxAttempts (3)` → `nil` |

**With maxDelay capping (non-default: base = 10 s, max = 30 s, maxAttempts = 5):**

| Attempt | Raw delay | Capped raw | Min (jitter –10%) | Max (jitter +10%) |
|---|---|---|---|---|
| 1 | 10 s | 10 s | 9.0 s | 11.0 s |
| 2 | 20 s | 20 s | 18.0 s | 22.0 s |
| 3 | 40 s | 30 s | 27.0 s | 30.0 s |
| 4 | 80 s | 30 s | 27.0 s | 30.0 s |
| 5 | 160 s | 30 s | 27.0 s | 30.0 s |
| 6+ | — | — | — | `nil` |

Note: jitter is applied after capping, and then the result is clamped again to `maxDelay` to ensure the +10% overshoot never exceeds the intended ceiling.

### Test scenarios

| # | Scenario | Input | Expected output |
|---|---|---|---|
| T1 | First attempt, retryable URLError | `attempt: 1, error: URLError(.timedOut)` | `Duration` in `[0.9 s, 1.1 s]` |
| T2 | Second attempt, retryable URLError | `attempt: 2, error: URLError(.notConnectedToInternet)` | `Duration` in `[1.8 s, 2.2 s]` |
| T3 | Third attempt (last), retryable URLError | `attempt: 3, error: URLError(.timedOut)` | `Duration` in `[3.6 s, 4.4 s]` |
| T4 | Attempt beyond budget | `attempt: 4, error: URLError(.timedOut)` | `nil` |
| T5 | Permanent HTTP error, any attempt | `attempt: 1, error: TransportError.permanentHTTPError(statusCode: 400)` | `nil` |
| T6 | Encoding failure, any attempt | `attempt: 1, error: TransportError.encodingFailed(payloadID: id, underlying: e)` | `nil` |
| T7 | Rate-limited error, any attempt | `attempt: 1, error: TransportError.rateLimited(retryAfter: .seconds(60))` | `nil` |
| T8 | WAL write failure, within budget | `attempt: 2, error: TransportError.walWriteFailed(underlying: e)` | `Duration` in `[1.8 s, 2.2 s]` |
| T9 | Cancelled URLError (user-initiated) | `attempt: 1, error: URLError(.cancelled)` | `nil` |
| T10 | Unknown error type, within budget | `attempt: 1, error: MyCustomError()` | `Duration` in `[0.9 s, 1.1 s]` (fail-safe) |
| T11 | Defensive guard: attempt 0 | `attempt: 0, error: URLError(.timedOut)` | `Duration` in `[0.9 s, 1.1 s]` (treated as attempt 1) |
| T12 | Negative attempt | `attempt: -5, error: URLError(.timedOut)` | `Duration` in `[0.9 s, 1.1 s]` (treated as attempt 1) |
| T13 | maxDelay capping: large attempt count | Custom policy: `base = 10 s, max = 30 s, maxAttempts = 5`; `attempt: 3, error: URLError(.timedOut)` | `Duration` in `[27 s, 30 s]` (raw 40 s capped to 30 s before jitter; post-jitter clamped to 30 s) |
| T14 | Custom maxAttempts = 1 | `attempt: 1, error: URLError(.timedOut)` | `Duration` in `[0.9 s, 1.1 s]` |
| T15 | Custom maxAttempts = 1, second attempt | `attempt: 2, error: URLError(.timedOut)` | `nil` |
| T16 | Jitter is applied: same inputs differ over many calls | Call `nextDelay(attempt: 1, error: URLError(.timedOut))` 1000 times | Min result ≥ 0.9 s, max result ≤ 1.1 s, and not all values are identical (jitter is active) |
| T17 | `maxRetriesExceeded` error is non-retryable | `attempt: 1, error: TransportError.maxRetriesExceeded(payloadID: id)` | `nil` |

---

## 10. Open Questions

- [ ] **OQ-1 — Minimum deployment target:** Should SDK v2 target iOS 16+ (enabling `Duration` natively) or iOS 13+? If iOS 13, adopt the `TimeInterval` shim described in Section 8 and update the `RetryPolicy` protocol signature. This decision gates the public API shape.

- [ ] **OQ-2 — Configurable jitter magnitude:** Jitter is currently hardcoded at ±10%. Should `ExponentialBackoffRetryPolicy` expose a `jitterFactor: Double` parameter (e.g., defaulting to `0.1`, representing ±10%) so teams with different thundering-herd risk profiles can tune it? Adding it later is a non-breaking change (new parameter with a default value), so this can be deferred.

- [ ] **OQ-3 — Protocol method for fast rejection (`isRetryable`):** Should `RetryPolicy` expose `isRetryable(error:) -> Bool` as a protocol requirement in addition to `nextDelay`? This would allow `TransmissionActor` to make an immediate "stop, do not even compute a delay" decision without going through the full `nextDelay` path. Currently `nextDelay` returning `nil` serves this role, but a separate method could be clearer at the call site and allow `TransmissionActor` to distinguish "out of attempts" from "permanent error" without examining the `attempt` count. Counterargument: the distinction is not needed by any current caller.

- [ ] **OQ-4 — Rate-limit routing:** `RetryPolicy` currently returns `nil` for `.rateLimited` errors, delegating entirely to `RateLimiter`. This means the two subsystems are coupled by convention rather than by type. Should `TransmissionActor` gate the `RateLimiter` check before consulting `RetryPolicy`, so `RetryPolicy` never sees `.rateLimited` at all? This would be a cleaner separation of concerns. Alternatively, should `RetryPolicy` be able to optionally handle `.rateLimited` (e.g., for a custom policy that wants to merge rate-limit and backoff behaviour)?

- [ ] **OQ-5 — `maxAttempts` semantics (attempts vs. retries):** Is `maxAttempts` the total number of attempts (initial + retries) or the number of retries only? Currently it is **total attempts**: `attempt > maxAttempts` returns `nil`, so the caller makes `maxAttempts` upload tries and consults the policy `maxAttempts` times. With default `maxAttempts = 3`, there are 3 upload tries and up to 2 intervening delays. The spec should be confirmed with the team to ensure the SDK-006 parent spec and the server's expected retry behaviour align.

- [ ] **OQ-6 — HTTP 5xx classification location:** Should the Transport classify HTTP 5xx responses into a typed `TransportError` before calling `RetryPolicy`, or should `RetryPolicy` receive the raw `HTTPURLResponse` and perform its own classification? Currently HTTP 5xx errors arrive at `RetryPolicy` as `URLError` or a custom `TransportError` variant — but `TransportError` has no dedicated `.serverError(statusCode:)` case for 5xx. If the Transport converts 5xx to `TransportError.permanentHTTPError`, the policy will (incorrectly) treat all HTTP errors as permanent. A new `TransportError.transientHTTPError(statusCode: Int)` case may be needed for 5xx responses.

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial component spec derived from SDK-006 parent module spec |
