# Component Spec: NetworkTransport

> **Spec ID:** SDK-006.1
> **Parent Module:** SDK-006 (Transmission)
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** T6 (Transport Contract), T23 (Transport Implementation)

---

## 1. Responsibility

**Does:**
- Implements the `Transport` protocol as the production, network-backed delivery mechanism for the iOS SDK v2 (codename Luciq).
- Accepts opaque `TransmittablePayload` items from the `Client` (Gateway) via `enqueue(_:)` and delivers them to a configured HTTPS endpoint using `URLSession`.
- Persists every enqueued payload to a Write-Ahead Log (`WALStore`) before any delivery attempt, guaranteeing crash-safe durability: payloads written to the WAL survive process termination and are re-enqueued on the next launch.
- Maintains a priority-ordered in-memory queue (`HeapTransmissionQueue`) so that `.high`-priority payloads (crashes, ANRs) are always transmitted before `.normal` or `.low` items.
- Supports out-of-process background uploads via `URLSessionConfiguration.background(withIdentifier:)`, enabling payload delivery even after the app process is suspended by iOS.
- Enforces server-side rate-limit signals (`RateLimiter`) and applies exponential-backoff retry logic (`RetryPolicy`) for transient failures.
- Owns and drives `TransmissionActor` — an internal Swift actor that serializes all mutable queue state and the upload loop.
- Reconciles WAL state after background URLSession events via `handleBackgroundSessionEvents(for:completionHandler:)`.
- Recovers undelivered payloads from the WAL on every initialization, restoring durability across app restarts and crashes.

**Does not:**
- Know what is inside a payload. It treats every `TransmittablePayload` as opaque bytes obtained by calling `encode()`. It has no awareness of events, spans, sessions, crashes, or any SDK product semantics.
- Own or manage the URLSession delegate beyond what is required for upload task lifecycle.
- Handle authentication token rotation (deferred — see Open Questions §10.8).
- Perform payload compression (deferred — see Open Questions §10.9).
- Expose internal metrics or queue telemetry (deferred — see Open Questions §10.10).
- Interact with the Client, plugins, or any component above the Transport boundary.

---

## 2. Public Interface

```swift
import Foundation

// MARK: - Transport protocol (defined in SDK-006; reproduced here for completeness)

/// The single communication component between the SDK and a backend medium.
/// Conforming types must be safe to call from any thread or Swift concurrency task.
public protocol Transport: AnyObject, Sendable {

    /// Enqueue a single payload for asynchronous transmission.
    /// Returns immediately. Delivery is asynchronous and crash-safe (WAL-backed).
    func enqueue(_ payload: any TransmittablePayload)

    /// Enqueue multiple payloads atomically. All items are written to the WAL
    /// and inserted into the queue before any upload attempt begins.
    func enqueue(_ payloads: [any TransmittablePayload])

    /// Flush all currently queued payloads.
    /// Suspends the caller until the current drain cycle completes (success or
    /// terminal failure). Two concurrent callers both resume after the same
    /// cycle — no double-upload occurs.
    func flush() async

    /// Number of payloads currently held in the in-memory queue (not counting
    /// items that have been popped for an in-flight upload).
    var pendingCount: Int { get }
}

// MARK: - NetworkTransport

/// Primary `Transport` implementation.
/// Delivers `TransmittablePayload` items over HTTPS using `URLSession`.
///
/// Thread safety: `NetworkTransport` is `@unchecked Sendable`. All mutable state
/// lives inside the internal `TransmissionActor`; `NetworkTransport` itself holds
/// only immutable configuration and the actor reference.
///
/// Background uploads: When the app is backgrounded, a background `URLSession`
/// continues transfers out-of-process. The host app MUST forward
/// `application(_:handleEventsForBackgroundURLSession:completionHandler:)` to
/// `handleBackgroundSessionEvents(for:completionHandler:)`.
public final class NetworkTransport: Transport, @unchecked Sendable {

    // MARK: Initialisation

    /// Initialise the transport.
    ///
    /// During initialisation (before returning):
    ///   1. Creates the foreground and background `URLSession` instances.
    ///   2. Calls `WALStore.pendingPayloads()` to recover payloads from previous launches.
    ///   3. Re-inserts recovered payloads into the queue at their original priorities.
    ///
    /// - Parameters:
    ///   - configuration: Endpoint URL, session identifiers, queue limits, HTTP headers.
    ///   - walStore: Durable persistence layer. `FileWALStore` is the default production
    ///     implementation. Inject a mock in tests.
    ///   - rateLimiter: Tracks server-side rate-limit state. `HTTPRateLimiter` by default.
    ///   - retryPolicy: Determines retry timing and attempt limits.
    ///     `ExponentialBackoffRetryPolicy` by default.
    public init(
        configuration: NetworkTransportConfiguration,
        walStore: any WALStore,
        rateLimiter: any RateLimiter,
        retryPolicy: any RetryPolicy
    )

    // MARK: Transport conformance

    public func enqueue(_ payload: any TransmittablePayload)
    public func enqueue(_ payloads: [any TransmittablePayload])
    public func flush() async
    public var pendingCount: Int { get }

    // MARK: Background session reconciliation

    /// Forward this call from your `AppDelegate` (or scene delegate) when the
    /// system notifies you that a background URL session has events to process.
    ///
    /// Example app delegate integration:
    /// ```swift
    /// func application(
    ///     _ application: UIApplication,
    ///     handleEventsForBackgroundURLSession identifier: String,
    ///     completionHandler: @escaping () -> Void
    /// ) {
    ///     transport.handleBackgroundSessionEvents(
    ///         for: identifier,
    ///         completionHandler: completionHandler
    ///     )
    /// }
    /// ```
    ///
    /// Internally:
    ///   1. Matches `identifier` against `configuration.backgroundSessionIdentifier`.
    ///      If it does not match, calls `completionHandler()` immediately and returns.
    ///   2. Waits for the background `URLSession` to deliver all pending delegate events.
    ///   3. Reconciles completed tasks against the WAL — removes confirmed, re-queues failed.
    ///   4. Calls `completionHandler()` on the main queue to notify the system.
    public func handleBackgroundSessionEvents(
        for identifier: String,
        completionHandler: @escaping () -> Void
    )
}

