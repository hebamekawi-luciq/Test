# Component Spec: Rate Limiter

> **Spec ID:** SDK-006.6
> **Parent Module:** SDK-006 (Transmission)
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** T6 (Transport Contract), T23 (Transport Implementation) — rate limiting subsystem

---

## 1. Responsibility

**Does:** Tracks server-side HTTP 429 "Too Many Requests" responses, parses the `Retry-After` header (both numeric seconds and RFC 7231 HTTP-date formats), enforces a backoff deadline, and exposes a boolean gate (`isRateLimited`) that `TransmissionActor` polls before each upload batch to determine whether outbound requests may proceed.

**Does not:** Schedule timers, post notifications, cancel in-flight requests, manage the retry queue, interact with URLSession, or know anything about payload semantics. The rate limiter is purely a stateful guard — it records a deadline and answers whether that deadline has passed. All scheduling logic lives in `TransmissionActor`.

---

## 2. Public Interface

```swift
import Foundation

// MARK: - RateLimiter protocol

/// A thread-safe gate that tracks whether the SDK is currently subject to a
/// server-side rate-limit window and exposes the expiry deadline.
///
/// Conforming types must be `Sendable` because they are shared across
/// actor and URLSession delegate-queue boundaries.
public protocol RateLimiter: Sendable {

    /// Inspect an HTTP response. If the status code is 429, parse the
    /// `Retry-After` header and record the backoff deadline.
    /// All other status codes are a no-op.
    ///
    /// This method may be called from any thread (URLSession delegate queue).
    func processResponse(_ response: HTTPURLResponse)

    /// Returns `true` when the Transport must pause all outbound requests.
    ///
    /// Evaluated by `TransmissionActor` before every upload batch. No timer
    /// is involved — the check is purely `Date() < rateLimitExpiresAt`.
    /// Automatically returns `false` once the deadline has passed.
    var isRateLimited: Bool { get }

    /// The date/time at which the current rate-limit window expires.
    ///
    /// `nil` when no rate-limit has been recorded, or after `reset()` is
    /// called. Note: this property is NOT cleared automatically when the
    /// deadline passes — it retains the last-set value until the next
    /// `processResponse` call that updates it, or until `reset()` is called.
    var rateLimitExpiresAt: Date? { get }
}

// MARK: - HTTPRateLimiter

/// Default `RateLimiter` implementation.
///
/// Parses HTTP 429 responses and honours the `Retry-After` header in both
/// numeric-seconds and RFC 7231 HTTP-date forms. Falls back to a 60-second
/// default backoff when the header is absent or unparseable.
///
/// ## Thread Safety
/// `HTTPRateLimiter` is `@unchecked Sendable`. Its only mutable state is
/// `rateLimitExpiresAt`, which is guarded by an `NSLock`. Reads
/// (`isRateLimited`, `rateLimitExpiresAt`) occur on `TransmissionActor`'s
/// executor; writes (`processResponse`) occur on the URLSession delegate
/// queue. The lock serialises all access.
///
/// ## Edge Cases
/// - `Retry-After: 0`   → deadline is in the past; rate limit not applied.
/// - `Retry-After` is negative → treated as 0.
/// - `Retry-After` exceeds 86 400 s (24 h) → capped at 24 h; warning logged.
/// - Multiple consecutive 429 responses → deadline is only ever extended,
///   never reduced (the later of the existing and new deadline is kept).
/// - Non-429 response → no-op regardless of any `Retry-After` header present.
public final class HTTPRateLimiter: RateLimiter, @unchecked Sendable {

    // MARK: Lifecycle

    /// Creates an `HTTPRateLimiter` with no active rate-limit state.
    public init()

    // MARK: RateLimiter

    public func processResponse(_ response: HTTPURLResponse)
    public var isRateLimited: Bool { get }
    public var rateLimitExpiresAt: Date? { get }
}

// MARK: - Internal helpers (not part of public API)

extension HTTPRateLimiter {

    /// Clears the stored deadline, immediately ending any active rate-limit
    /// window. Called internally by `NetworkTransport` when the SDK is
    /// disabled or reset.
    ///
    /// - Note: This method is `internal`, not `public`. External callers
    ///   (including tests) access it only through `@testable import`.
    ///   See Open Questions §10.1 regarding whether to promote to `public`.
    internal func reset()
}
```

