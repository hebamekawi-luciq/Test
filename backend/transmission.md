# Module Spec: Transport (Transmission)

> **Spec ID:** SDK-006
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** T6 (Transport Contract), T23 (Transport Implementation)

---

## 1. Responsibility

**Does:** Accepts opaque `TransmittablePayload` items from the Client (Gateway), enqueues them in a priority-ordered, persistent queue, and delivers them to the configured backend — over the network, to the console, or to a file — with retry/backoff and rate-limit enforcement. Persists undelivered payloads across process launches via a write-ahead log.

**Does not:** Know anything about events, sessions, plugins, or SDK products (APM, CR, SR). It never inspects payload semantics; payloads are treated as opaque bytes obtained by calling `encode()`. It does not own or coordinate app lifecycle hooks — the host application is responsible for forwarding background session events.

---

## 2. Component Index

| Spec ID | Component | File | Status |
|---|---|---|---|
| SDK-006.1 | NetworkTransport + TransmissionActor + NetworkTransportConfiguration | [transmission/network-transport.md](transmission/network-transport.md) | Draft |
| SDK-006.2 | ConsoleTransport + FileTransport (debug variants) | [transmission/debug-transports.md](transmission/debug-transports.md) | Draft |
| SDK-006.3 | TransmissionQueue protocol + HeapTransmissionQueue | [transmission/transmission-queue.md](transmission/transmission-queue.md) | Draft |
| SDK-006.4 | WALStore protocol + FileWALStore | [transmission/wal-store.md](transmission/wal-store.md) | Draft |
| SDK-006.5 | RetryPolicy protocol + ExponentialBackoffRetryPolicy | [transmission/retry-policy.md](transmission/retry-policy.md) | Draft |
| SDK-006.6 | RateLimiter protocol + HTTPRateLimiter | [transmission/rate-limiter.md](transmission/rate-limiter.md) | Draft |

---

## 3. Public Interface (Protocol Level)

```swift
// MARK: - Transport

/// The single communication contract between the SDK and a backend medium.
/// Conforming types must be safe to call from any thread/task.
public protocol Transport: AnyObject, Sendable {

    /// Enqueue a payload for transmission. Returns immediately; delivery is asynchronous.
    func enqueue(_ payload: any TransmittablePayload)

    /// Enqueue multiple payloads atomically.
    func enqueue(_ payloads: [any TransmittablePayload])

    /// Flush all queued payloads as soon as possible.
    /// Resolves when the flush attempt completes (success or terminal failure).
    func flush() async

    /// Current number of items waiting in the queue.
    var pendingCount: Int { get }
}

// MARK: - Supporting protocols (defined in component specs)

public protocol TransmissionQueue: Sendable {
    mutating func push(_ payload: any TransmittablePayload)
    mutating func pop() -> (any TransmittablePayload)?
    var front: (any TransmittablePayload)? { get }
    var count: Int { get }
    var isEmpty: Bool { get }
}

public protocol WALStore: Sendable {
    func append(_ payload: any TransmittablePayload) throws
    func remove(payloadID: UUID) throws
    func pendingPayloads() throws -> [any TransmittablePayload]
    func purge() throws
}

public protocol RetryPolicy: Sendable {
    func nextDelay(attempt: Int, error: Error) -> Duration?
}

public protocol RateLimiter: Sendable {
    func processResponse(_ response: HTTPURLResponse)
    var isRateLimited: Bool { get }
    var rateLimitExpiresAt: Date? { get }
}

// MARK: - Shared error type

public enum TransportError: Error, Sendable {
    /// The payload could not be encoded to Data.
    case encodingFailed(payloadID: UUID, underlying: Error)
    /// The server returned an unrecoverable HTTP error (e.g., 400, 403).
    case permanentHTTPError(statusCode: Int)
    /// The server is rate limiting; caller should back off.
    case rateLimited(retryAfter: Duration)
    /// All retry attempts exhausted without a successful delivery.
    case maxRetriesExceeded(payloadID: UUID)
    /// WAL write failed; payload was not persisted.
    case walWriteFailed(underlying: Error)
}
```

---

## 4. Module Dependencies

| Dependency | Source | Direction | Purpose |
|---|---|---|---|
| `TransmittablePayload` | 00-shared-types | Inbound | The only data contract the Transport accepts; payloads encoded via `encode()` |
| `TransmissionPriority` | 00-shared-types | Inbound | Drives queue ordering |
| `TransmissionResult` | 00-shared-types | Outbound | Communicates per-payload delivery outcome back to the Client after flush |
| `Foundation.URLSession` | Apple SDK | Outbound | HTTP networking and background session support |