// MARK: - NetworkTransportConfiguration

/// Immutable configuration for `NetworkTransport`.
/// Constructed once at SDK startup and injected into `NetworkTransport.init`.
public struct NetworkTransportConfiguration: Sendable {

    /// The HTTPS endpoint that accepts batched, encoded payloads via HTTP POST.
    /// Must use the `https` scheme in production. A plain `http` URL is accepted
    /// in debug builds only.
    public let endpoint: URL

    /// Stable reverse-DNS identifier for the background `URLSession`.
    /// Must be unique per application — e.g. `"com.yourapp.luciq.transport.upload"`.
    /// Changing this identifier between app versions abandons any in-flight background
    /// uploads; the old session's payloads will be recovered from the WAL on next launch.
    public let backgroundSessionIdentifier: String

    /// Maximum number of payloads the in-memory `HeapTransmissionQueue` may hold.
    /// When the queue reaches this limit, the oldest `.low`-priority items are evicted.
    /// `.high`-priority items are never evicted.
    /// Default: 500. See Open Questions §10.1 for the final value decision.
    public let maxQueueSize: Int

    /// Maximum number of payloads batched into a single HTTP POST request body.
    /// Larger values improve throughput at the cost of higher memory pressure during
    /// encoding and larger temp files for background uploads.
    /// Default: 50.
    public let maxBatchSize: Int

    /// Additional HTTP headers merged (and overriding built-in headers) into every
    /// outgoing request. Use for static authorization tokens, app-specific identifiers,
    /// SDK version headers, etc. Headers are applied as-is; no normalization is performed.
    /// For rotating tokens see Open Questions §10.8.
    public let additionalHTTPHeaders: [String: String]

    public init(
        endpoint: URL,
        backgroundSessionIdentifier: String,
        maxQueueSize: Int = 500,
        maxBatchSize: Int = 50,
        additionalHTTPHeaders: [String: String] = [:]
    )
}

// MARK: - TransmissionActor (internal)

/// Owns all mutable transmission state and drives the upload loop.
///
/// All reads and writes to the in-memory queue, the WAL cursor, and the
/// rate-limiter consultation happen within this actor's isolation domain.
/// `NetworkTransport` is a thin, `@unchecked Sendable` shell that holds a
/// reference to this actor.
///
/// ## Upload loop
///
/// `drainAndUpload()` is the core loop:
///   1. Check `RateLimiter.isRateLimited`. If true, suspend until `rateLimitExpiresAt`.
///   2. Pop up to `maxBatchSize` items from the queue.
///   3. Call `payload.encode()` on each item; collect failures separately.
///   4. Write the encoded batch to a temp file (required for background URLSession).
///   5. Create and resume an `URLSession` upload task.
///   6. Await the response and dispatch based on HTTP status code (see §4).
///   7. Repeat until the queue is empty or a non-retryable error halts the loop.
///
/// ## flush() coordination
///
/// `NetworkTransport.flush()` calls `actor.awaitDrainCycle()`. This method
/// suspends the caller using a `CheckedContinuation`. When `drainAndUpload()`
/// completes the current cycle it resumes all waiting continuations, ensuring
/// that two concurrent `flush()` callers both wake after the same cycle with no
/// duplicate uploads.
internal actor TransmissionActor {

    // MARK: Stored state

    /// Priority-ordered, FIFO-within-priority queue. Value type; fully actor-isolated.
    private var queue: HeapTransmissionQueue

    /// Durable WAL. Append before enqueue; remove after confirmed delivery.
    private let walStore: any WALStore

    /// Tracks HTTP 429 rate-limit windows.
    private let rateLimiter: any RateLimiter

    /// Determines retry delays and attempt limits for transient failures.
    private let retryPolicy: any RetryPolicy

    /// URLSession used for uploads. The foreground session is used for immediate
    /// flushes; the background session is used for deferred or large batches.
    private let session: URLSession

    /// Maximum payloads per batch, from `NetworkTransportConfiguration`.
    private let maxBatchSize: Int

    /// Maximum queue depth before eviction, from `NetworkTransportConfiguration`.
    private let maxQueueSize: Int

    /// Continuations waiting for the current drain cycle to complete.
    /// Resumed en-masse when `drainAndUpload()` finishes a cycle.
    private var drainWaiters: [CheckedContinuation<Void, Never>]

    /// True while a drain cycle is actively running. Used to coalesce concurrent
    /// `flush()` calls onto a single upload cycle.
    private var isDraining: Bool

    // MARK: Interface

    /// Insert a payload into the queue and persist it to the WAL.
    /// Called by `NetworkTransport.enqueue(_:)` via `Task { await actor.push(payload) }`.
    func push(_ payload: any TransmittablePayload) async

    /// Insert multiple payloads atomically (single WAL append batch where WALStore supports it).
    func push(_ payloads: [any TransmittablePayload]) async

    /// Drain the queue and upload all pending payloads.
    /// Sets `isDraining = true` for the duration of the cycle; resumes `drainWaiters` on exit.
    func drainAndUpload() async

    /// Suspend the caller until the next drain cycle completes.
    /// If a drain is already in progress the caller is coalesced onto it.
    /// If no drain is in progress, one is started immediately.
    func awaitDrainCycle() async

    /// Reconcile the WAL against a set of completed background URLSession tasks.
    /// Called from `NetworkTransport.handleBackgroundSessionEvents`.
    func reconcileBackgroundTasks(_ tasks: [URLSessionTask]) async
}

// MARK: - TransportError

/// Errors produced by `NetworkTransport` and `TransmissionActor`.
/// These are logged internally; they are not propagated to callers of `enqueue(_:)`
/// (which is synchronous and fire-and-forget). They ARE available as the
/// `underlyingError` on `TransmissionResult.permanentFailure` returned from
/// `flush()` observers.
public enum TransportError: Error, Sendable {