### Complete Implementation Reference

The following is the full implementation that an iOS engineer must produce. It is provided here so the spec is self-contained and unambiguous.

```swift
import Foundation
import os.log

public final class HTTPRateLimiter: RateLimiter, @unchecked Sendable {

    // MARK: - Constants

    private static let defaultBackoffSeconds: TimeInterval = 60
    private static let maximumBackoffSeconds: TimeInterval = 86_400  // 24 hours

    // MARK: - HTTP-date formatter (RFC 7231)
    //
    // `DateFormatter` is NOT thread-safe for mutation, but this instance is
    // created once via `static let` and never mutated after creation.
    // Reads from multiple threads are safe for this pattern.
    //
    // Format string "EEE, dd MMM yyyy HH:mm:ss zzz" matches:
    //   "Wed, 21 Oct 2015 07:28:00 GMT"
    // The en_US_POSIX locale ensures day/month names are always English
    // regardless of the user's device locale. GMT timezone is required
    // because RFC 7231 HTTP-dates are always in GMT.

    private static let httpDateFormatter: DateFormatter = {
        let f = DateFormatter()
        f.dateFormat = "EEE, dd MMM yyyy HH:mm:ss zzz"
        f.locale = Locale(identifier: "en_US_POSIX")
        f.timeZone = TimeZone(abbreviation: "GMT")
        return f
    }()

    // MARK: - Mutable state (guarded by lock)

    private let lock = NSLock()
    private var _rateLimitExpiresAt: Date?

    // MARK: - Logging

    private static let logger = Logger(
        subsystem: "com.luciq.sdk",
        category: "HTTPRateLimiter"
    )

    // MARK: - Lifecycle

    public init() {}

    // MARK: - RateLimiter

    /// Inspects `response`. If the status code is 429, parses `Retry-After`
    /// and updates the stored deadline. All other codes are a no-op.
    ///
    /// Complexity: O(1) for non-429; O(1) for numeric Retry-After;
    /// O(n) in string length for HTTP-date Retry-After (date parsing).
    public func processResponse(_ response: HTTPURLResponse) {
        guard response.statusCode == 429 else { return }

        let now = Date()
        let newDeadline = deadline(from: response, relativeTo: now)

        lock.lock()
        defer { lock.unlock() }

        // Never reduce an existing deadline from a subsequent 429 response.
        if let existing = _rateLimitExpiresAt, existing > newDeadline {
            return
        }
        _rateLimitExpiresAt = newDeadline
    }

    /// `true` iff there is a stored deadline that has not yet passed.
    ///
    /// No lock needed for `Date()` construction. The lock guards the read of
    /// `_rateLimitExpiresAt` so we get a consistent snapshot alongside the
    /// `Date()` comparison. Because `Date` is a value type, the comparison is
    /// atomic once we hold the value.
    public var isRateLimited: Bool {
        lock.lock()
        let deadline = _rateLimitExpiresAt
        lock.unlock()
        guard let deadline else { return false }
        return Date() < deadline
    }

    /// The stored expiry date. May be non-nil even when `isRateLimited` is
    /// `false` (the deadline has passed but has not been cleared).
    public var rateLimitExpiresAt: Date? {
        lock.lock()
        defer { lock.unlock() }
        return _rateLimitExpiresAt
    }

    // MARK: - Internal

    internal func reset() {
        lock.lock()
        _rateLimitExpiresAt = nil
        lock.unlock()
    }

    // MARK: - Private helpers

    /// Computes the deadline `Date` from a 429 response, applying capping
    /// and edge-case handling.
    private func deadline(
        from response: HTTPURLResponse,
        relativeTo now: Date
    ) -> Date {
        let retryAfterValue = response.value(forHTTPHeaderField: "Retry-After")

        guard let raw = retryAfterValue?.trimmingCharacters(in: .whitespaces),
              !raw.isEmpty else {
            // Header absent — use default backoff.
            return now.addingTimeInterval(Self.defaultBackoffSeconds)
        }

        let interval: TimeInterval

        if let numericSeconds = TimeInterval(raw) {
            // Numeric form: "Retry-After: 60"
            interval = numericSeconds
        } else if let httpDate = Self.httpDateFormatter.date(from: raw) {
            // HTTP-date form: "Retry-After: Wed, 21 Oct 2015 07:28:00 GMT"
            interval = httpDate.timeIntervalSince(now)
        } else {
            // Unparseable value — use default backoff.
            Self.logger.debug(
                "HTTPRateLimiter: unparseable Retry-After value '\(raw)'; " +
                "using default \(Int(Self.defaultBackoffSeconds))s backoff"
            )
            return now.addingTimeInterval(Self.defaultBackoffSeconds)
        }

        // Edge cases
        guard interval > 0 else {
            // Value is 0 or negative — deadline is already in the past.
            // Returning `now` means `isRateLimited` will immediately be false.
            return now
        }

        if interval > Self.maximumBackoffSeconds {
            Self.logger.warning(
                "HTTPRateLimiter: Retry-After \(Int(interval))s exceeds " +
                "24-hour cap; clamping to \(Int(Self.maximumBackoffSeconds))s"
            )
            return now.addingTimeInterval(Self.maximumBackoffSeconds)
        }

        return now.addingTimeInterval(interval)
    }
}
```