---

## 5. Key Data Flows

### 5.1 Normal foreground upload

1. The Client (Gateway) calls `transport.enqueue(payload)`.
2. The Transport writes the payload to the WAL before any transmission attempt.
3. The payload is inserted into the priority queue — high-priority items (crashes, ANRs) are placed ahead of normal and low items; equal-priority items are ordered by arrival time.
4. A background actor wakes on a schedule (or immediately when `flush()` is called) and checks whether the RateLimiter is active; if so, it waits until the rate-limit window expires.
5. The actor pops up to `maxBatchSize` items from the queue, encodes each via `payload.encode()`, and assembles a single HTTP POST body.
6. The batch is dispatched via URLSession.
7. On HTTP 2xx, the WAL entry is removed for each delivered payload.
8. On HTTP 429, the RateLimiter records the `Retry-After` deadline and payloads are re-queued. On 5xx or network error, the RetryPolicy provides a delay before the next attempt; after `maxAttempts` exhausted, payloads are dropped and removed from the WAL. On 4xx (non-429), the payload is treated as a permanent failure and removed from the WAL.

### 5.2 Launch recovery

1. On `NetworkTransport` initialisation, `WALStore.pendingPayloads()` is called to retrieve any payloads persisted from a previous launch that were not confirmed delivered.
2. Recovered payloads are re-inserted into the queue at their original priorities.
3. Normal upload flow resumes.

### 5.3 Background out-of-process upload

1. The system completes a background URLSession upload and wakes the app via the standard `handleEventsForBackgroundURLSession` app delegate callback.
2. The host application forwards the identifier and completion handler to `NetworkTransport.handleBackgroundSessionEvents(for:completionHandler:)`.
3. The Transport reconciles completed tasks against the WAL — successfully delivered items are removed; failed items are re-queued for retry.
4. The system-provided completion handler is invoked to signal that processing is complete.

---

## 6. Design Decisions

- **WAL before queue:** Payloads are written to disk before entering the in-memory queue so that a crash or process kill immediately after `enqueue()` cannot lose data. The WAL is the source of truth for what has not yet been confirmed delivered.
- **Priority heap:** A max-heap ordered by `TransmissionPriority` ensures crash and ANR reports always drain before lower-priority telemetry, regardless of insertion order.
- **Isolated actor for transmission:** All mutable transport state (queue, WAL cursor, rate-limit state) lives inside a Swift actor (`TransmissionActor`). This eliminates locks in the hot path and provides compile-time data-race safety under strict concurrency checking.
- **Opaque payload contract:** The Transport never inspects payload bytes — it only calls `encode()` and passes the resulting `Data` to the network layer. This decouples the Transport from all product-level concerns and allows any SDK feature to use it without modification.
- **Fallback transport on init failure:** If `NetworkTransport` cannot be initialised (e.g., invalid endpoint URL, background session entitlement missing), the Gateway falls back to `ConsoleTransport` in debug builds and drops payloads gracefully in release builds rather than crashing.

---

## 7. Open Questions

- **Batch format:** Should the HTTP POST body be a JSON array, `multipart/form-data`, or a protobuf batch envelope? Needs agreement with backend (T6).
- **WAL file location:** Should the WAL live in `Caches` (OS may purge under low storage) or `Application Support` (never purged by OS)? Crash payloads must survive low-storage conditions — `Application Support` is likely correct, but needs product sign-off.
- **Compression:** Should the encoded batch body be gzip-compressed before upload? Saves bandwidth for large payloads but requires backend support confirmation.
- **Auth token rotation:** If `additionalHTTPHeaders` carries a short-lived auth token, how does `NetworkTransport` receive rotated tokens without being re-initialised? A `TokenProvider` closure injection pattern may be needed.
- **Duplicate delivery guarantee:** If `WALStore.remove(payloadID:)` fails after a confirmed HTTP 2xx, the payload will be retransmitted on next launch. The v2 backend ingestion contract must deduplicate on `payloadID` — is this guaranteed?

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial draft from architecture docs |
| 2026-03-01 | Claude (draft) | Rewritten as high-level module overview; implementation detail moved to component specs SDK-006.1–006.6 |