    /// A payload's `encode()` method threw. The payload is permanently dropped.
    case encodingFailed(payloadID: UUID, underlying: Error)

    /// The server returned an unrecoverable HTTP status code (4xx, excluding 429).
    case permanentHTTPError(statusCode: Int)

    /// The server returned HTTP 429. The rate limiter has recorded the deadline.
    case rateLimited(retryAfter: Duration)

    /// All `RetryPolicy.maxAttempts` exhausted without a successful delivery.
    case maxRetriesExceeded(payloadID: UUID)

    /// `WALStore.append(_:)` threw. The payload is held in memory only.
    /// It will not survive a crash or process termination.
    case walWriteFailed(underlying: Error)
}
```

---

## 3. Dependencies

| Dependency | Interface | Direction | Purpose |
|---|---|---|---|
| `TransmittablePayload` (`00-shared-types`) | Protocol: `payloadID`, `priority`, `createdAt`, `encode() throws -> Data` | Inbound | The only data contract accepted; payloads are encoded to `Data` via `encode()` before transmission |
| `TransmissionPriority` (`00-shared-types`) | Enum: `.low = 0`, `.normal = 1`, `.high = 2` | Inbound | Drives `HeapTransmissionQueue` ordering; determines `isDiscretionary` on background URLSession |
| `TransmissionResult` (`00-shared-types`) | Enum: `.success`, `.retryable(underlyingError:)`, `.permanentFailure(underlyingError:)` | Internal | Communicates per-payload upload outcome inside `drainAndUpload()` |
| `HeapTransmissionQueue` (SDK-006) | `struct` conforming to `TransmissionQueue`: `push`, `pop`, `front`, `count`, `isEmpty` | Internal | Priority-ordered, FIFO-within-priority in-memory queue; actor-isolated value type |
| `WALStore` (SDK-006) | Protocol: `append`, `remove(payloadID:)`, `pendingPayloads()`, `purge()` | Internal | Durable persistence across process launches and crashes; injected at init |
| `FileWALStore` (SDK-006) | Concrete `WALStore` backed by `wal.jsonl` on disk | Internal | Default production WAL; inject mock in tests |
| `RateLimiter` (SDK-006) | Protocol: `processResponse(_:)`, `isRateLimited`, `rateLimitExpiresAt` | Internal | Records HTTP 429 Retry-After deadlines; consulted before each drain cycle |
| `HTTPRateLimiter` (SDK-006) | Concrete `RateLimiter`; `NSLock`-guarded for thread safety | Internal | Default production implementation; inject mock in tests |
| `RetryPolicy` (SDK-006) | Protocol: `nextDelay(attempt:error:) -> Duration?` | Internal | Determines whether and how long to wait before the next upload attempt |
| `ExponentialBackoffRetryPolicy` (SDK-006) | Concrete `RetryPolicy`: base 1 s, cap 30 s, jitter ±10%, max 3 attempts | Internal | Default production implementation; inject mock in tests |
| `Foundation.URLSession` | `URLSession`, `URLSessionConfiguration`, `URLSessionUploadTask` | Outbound | All HTTP networking; foreground and background sessions |
| `Foundation.URLSessionDelegate` / `URLSessionTaskDelegate` | Delegate callbacks: `didCompleteWithError`, `urlSessionDidFinishEvents` | Inbound (callbacks) | Upload completion notifications; background session finish signal |
| `Foundation.FileManager` / `URL` (temp directory) | `FileManager.default.temporaryDirectory` | Internal | Temp file creation for background URLSession upload tasks |
| `UIApplication` (conditional) | `didEnterBackgroundNotification`, `willTerminateNotification` | Inbound (observer) | Trigger flush on app backgrounding; best-effort WAL flush on termination |

---

## 4. Data Flow

### 4a. Foreground upload (normal path)

```
Caller (Client/Gateway)
  │
  │  transport.enqueue(payload)          [synchronous, returns immediately]
  ▼
NetworkTransport.enqueue(_:)
  │
  ├─ 1. WALStore.append(payload)
  │       Writes payload to wal.jsonl before anything else.
  │       If this throws → log TransportError.walWriteFailed; continue (in-memory only).
  │
  ├─ 2. Task { await transmissionActor.push(payload) }
  │       Fire-and-forget task. enqueue() returns to caller immediately.
  │
  └─ [Task executes on actor executor]
       TransmissionActor.push(payload)
         │
         ├─ Enforce maxQueueSize: if queue.count >= maxQueueSize,
         │    evict oldest .low items until space is available.
         │    .high items are NEVER evicted.
         │
         └─ queue.push(payload)         [HeapTransmissionQueue inserts by priority]
              │
              └─ If not already draining: Task { await self.drainAndUpload() }