---

## 3. Dependencies

| Dependency | Type | Direction | Purpose |
|---|---|---|---|
| `Foundation.HTTPURLResponse` | Framework class | Inbound | Source of `statusCode` and the `Retry-After` header value |
| `Foundation.Date` | Framework struct | Internal | Represents the backoff deadline; `Date()` used for iOS 13 compatibility (see §8) |
| `Foundation.DateFormatter` | Framework class | Internal | Parses RFC 7231 HTTP-date strings; initialized once as `static let` |
| `Foundation.NSLock` | Framework class | Internal | Serialises reads and writes of `_rateLimitExpiresAt` across threads |
| `os.Logger` | Framework | Internal | Debug/warning logging for unparseable headers and capped values |
| `TransmissionActor` (SDK-006) | Internal actor | Consumer | Reads `isRateLimited` and `rateLimitExpiresAt` before each upload batch |
| `NetworkTransport` (SDK-006) | Internal class | Consumer | Injects `HTTPRateLimiter` at init; calls `reset()` on SDK disable |
| `RateLimiter` (SDK-006) | Protocol (own module) | Conforms | Public interface implemented by `HTTPRateLimiter` |

**No external (non-Apple) dependencies.**

---

## 4. Data Flow

### 4.1 429 Response Flow

```
URLSession delegate queue
  │
  │  URLSession receives HTTP 429 from server
  │
  ▼
NetworkTransport (URLSession delegate)
  │
  │  rateLimiter.processResponse(response)
  │
  ▼
HTTPRateLimiter.processResponse(_:)
  │
  ├── statusCode != 429? ──► return (no-op)
  │
  ├── Read "Retry-After" header value
  │     │
  │     ├── Absent / empty         ──► deadline = Date() + 60s (default)
  │     ├── Numeric string "60"    ──► deadline = Date() + 60s
  │     ├── HTTP-date string       ──► deadline = DateFormatter.date(from:)
  │     └── Unparseable string     ──► deadline = Date() + 60s, log debug
  │
  ├── interval <= 0?               ──► deadline = Date() (already expired)
  ├── interval > 86400s?           ──► deadline = Date() + 86400s, log warn
  │
  ├── NSLock.lock()
  │     existing > newDeadline?    ──► unlock, return (never reduce deadline)
  │     _rateLimitExpiresAt = newDeadline
  └── NSLock.unlock()
```

### 4.2 `isRateLimited` Check Flow

```
TransmissionActor executor (Swift actor)
  │
  │  rateLimiter.isRateLimited
  │
  ▼
HTTPRateLimiter.isRateLimited (getter)
  │
  ├── NSLock.lock()
  │   deadline = _rateLimitExpiresAt
  │   NSLock.unlock()
  │
  ├── deadline == nil?  ──► return false
  │
  └── return Date() < deadline
           │
           true  ──► TransmissionActor sleeps until deadline
           false ──► TransmissionActor proceeds with upload batch
```