TransmissionActor.drainAndUpload()
  │
  ├─ isDraining = true
  │
  ├─ [Loop until queue is empty]
  │
  ├─ Check RateLimiter.isRateLimited
  │     If true → suspend until rateLimitExpiresAt, then re-check.
  │
  ├─ Pop up to maxBatchSize items from queue → [batchItems]
  │
  ├─ For each item in batchItems:
  │     payload.encode()
  │       On success → append encoded Data to batch buffer
  │       On failure → log TransportError.encodingFailed(payloadID:, underlying:)
  │                    WALStore.remove(payloadID:)   [drop permanently]
  │                    skip this item; continue batch
  │
  ├─ Write batch buffer to temp file:
  │     let tmpURL = FileManager.default.temporaryDirectory
  │                    .appendingPathComponent(UUID().uuidString + ".jsonl")
  │     try Data(batch).write(to: tmpURL)
  │     [Required even for foreground sessions to reuse upload path for background]
  │
  ├─ Build URLRequest:
  │     POST configuration.endpoint
  │     Content-Type: application/x-ndjson (or per batch format — see OQ §10.4)
  │     Headers: additionalHTTPHeaders merged over built-in headers
  │
  ├─ session.uploadTask(with: request, fromFile: tmpURL)
  │     Await response via URLSessionTaskDelegate continuation
  │
  ├─ On response:
  │
  │   ┌─ HTTP 2xx ──────────────────────────────────────────────────────────────┐
  │   │  For each successfully delivered payloadID:                             │
  │   │    WALStore.remove(payloadID:)   [if throws → log; payload may          │
  │   │                                   retransmit next launch; BE must       │
  │   │                                   deduplicate on payloadID]             │
  │   │  try? FileManager.default.removeItem(at: tmpURL)                        │
  │   │  Continue loop.                                                         │
  │   └─────────────────────────────────────────────────────────────────────────┘
  │
  │   ┌─ HTTP 429 ──────────────────────────────────────────────────────────────┐
  │   │  RateLimiter.processResponse(response)   [records Retry-After]         │
  │   │  Re-push batchItems back into queue at original priorities.             │
  │   │  try? FileManager.default.removeItem(at: tmpURL)                        │
  │   │  Break inner loop; outer loop will re-check isRateLimited at top.       │
  │   └─────────────────────────────────────────────────────────────────────────┘
  │
  │   ┌─ HTTP 5xx or network error (retryable) ────────────────────────────────┐
  │   │  attempt += 1                                                           │
  │   │  delay = RetryPolicy.nextDelay(attempt: attempt, error: error)         │
  │   │    If delay != nil → try? FileManager.default.removeItem(at: tmpURL)   │
  │   │                       suspend for delay; retry the same batch           │
  │   │    If delay == nil → maxRetriesExceeded:                                │
  │   │                       log TransportError.maxRetriesExceeded             │
  │   │                       for each payload: WALStore.remove(payloadID:)    │
  │   │                       try? FileManager.default.removeItem(at: tmpURL)  │
  │   │                       discard batch; continue loop                     │
  │   └─────────────────────────────────────────────────────────────────────────┘
  │
  │   ┌─ HTTP 4xx (non-429) ───────────────────────────────────────────────────┐
  │   │  log TransportError.permanentHTTPError(statusCode:)                    │
  │   │  for each payload: WALStore.remove(payloadID:)                         │
  │   │  try? FileManager.default.removeItem(at: tmpURL)                       │
  │   │  discard batch; continue loop                                          │
  │   └─────────────────────────────────────────────────────────────────────────┘
  │
  ├─ [End loop when queue.isEmpty]
  │
  ├─ isDraining = false
  └─ Resume all drainWaiters continuations
```

### 4b. Launch recovery

On every call to `NetworkTransport.init(...)`, before the initialiser returns:

```
NetworkTransport.init(...)
  │
  ├─ 1. Create foreground URLSession (URLSessionConfiguration.default)
  │
  ├─ 2. Create background URLSession
  │       let config = URLSessionConfiguration.background(
  │           withIdentifier: configuration.backgroundSessionIdentifier)
  │       config.sessionSendsLaunchEvents = true
  │       config.waitsForConnectivity = true
  │
  ├─ 3. WALStore.pendingPayloads()
  │       Returns all payloads written in previous launches that were NOT
  │       confirmed delivered (i.e., WALStore.remove was never called for them).
  │
  ├─ 4. For each recovered payload:
  │       queue.push(payload)    [at original priority — no WAL.append needed;
  │                               payload is already in the WAL]
  │
  └─ 5. Init completes. Normal upload flow starts on first enqueue() or flush().
```

### 4c. Background (out-of-process) upload

```
[App moves to background]
  │
  ├─ UIApplication.didEnterBackgroundNotification fires
  │    → NetworkTransport observer calls flush()
  │    → TransmissionActor.drainAndUpload() begins upload via background URLSession
  │       (isDiscretionary = false for .high batches, true for .low batches)
  │
  ├─ iOS may suspend the process mid-upload.
  │    The background URLSession continues transfers independently (out-of-process).
  │
  └─ [System completes upload; wakes or relaunches the app]

AppDelegate.application(_:handleEventsForBackgroundURLSession:completionHandler:)
  │
  │  transport.handleBackgroundSessionEvents(for: identifier,
  │                                          completionHandler: completionHandler)
  ▼
NetworkTransport.handleBackgroundSessionEvents(for:completionHandler:)
  │
  ├─ Verify identifier == configuration.backgroundSessionIdentifier.
  │    If not: call completionHandler() immediately and return.
  │
  ├─ Reconnect to the background URLSession (already held as a strong reference).
  │    The system delivers pending delegate events.
  │
  ├─ await transmissionActor.reconcileBackgroundTasks(session.allTasks)
  │
  │    reconcileBackgroundTasks(_:):
  │      For each completed task:
  │        If response is 2xx  → WALStore.remove(payloadID:) for its payloads
  │        If response is 4xx  → log permanentHTTPError; WALStore.remove
  │        If response is 5xx  → re-push payloads into queue (will retry)
  │        If task failed      → re-push payloads into queue (will retry)
  │        Delete temp file associated with the task.
  │
  ├─ DispatchQueue.main.async { completionHandler() }
  │    [Must be called on the main queue per Apple documentation]
  │
  └─ TransmissionActor will drain newly re-queued payloads on next opportunity.
```

### 4d. Concrete crash payload example

```
CrashPlugin
  │  Client.submit(crashPayload)          priority: .high
  ▼
Client (Gateway)
  │  transport.enqueue(crashPayload)
  ▼
NetworkTransport.enqueue(crashPayload)    [synchronous]
  │
  ├─ WALStore.append(crashPayload)        [written to wal.jsonl immediately]
  │
  └─ Task { await actor.push(crashPayload) }

TransmissionActor.push(crashPayload)
  │
  └─ queue.push(crashPayload)             [.high priority → front of queue]
       │
       └─ Task { await self.drainAndUpload() }

TransmissionActor.drainAndUpload()
  │
  ├─ RateLimiter.isRateLimited → false   [no rate limit active]
  │
  ├─ queue.pop() → crashPayload
  │
  ├─ crashPayload.encode() → Data (e.g. 12 KB NDJSON)
  │
  ├─ Write to /tmp/<UUID>.jsonl
  │
  ├─ URLSession POST https://ingest.luciq.io/v2/ingest
  │    Content-Type: application/x-ndjson
  │    Body: /tmp/<UUID>.jsonl (12 KB)
  │
  ├─ Server → HTTP 200 OK
  │
  ├─ WALStore.remove(crashPayload.payloadID)
  │
  ├─ FileManager.removeItem(/tmp/<UUID>.jsonl)
  │
  └─ Queue empty → isDraining = false; resume drainWaiters
```

---

## 5. Error Handling

| Failure | Behavior | Recoverable? |
|---|---|---|
| `payload.encode()` throws | Log `TransportError.encodingFailed(payloadID:underlying:)`. Remove payload from WAL (`WALStore.remove`). Drop payload permanently — it is never retried. Continue processing remaining items in the batch. | No |
| Network timeout / connectivity lost | Classify as retryable. Consult `RetryPolicy.nextDelay(attempt:error:)`. Suspend for the returned `Duration` (exponential backoff, up to `maxAttempts = 3`). Re-attempt the same batch. Temp file is kept between retries. | Yes (up to `maxAttempts`) |
| HTTP 429 with `Retry-After` header | `RateLimiter.processResponse(_:)` records the deadline. Re-push all batch payloads back into `HeapTransmissionQueue` at their original priorities. Suspend until `rateLimitExpiresAt`. No items are removed from the WAL during a 429 pause. | Yes |
| HTTP 5xx | Retryable. Same exponential backoff path as network timeout. After `maxAttempts` exhausted, log `TransportError.maxRetriesExceeded(payloadID:)`, remove from WAL, and drop. | Yes (up to `maxAttempts`) |
| HTTP 400, 403, or other non-429 4xx | Permanent failure. Log `TransportError.permanentHTTPError(statusCode:)`. Call `WALStore.remove(payloadID:)` for each payload in the batch. Delete temp file. Do not retry. | No |
| Max retries exceeded | Log `TransportError.maxRetriesExceeded(payloadID:)`. Call `WALStore.remove(payloadID:)`. Drop from queue. | No |
| `WALStore.append(_:)` throws | Log `TransportError.walWriteFailed(underlying:)`. Continue: payload is held in memory and inserted into the queue normally. If the process crashes before delivery, this payload is lost. | Partial (in-memory only; no crash-recovery durability) |
| `WALStore.remove(payloadID:)` throws after successful HTTP 2xx | Log the error. The payload remains in the WAL. On next launch, `pendingPayloads()` will return it again and it will be retransmitted. Backend MUST deduplicate on `payloadID`. | Yes (idempotency required on backend) |
| Queue full (`count >= maxQueueSize`) | Evict oldest `.low`-priority items from the tail of the queue until space is available. `.high`-priority items are never evicted. Log evictions at `.warn` level. Evicted items are removed from the WAL. | Partial (`.high` always preserved; `.low` may be lost) |
| Background URLSession invalidated by system | Log the invalidation reason. Fall back to foreground URLSession for subsequent uploads. On next launch, WAL recovery re-enqueues any undelivered payloads. | Yes |
| Temp file write failure (disk full) | Log at `.error`. Re-push batch payloads back into queue. Retry will attempt a new temp file write after backoff delay. | Yes (subject to disk space recovery) |
| `UIApplication.willTerminateNotification` received during active drain | Best-effort: the WAL already has all payloads persisted. The in-progress upload may or may not complete. On next launch, WAL recovery handles anything that did not complete. | Yes (WAL durability) |

---

## 6. Threading & Concurrency

### Actor isolation

`TransmissionActor` is the single owner of all mutable transmission state: the `HeapTransmissionQueue` (a value type, fully actor-isolated), the WAL write cursor, the `isDraining` flag, and the `drainWaiters` continuation array. No other code touches these values directly.

`NetworkTransport` is `@unchecked Sendable` because it holds a `let` reference to a `TransmissionActor` and immutable `NetworkTransportConfiguration`. Swift cannot verify this automatically because `actor` references are not inherently `Sendable` across isolation boundaries in all compiler configurations; the `@unchecked` annotation is deliberate and safe given the design.

```swift
// NetworkTransport stores only these — both safe to share across threads:
private let actor: TransmissionActor               // actor-isolated; accessed only via await
private let configuration: NetworkTransportConfiguration  // immutable Sendable value type
```

### `enqueue(_:)` — synchronous, non-blocking

`NetworkTransport.enqueue(_:)` must return immediately so it is safe to call from the main thread (including from crash handlers that call through to the Client). Its implementation is:

```swift
public func enqueue(_ payload: any TransmittablePayload) {
    // WAL write happens synchronously on a background serial queue inside FileWALStore.
    // It is bridged via withCheckedThrowingContinuation; but here we fire-and-forget:
    Task {
        await transmissionActor.push(payload)
        // push() performs WAL append internally on the actor.
    }
}
```

The caller receives no confirmation that the WAL write succeeded. Crash-path callers that need guaranteed WAL persistence before the process dies should call `flush() async` or use a dedicated synchronous WAL flush path (see Open Questions §10.7).

### `flush() async` — caller suspension and coalescing

```swift
public func flush() async {
    await transmissionActor.awaitDrainCycle()
}