### 4.3 `TransmissionActor` Integration

The following is the exact pattern `TransmissionActor.drainAndUpload()` uses. This snippet is provided so the rate limiter's contract is understood in context — the rate limiter itself does not contain this code.

```swift
// Inside TransmissionActor.drainAndUpload():

if rateLimiter.isRateLimited {
    let deadline = rateLimiter.rateLimitExpiresAt ?? Date().addingTimeInterval(60)
    let waitSeconds = deadline.timeIntervalSinceNow
    if waitSeconds > 0 {
        // Task.sleep is used (not DispatchQueue.asyncAfter) so the actor
        // remains cooperative and the sleep is cancellable.
        try await Task.sleep(for: .seconds(waitSeconds))
    }
}
// ... proceed with batch upload
```

**Important:** `TransmissionActor` re-evaluates `isRateLimited` at the top of every drain cycle — there is no push notification from `HTTPRateLimiter`. The rate limiter is a passive, pull-only component.

### 4.4 `reset()` Integration

```swift
// Inside NetworkTransport, called when the SDK is disabled:
func disable() {
    rateLimiter.reset()         // Clear any active rate-limit window
    walStore.purge()            // (example: full reset path)
    // ...
}
```

---

## 5. Error Handling

| Failure | Behavior | Logged? |
|---|---|---|
| `Retry-After` header absent on 429 | Apply default 60s backoff | No |
| `Retry-After` value unparseable (e.g., `"soon"`) | Apply default 60s backoff | Yes — `os.Logger` debug |
| `Retry-After` value > 86 400 s (24 h) | Cap at 24 h, use capped deadline | Yes — `os.Logger` warning |
| `Retry-After` value is `"0"` or negative | Deadline set to `Date()` (in past); `isRateLimited` immediately `false` | No |
| Non-429 status code | `processResponse` returns immediately (no-op) | No |
| `DateFormatter` returns `nil` for HTTP-date | Treated as unparseable; default 60s backoff | Yes — `os.Logger` debug |
| Multiple 429 responses with conflicting deadlines | Later (larger) deadline wins; earlier one is discarded silently | No |
| `NSLock` contention | `NSLock.lock()` blocks the calling thread until the lock is available; no deadlock risk given the lock is never held across an async suspension | No |

---

## 6. Threading & Concurrency

### 6.1 Thread Roles

| Thread / Executor | Operation | Lock Usage |
|---|---|---|
| URLSession delegate queue (any thread) | `processResponse(_:)` — writes `_rateLimitExpiresAt` | Acquires `NSLock` for write |
| `TransmissionActor` executor | `isRateLimited` (read) — reads `_rateLimitExpiresAt` | Acquires `NSLock` for read |
| `TransmissionActor` executor | `rateLimitExpiresAt` (read) — reads `_rateLimitExpiresAt` | Acquires `NSLock` for read |
| `NetworkTransport` (any context) | `reset()` — writes `_rateLimitExpiresAt = nil` | Acquires `NSLock` for write |

### 6.2 Lock Design

`NSLock` is the only synchronization primitive used. It guards `_rateLimitExpiresAt`, the sole mutable field.

- The lock is **never held across an `await` suspension point** — there are no async methods in `HTTPRateLimiter`, so there is no risk of blocking the cooperative thread pool.
- The lock is always released with `defer { lock.unlock() }` (or paired inline `lock()/unlock()` in `reset()`) to guarantee release even if a future refactor adds an early return.
- `DateFormatter` is initialized once via `static let` and never mutated after creation. Static stored properties in Swift are lazily initialized with thread safety guaranteed by the Swift runtime. Reading a fully-initialized, immutable `DateFormatter` from multiple threads concurrently is safe because `DateFormatter` is only unsafe for concurrent **writes**, not concurrent reads.

### 6.3 Why `@unchecked Sendable`

`HTTPRateLimiter` is `final class` and `@unchecked Sendable` because:

1. Swift's automatic `Sendable` inference for classes requires all stored properties to be `Sendable` and immutable (`let`). `_rateLimitExpiresAt` is a `var`, so the compiler cannot synthesize conformance.
2. The class is manually thread-safe via `NSLock`. The `@unchecked` annotation is the correct escape hatch for this well-understood pattern.
3. The protocol `RateLimiter` inherits `Sendable`, so all conforming types must be `Sendable`.

### 6.4 Why `NSLock` over `os_unfair_lock`

`os_unfair_lock` is a lower-level primitive that is not ABI-stable as a Swift stored property (it must be heap-allocated or handled via a wrapper). At the access frequency of this component (one write per 429 response, one read per upload batch — typically seconds to minutes apart), the performance difference between `NSLock` and `os_unfair_lock` is immeasurable. `NSLock` is preferred for its simplicity, safe Swift integration, and stability across OS versions. See §7 for latency budgets confirming the lock overhead is negligible.

---

## 7. Performance Constraints

| Operation | Budget | Rationale |
|---|---|---|
| `processResponse` — non-429 path | < 0.01 ms | Single integer comparison and early return; no lock acquired |
| `processResponse` — 429 with numeric `Retry-After` | < 0.1 ms | `TimeInterval(String)` conversion + `NSLock` acquire/release |
| `processResponse` — 429 with HTTP-date `Retry-After` | < 1 ms | `DateFormatter.date(from:)` is the dominant cost; acceptable for a rare, error-path call |
| `isRateLimited` check | < 0.01 ms | `NSLock` acquire/release + one `Date()` construction + one comparison |
| `rateLimitExpiresAt` getter | < 0.01 ms | `NSLock` acquire/release + value copy |
| `reset()` | < 0.01 ms | `NSLock` acquire/release + nil assignment |
| Memory footprint | ~80 bytes | One `Date?` (8 bytes, or 16 with Optional wrapper) + `NSLock` (~40 bytes) + class metadata overhead |

**`processResponse` (non-429) is called on every HTTP response** — including 200 OK responses from successful uploads. Its cost must be negligible. The early-return guard on line 1 of the method body ensures this.

**`isRateLimited` is called once per upload batch**, which under normal operation occurs every few seconds. The `Date()` construction cost (~50 ns) is within budget.

---

## 8. Platform-Specific Notes

### 8.1 `Date()` vs `Date.now`

The implementation uses `Date()` throughout instead of `Date.now`.

- `Date.now` was introduced in Swift 5.7 / iOS 15.
- The iOS SDK v2 minimum deployment target is **iOS 13**. `Date()` is the correct, backwards-compatible equivalent and is semantically identical.
- If the deployment target is raised to iOS 15+ in a future release, `Date.now` may be substituted without behavioral change.

### 8.2 `DateFormatter` Locale and Timezone

```swift
f.locale = Locale(identifier: "en_US_POSIX")
f.timeZone = TimeZone(abbreviation: "GMT")
```

Both settings are mandatory for correct RFC 7231 HTTP-date parsing:

- **`en_US_POSIX` locale:** Ensures that day and month abbreviations (`Mon`, `Jan`, etc.) are always parsed as English, regardless of the device's system locale. Without this, a device set to a non-English locale would fail to parse HTTP-dates — `DateFormatter` would use the device locale for tokenization.
- **`GMT` timezone:** RFC 7231 §7.1.1.1 specifies that all HTTP-dates MUST be expressed in GMT. Setting the formatter's timezone to GMT ensures the parsed `Date` object correctly represents the intended instant.
- **`"EEE, dd MMM yyyy HH:mm:ss zzz"` format:** Matches the RFC 7231 "IMF-fixdate" format (formerly RFC 1123). The `zzz` token handles the literal `GMT` timezone string in the header value.

### 8.3 `NSLock` and Swift Concurrency

`NSLock` is a Darwin-level lock that briefly blocks the OS thread when contended. In a Swift Concurrency context, blocking a thread stalls the cooperative thread pool. However:

- The lock is held for at most microseconds (a nil assignment or a `Date` value copy).
- Contention between the URLSession delegate queue and `TransmissionActor` is extremely rare — a 429 response arrives at most once per rate-limit window.
- Swift's structured concurrency does not currently provide a built-in "async-friendly mutex" for this use case on iOS 13. `NSLock` remains the correct choice.
- If a future release targets iOS 16+ exclusively, `OSAllocatedUnfairLock` (introduced in iOS 16) provides a safer and marginally faster alternative that integrates better with Swift Concurrency.

### 8.4 Static `DateFormatter` Thread Safety

Swift's `static let` initialization is thread-safe by language guarantee (SE-0035). The `DateFormatter` instance is fully constructed before any thread can access it. Since the instance is never mutated after creation, concurrent reads from any number of threads are safe. This is a documented, idiomatic Swift pattern for expensive-to-construct, read-only formatters.

---

## 9. Testing Contract

### 9.1 Mockable Boundaries

| Boundary | How to Mock |
|---|---|
| `RateLimiter` protocol | Implement a `MockRateLimiter: RateLimiter` with configurable `isRateLimited` and `rateLimitExpiresAt` for injection into `NetworkTransport` / `TransmissionActor` unit tests |
| `HTTPURLResponse` | Construct directly in tests: `HTTPURLResponse(url:statusCode:httpVersion:headerFields:)` — no URLSession needed |
| `Date()` / current time | `HTTPRateLimiter` uses `Date()` internally, which cannot be directly injected. For tests that need deterministic time, consider extracting a `Clock` protocol or using `@testable import` to call internal helpers with an explicit `now: Date` parameter (see §9.3) |

### 9.2 Test Scenarios

| # | Scenario | Input | Expected Result |
|---|---|---|---|
| 1 | Non-429 response is a no-op | `processResponse` with 200 OK | `isRateLimited == false`; `rateLimitExpiresAt == nil` |
| 2 | 429 with numeric `Retry-After: 60` | `processResponse` with 429 + header `"60"` | `isRateLimited == true`; `rateLimitExpiresAt` ≈ `Date() + 60s` |
| 3 | 429 with HTTP-date `Retry-After` | `processResponse` with 429 + header `"Wed, 21 Oct 2015 07:28:00 GMT"` | `isRateLimited == false` (date in past); `rateLimitExpiresAt` == parsed date |
| 4 | 429 with absent `Retry-After` | `processResponse` with 429, no header | `isRateLimited == true`; `rateLimitExpiresAt` ≈ `Date() + 60s` (default) |
| 5 | 429 with unparseable `Retry-After` | `processResponse` with 429 + header `"soon"` | `isRateLimited == true`; `rateLimitExpiresAt` ≈ `Date() + 60s`; debug log emitted |
| 6 | `Retry-After: 0` | `processResponse` with 429 + header `"0"` | `isRateLimited == false` immediately; `rateLimitExpiresAt` ≈ `Date()` |
| 7 | `Retry-After` negative | `processResponse` with 429 + header `"-30"` | `isRateLimited == false` immediately; treated same as 0 |
| 8 | `Retry-After` exceeds 24 hours | `processResponse` with 429 + header `"100000"` | `rateLimitExpiresAt` ≈ `Date() + 86400s`; warning log emitted |
| 9 | Second 429 with later deadline does not reduce | First `processResponse` sets deadline D1; second sets deadline D2 where D2 > D1 | After second call, `rateLimitExpiresAt == D2` |
| 10 | Second 429 with earlier deadline is ignored | First `processResponse` sets deadline D1; second sets deadline D2 where D2 < D1 | After second call, `rateLimitExpiresAt == D1` (original preserved) |
| 11 | `reset()` clears deadline | After `processResponse` sets a deadline, `reset()` is called | `isRateLimited == false`; `rateLimitExpiresAt == nil` |
| 12 | `isRateLimited` transitions to false after deadline passes | Set a deadline 1s in the future; poll `isRateLimited` after 2s | `isRateLimited == false` without any explicit call |
| 13 | Thread safety under concurrent access | 100 concurrent reads of `isRateLimited` interleaved with 10 `processResponse` writes | No crash, no data race (verified with Thread Sanitizer) |
| 14 | `MockRateLimiter` gates `TransmissionActor` | Inject `MockRateLimiter` returning `isRateLimited == true`; call `flush()` | `TransmissionActor` sleeps; no URLSession requests initiated |
| 15 | `MockRateLimiter` releasing gate resumes upload | `MockRateLimiter` transitions `isRateLimited` from `true` to `false` mid-test | `TransmissionActor` wakes and completes upload after sleep |