// Inside TransmissionActor:
func awaitDrainCycle() async {
    if isDraining {
        // Coalesce: suspend on the current cycle.
        await withCheckedContinuation { continuation in
            drainWaiters.append(continuation)
        }
    } else {
        // No drain in progress: start one and wait for it.
        await withCheckedContinuation { continuation in
            drainWaiters.append(continuation)
            Task { await self.drainAndUpload() }
        }
    }
}
```

Two concurrent callers of `flush()` both append their continuations to `drainWaiters`. When `drainAndUpload()` finishes, it resumes all waiters at once:

```swift
// At the end of drainAndUpload():
isDraining = false
let waiters = drainWaiters
drainWaiters = []
for waiter in waiters { waiter.resume() }
```

This guarantees no double-upload: both callers wake from the same completed cycle.

### URLSession delegate callbacks

The `URLSession` delegate (implemented on `NetworkTransport` or a dedicated private delegate object) receives completion callbacks on `URLSession`'s internal delegate queue — not on the actor's executor. These callbacks re-enter the actor via `await`:

```swift
// URLSessionTaskDelegate (private implementation detail):
func urlSession(_ session: URLSession,
                task: URLSessionTask,
                didCompleteWithError error: Error?) {
    Task {
        await transmissionActor.handleTaskCompletion(task: task, error: error)
    }
}
```

`TransmissionActor.handleTaskCompletion(task:error:)` resumes the `CheckedContinuation` that `drainAndUpload()` is suspended on, returning control to the upload loop on the actor's executor.

### Background URLSession finish event

```swift
// URLSessionDelegate:
func urlSessionDidFinishEvents(forBackgroundURLSession session: URLSession) {
    // The system calls this after delivering all pending delegate events.
    // Invoke the stored completionHandler on the main queue.
    DispatchQueue.main.async {
        self.backgroundCompletionHandler?()
        self.backgroundCompletionHandler = nil
    }
}
```

The `backgroundCompletionHandler` closure is stored on `NetworkTransport` (not the actor) under a `NSLock`, as it may be written from `handleBackgroundSessionEvents` and read from the URLSession delegate queue.

### Lock discipline

No locks are used in the hot path. The only explicit lock in the entire component is inside `HTTPRateLimiter`:

```swift
// HTTPRateLimiter (NSLock guards rateLimitExpiresAt):
private let lock = NSLock()
private var _rateLimitExpiresAt: Date?

public var isRateLimited: Bool {
    lock.withLock { _rateLimitExpiresAt.map { $0 > Date() } ?? false }
}
public func processResponse(_ response: HTTPURLResponse) {
    // Parse Retry-After header; update _rateLimitExpiresAt under lock.
    lock.withLock { _rateLimitExpiresAt = deadline }
}
```

`HTTPRateLimiter` may be read from the actor executor and written from a URLSession delegate thread; the `NSLock` is the only safe bridge.

### `HeapTransmissionQueue` value-type isolation

`HeapTransmissionQueue` is a `struct`. Because it lives as a `var` inside `TransmissionActor`, all mutations (push, pop) are automatically serialized by the actor — no additional locking or copy-on-write overhead for cross-actor sharing.

---

## 7. Performance Constraints

| Metric | Budget | Notes |
|---|---|---|
| `enqueue(_:)` call overhead (excluding WAL I/O) | < 1 ms on main thread | Task creation + actor hop only; WAL I/O is async and not on the caller |
| WAL append (single payload) | < 5 ms wall time | File I/O on a background serial queue inside `FileWALStore`; measured P95 on the slowest supported device |
| Batch encode + HTTP POST initiation | < 50 ms for batches of ≤ 50 items | Encoding is in-memory only; POST initiation includes temp file write and `uploadTask` creation |
| Temp file write (batch of 50 items) | < 10 ms | Measured on flash storage; use `O_SYNC` only on crash path |
| In-memory queue footprint | < 2 MB | Enforced by `maxQueueSize` eviction; `HeapTransmissionQueue` must not retain encoded `Data` (only raw `TransmittablePayload` references) |
| Background URLSession task creation overhead | < 10 ms | From temp file ready to `task.resume()` called |
| CPU during drain cycle | < 5% sustained on a single core | Actor executes serially; encoding is the primary CPU cost |
| Crash-path enqueue (priority `.high`, sync WAL flush) | < 20 ms total | Must complete before the process exits; see Open Questions §10.7 for signal-safe path |
| `flush()` cold-start latency (empty queue) | < 5 ms | `awaitDrainCycle()` → no-op drain → resume waiter |
| WAL recovery at init (50 payloads from previous launch) | < 100 ms | `pendingPayloads()` read + queue insertion; measured before first `enqueue()` |

---

## 8. Platform-Specific Notes

### Background URLSession setup

The background session is created once during `NetworkTransport.init(...)` and held for the lifetime of the transport:

```swift
let backgroundConfig = URLSessionConfiguration.background(
    withIdentifier: configuration.backgroundSessionIdentifier
)

// System will relaunch the app when background transfers complete.
backgroundConfig.sessionSendsLaunchEvents = true

// High-priority batches must not be deferred to opportunistic windows.
// isDiscretionary is set per-batch inside drainAndUpload(), not at session level.
// Session-level default: false (overridden per task — see below).
backgroundConfig.isDiscretionary = false

// Do not fail immediately on no connectivity; wait for a usable network path.
backgroundConfig.waitsForConnectivity = true

// Standard timeouts; may be tuned via NetworkTransportConfiguration in the future.
backgroundConfig.timeoutIntervalForRequest = 30
backgroundConfig.timeoutIntervalForResource = 300

let backgroundSession = URLSession(
    configuration: backgroundConfig,
    delegate: sessionDelegate,   // weak reference to the delegate object
    delegateQueue: nil           // URLSession creates its own serial queue
)
```

Per-task `isDiscretionary` override (iOS 16+ via `URLSessionTaskDelegate`):

```swift
// Before calling task.resume(), inspect the batch's maximum priority:
if batchMaxPriority == .high {
    task.priority = URLSessionTask.highPriority  // maps to isDiscretionary = false
} else if batchMaxPriority == .low {
    task.priority = URLSessionTask.lowPriority   // system may use discretionary scheduling
}
```

### Temp file requirement for background uploads

`URLSessionUploadTask` created from a background session **cannot** use in-memory `Data` as the upload body. It requires a file URL. `NetworkTransport` always writes the encoded batch to a temp file before creating the task, even for foreground sessions, to share the same code path:

```swift
let tmpURL = FileManager.default.temporaryDirectory
    .appendingPathComponent(batchID.uuidString + ".jsonl")
try encodedBatch.write(to: tmpURL, options: .atomic)

let task = session.uploadTask(with: request, fromFile: tmpURL)
task.resume()

// Temp file is deleted in URLSessionTaskDelegate.urlSession(_:task:didCompleteWithError:)
// If process dies before deletion, the OS cleans up /tmp on reboot.
```

### App delegate forwarding (required integration step)

The host application MUST implement the following in its `AppDelegate`:

```swift
func application(
    _ application: UIApplication,
    handleEventsForBackgroundURLSession identifier: String,
    completionHandler: @escaping () -> Void
) {
    // Forward to the transport. If your SDK entry point is a singleton:
    LuciqSDK.shared.transport.handleBackgroundSessionEvents(
        for: identifier,
        completionHandler: completionHandler
    )
}
```

If the host application omits this forwarding, the system will terminate the app for failing to call `completionHandler()` within the required time. Background crash uploads will also silently fail.

### App lifecycle observers

`NetworkTransport` registers these observers during `init(...)` and deregisters them when the SDK is stopped:

```swift
// Observer 1: flush on background transition
NotificationCenter.default.addObserver(
    forName: UIApplication.didEnterBackgroundNotification,
    object: nil,
    queue: nil         // delivered on the posting thread; we enqueue a Task
) { [weak self] _ in
    Task { await self?.flush() }
}