### 9.3 Test Implementation Notes

**Constructing an `HTTPURLResponse` with headers:**
```swift
let response = HTTPURLResponse(
    url: URL(string: "https://example.com")!,
    statusCode: 429,
    httpVersion: "HTTP/1.1",
    headerFields: ["Retry-After": "60"]
)!
rateLimiter.processResponse(response)
XCTAssertTrue(rateLimiter.isRateLimited)
```

**Minimal `MockRateLimiter` for `TransmissionActor` injection:**
```swift
final class MockRateLimiter: RateLimiter, @unchecked Sendable {
    var stubbedIsRateLimited: Bool = false
    var stubbedExpiresAt: Date? = nil

    func processResponse(_ response: HTTPURLResponse) {}
    var isRateLimited: Bool { stubbedIsRateLimited }
    var rateLimitExpiresAt: Date? { stubbedExpiresAt }
}
```

**Thread Sanitizer:** All concurrency tests (scenario 13) must be run with the Thread Sanitizer enabled (`Product > Scheme > Run > Diagnostics > Thread Sanitizer`). TSan reliably detects races on `_rateLimitExpiresAt` if the `NSLock` is incorrectly applied.

---

## 10. Open Questions

- [ ] **10.1 — `reset()` visibility:** Should `reset()` be promoted from `internal` to `public` to allow host-application code (e.g., an SDK.disable() call from the app) to clear rate-limit state directly? Currently `NetworkTransport` calls it internally; external access is not anticipated.
- [ ] **10.2 — Cross-launch persistence:** If the process is killed while `isRateLimited == true`, the stored deadline is lost. On the next launch, the SDK may immediately retry and receive another 429. Should `HTTPRateLimiter` persist `rateLimitExpiresAt` to `UserDefaults` or the file system across launches? Trade-off: simplicity vs. correctness in aggressive rate-limit scenarios.
- [ ] **10.3 — Global vs. per-endpoint rate limiting:** The current design maintains a single global deadline. If the backend uses different endpoints with independent rate limits, a per-URL or per-path keyed dictionary of deadlines would be required. Confirm with backend whether rate limiting is global or per-endpoint.
- [ ] **10.4 — HTTP 503 with `Retry-After`:** RFC 7231 permits `Retry-After` on 503 Service Unavailable responses as well as 429. Should `HTTPRateLimiter` honour 503 + `Retry-After` or leave that entirely to `RetryPolicy`? The two mechanisms could conflict (both triggering a backoff simultaneously).
- [ ] **10.5 — Minimum and maximum enforced Retry-After bounds:** The current implementation enforces a 24-hour cap. Should a minimum be enforced (e.g., reject values below 1 second)? What is the product-agreed ceiling beyond which the SDK should surface an error rather than silently waiting?
- [ ] **10.6 — `RateLimiter` protocol on `reset()`:** `reset()` is an `internal` method on the concrete class, not part of the `RateLimiter` protocol. If `NetworkTransport` must call `reset()` through the protocol (e.g., when the injected limiter is a custom implementation), `reset()` must be added to the protocol. Decide before implementation is finalised.
- [ ] **10.7 — Logging framework:** The implementation uses `os.Logger`. Confirm whether the SDK has a centralised logging abstraction that should be used instead, to allow log-level filtering and redaction in production builds.
- [ ] **10.8 — Clock injection for testability:** `HTTPRateLimiter` calls `Date()` directly, making time-dependent tests non-deterministic. A `Clock` protocol injection (or a `now: () -> Date` closure) would enable fully deterministic unit tests for deadline calculation. Evaluate complexity cost vs. test reliability benefit.

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial component spec for `RateLimiter` and `HTTPRateLimiter` |