// Observer 2: best-effort WAL integrity on termination
// Note: flush() async cannot be awaited from willTerminateNotification.
// The WAL already contains all pending payloads; this observer is a safety net
// to ensure any in-progress WAL write is flushed to disk.
NotificationCenter.default.addObserver(
    forName: UIApplication.willTerminateNotification,
    object: nil,
    queue: .main
) { [weak self] _ in
    // Synchronous WAL flush on the main thread — acceptable here because
    // the process is about to terminate. FileWALStore must support this path.
    self?.walStore.synchronousFlush()   // see Open Questions §10.7
}
```

### Entitlements and capabilities

- Background processing using `URLSession` requires `UIBackgroundModes: fetch` (and optionally `remote-notification`) in the app's `Info.plist`.
- The `com.apple.developer.networking.wifi-info` entitlement is required only if the SDK uses `requiresCellularAccess = false`. Confirm with the host app team before setting cellular access restrictions.
- No App Groups are required by the Transport itself. If the SDK is used in an App Extension, the WAL file must be in a shared container — the `FileWALStore` file URL must be resolved to the App Group container by the SDK coordinator, not hard-coded here.

### Minimum iOS / Swift versions

- Background URLSession APIs (`URLSessionConfiguration.background`, `sessionSendsLaunchEvents`): available from iOS 7; no concern for iOS 13+ minimum.
- `actor` keyword: requires Swift 5.5 (Xcode 13+).
- `Duration` type: requires Swift 5.7 (Xcode 14+).
- Strict concurrency checking (`-strict-concurrency=complete`): targeted for Swift 6; the `@unchecked Sendable` annotation on `NetworkTransport` must be revisited when adopting Swift 6 concurrency rules.

---

## 9. Testing Contract

### Mockable boundaries

| Boundary | Recommended test double | Notes |
|---|---|---|
| `Transport` (protocol) | Spy / mock `MockTransport` | Used in Client/Gateway unit tests to capture enqueued payloads without real networking |
| `WALStore` (protocol) | In-memory `InMemoryWALStore` | Stores payloads in a `[UUID: any TransmittablePayload]` dictionary; no file I/O; fast |
| `RateLimiter` (protocol) | `StubRateLimiter(isRateLimited:, expiresAt:)` | Controls `isRateLimited` return value to test rate-limit path |
| `RetryPolicy` (protocol) | `StubRetryPolicy(delays:)` | Returns a pre-configured array of `Duration?` values; `nil` triggers maxRetriesExceeded |
| `URLSession` + network | `URLProtocol` subclass (`MockURLProtocol`) | Intercepts requests; returns synthetic `HTTPURLResponse` and response body without real networking |
| `HeapTransmissionQueue` | Use the real struct; inject a fixed initial queue via `InMemoryWALStore` | The queue is a value type with deterministic behavior; prefer real over mock |
| `TransmissionActor` | Not directly mockable (internal actor); test indirectly via `NetworkTransport` | Create `NetworkTransport` with mocked dependencies; verify behavior through WAL and `MockURLProtocol` |

### Test scenarios

| # | Scenario | Setup | Expected outcome |
|---|---|---|---|
| 1 | Priority ordering | Enqueue one `.low` payload, then one `.high` payload; drain | `MockURLProtocol` receives the `.high` payload in the first request body; `.low` follows in a second request |
| 2 | HTTP 429 with `Retry-After: 60` | `MockURLProtocol` returns 429 with `Retry-After: 60` on the first call, 200 on the second | `StubRateLimiter.isRateLimited` is checked; transport pauses; payloads are re-queued; second request delivers all payloads; `WALStore.remove` is called after 200 |
| 3 | HTTP 5xx exhausts retries | `MockURLProtocol` returns 503 on all three attempts | After three retries, `WALStore.remove` is called (permanent drop); no further requests; error logged as `maxRetriesExceeded` |
| 4 | HTTP 400 on first attempt | `MockURLProtocol` returns 400 | Payload is permanently dropped; `WALStore.remove` called on first failure; no retry; `permanentHTTPError` logged |
| 5 | WAL recovery across simulated restart | Enqueue two payloads; do NOT flush; create a new `NetworkTransport` instance with the same `InMemoryWALStore`; flush | Both payloads appear in the new transport's queue; `MockURLProtocol` receives both payloads; `WALStore.remove` called for each after 200 |
| 6 | `encode()` failure for one payload in a batch | Enqueue three payloads; one payload's `encode()` throws; flush | `MockURLProtocol` receives two payloads (not three); `WALStore.remove` called for the failed payload (dropped) and for the two successful payloads (after 200); `encodingFailed` logged |
| 7 | Queue eviction at `maxQueueSize` | Set `maxQueueSize = 5`; enqueue four `.low` and two `.high` payloads | One `.low` payload is evicted to accommodate the second `.high`; total queue count is 5; evicted payload removed from WAL |
| 8 | Concurrent `flush()` callers — no double-upload | Call `flush()` from two concurrent tasks while a drain is in progress; `MockURLProtocol` records all requests | `MockURLProtocol` receives each payload exactly once; both `flush()` awaiters resume after the same cycle |
| 9 | Background session event reconciliation | Simulate background task completion for a previously submitted batch (success case) | `WALStore.remove` is called for each delivered `payloadID`; `backgroundCompletionHandler` is invoked on the main queue |
| 10 | Background session reconciliation — failed task | Simulate background task completion with an error | Payloads from the failed task are re-pushed into the queue; `WALStore.remove` is NOT called; subsequent `flush()` re-attempts delivery |
| 11 | WAL append failure | `InMemoryWALStore.append` throws; enqueue one payload; flush | Transport logs `walWriteFailed`; payload is still in the in-memory queue; `MockURLProtocol` receives the payload; the successful delivery then calls `WALStore.remove` (which may also throw — test both outcomes) |
| 12 | WAL remove failure after successful HTTP 200 | `InMemoryWALStore.remove` throws; `MockURLProtocol` returns 200 | Transport logs the WAL remove failure; payload remains in WAL (simulating restart risk); subsequent init with same WAL requeues the payload (idempotent delivery required) |
| 13 | Rate-limited `flush()` waits and then delivers | `StubRateLimiter` reports `isRateLimited = true` for 0.5 s then `false`; `flush()` called | `flush()` suspends for the rate-limit window; delivers all payloads after the window expires; both `flush()` awaiter and rate-limiter log calls are verified |
| 14 | `enqueue(_:)` overhead — main thread safety | Call `enqueue(_:)` 100 times from `DispatchQueue.main.sync` | None of the 100 calls block the main thread for more than 1 ms each (measured via `clock_gettime`); no deadlock; all payloads eventually delivered |
| 15 | Temp file cleanup | Flush successfully; then check `FileManager.default.temporaryDirectory` | No `*.jsonl` temp files remain after a successful drain cycle |
| 16 | `handleBackgroundSessionEvents` with mismatched identifier | Call with an identifier that does not match `backgroundSessionIdentifier` | `completionHandler()` is called immediately; no WAL reconciliation; no crash |

---

## 10. Open Questions

- [ ] **10.1 — Max queue size:** The default of 500 items is a placeholder. What is the expected steady-state event rate per session (events/sec, bytes/event)? What device memory envelope is acceptable for the queue? Should eviction be size-based (item count), byte-based (total encoded size), or age-based?

- [ ] **10.2 — WAL file location:** Should `FileWALStore` write to `Library/Caches/` (OS may purge under low storage) or `Library/Application Support/` (never purged by OS, excluded from iCloud backup by policy)? Crash data must survive low-storage conditions — `Application Support` is strongly preferred, but requires explicit product sign-off.

- [ ] **10.3 — WAL format:** Newline-delimited JSON (`.jsonl`) is simple and debuggable but verbose for large payloads. A length-prefixed binary format (e.g., protobuf framing or a custom header + raw bytes per entry) would be more compact and faster to parse on recovery. Decision should be aligned with the `encode()` wire format agreed with the backend team.

- [ ] **10.4 — Batch wire format:** Should the HTTP POST body be a JSON array, newline-delimited JSON, `multipart/form-data`, or a protobuf batch envelope? The `Content-Type` header and backend ingestion contract must be agreed before T23 implementation begins.

- [ ] **10.5 — Foreground vs. background URLSession routing:** Should all uploads use the background session (maximum resilience, simpler recovery, but requires temp files and app delegate integration for every upload) or only deferred / large / `.low`-priority batches? A hybrid approach (foreground session for `.high` batches during active foreground, background for everything else) may be optimal but increases implementation complexity.

- [ ] **10.6 — Duplicate delivery on WAL remove failure:** If `WALStore.remove(payloadID:)` fails after a confirmed HTTP 200, the payload will be retransmitted on the next launch. This is a known, designed behavior. Confirmation is needed that the v2 backend ingestion contract guarantees deduplication on `payloadID` before this design is finalized.

- [ ] **10.7 — Crash-path synchronous WAL flush:** When the process terminates after a crash (signal handler, `NSException` handler), async tasks and Swift concurrency cannot be scheduled. A dedicated synchronous, ideally signal-safe WAL append path may be required for crash reports to guarantee their persistence before the process dies. This path is likely the responsibility of the Crash Reporting plugin (writing a crash marker file directly), with the Client and Transport picking it up on the next launch via `pendingPayloads()` — but the coordination boundary needs explicit documentation.

- [ ] **10.8 — Auth token rotation:** If `additionalHTTPHeaders` carries a short-lived authorization token (e.g., a rotating JWT), the current design requires re-creating `NetworkTransport` to inject updated headers. A `TokenProvider: @Sendable () async -> String` closure injected at init (evaluated just before each request) would enable transparent token rotation without transport teardown. Decision needed before T23.

- [ ] **10.9 — Payload compression:** Should the encoded batch body be gzip-compressed before the HTTP POST? Crash payloads with large stack traces and log attachments are highly compressible. This would require a `Content-Encoding: gzip` header and explicit backend support. Potential saving: 60–80% for text-heavy payloads.

- [ ] **10.10 — Transport metrics and observability:** Should `NetworkTransport` expose internal metrics (queue depth over time, retry counts, bytes uploaded per session, rate-limit events) via a `TransportMetricsDelegate` or by feeding the SDK's own telemetry pipeline? If yes, the delegate protocol needs to be defined before T23 so the implementation does not need to be reworked later.

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial component spec for `NetworkTransport` (SDK-006.1); derived from SDK-006 parent module spec and architecture docs T6, T23 |
