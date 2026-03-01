# Component Spec: Client (Gateway)

> **Spec ID:** SDK-005.1
> **Parent Module:** SDK-005 (Gateway)
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** Client / Gateway — central data routing hub. Maps to T5 (Client Contract) and T22 (Client Implementation) in the game plan. Direct Attribution architecture principle: products are pure collectors, Client owns enrichment + persistence.

---

## 1. Responsibility

The `Client` actor is the single, authoritative gateway through which all SDK-produced data exits the collection layer and enters the persistence + transmission pipeline. It is the **only** component permitted to write to the session directory and the **only** component permitted to call `Transport.enqueue()`.

**Does:**

- Accept raw `SDKEvent`, `Span`, and `ReplayChunk` submissions from any reporter plugin (fire-and-forget API surface)
- Resolve the active session from `SessionHub` on every submission to obtain the current `traceID`, `sessionSpanID`, and session directory path
- Capture a point-in-time `ContextSnapshot` from `ContextsHub` and attach it to every `SDKEvent` payload (not to spans or replay chunks)
- Fetch recent `LogEntry` records from `Datahub` and attach them as a log tail to every `SDKEvent` payload
- Enrich the combined payload with session tracing identifiers (`traceID`, `sessionSpanID`) so every event is traceable back to its originating session and trace
- Serialize enriched payloads to NDJSON wire format and validate the total payload size against the 1 MB ceiling, truncating log attachment if necessary
- Persist enriched event payloads to `{sessionDir}/events.json` (append-only NDJSON) and span payloads to `{sessionDir}/spans.json` (append-only NDJSON) via `SessionFileWriter`
- Persist raw replay chunk bytes to `{sessionDir}/replay/{sequenceNumber}.chunk` (binary, not NDJSON) via `SessionFileWriter`
- Enqueue every successfully serialized payload with `Transport` as a `TransmittablePayload` with the appropriate `TransmissionPriority`
- Expose `currentTracingContext()` as a sub-millisecond, in-memory read for plugins that need W3C `traceparent` header values for outgoing network requests
- Execute crash marker recovery at SDK init time: enumerate `{sessionsRootURL}/*/.crash_marker` files left by signal handlers in a previous process, enrich them, persist them, and enqueue them for transmission before deleting the marker files

**Does not:**

- Collect, detect, or generate events, spans, or replay data — that is the exclusive responsibility of the reporter plugin layer (APM, Crash Reporting, Session Replay, Bug Reporting, ANR)
- Own the session lifecycle (session creation, advancement, expiry) — that is `SessionHub`'s responsibility
- Manage network reachability, transmission scheduling, retry logic, or upload batching — that is `Transport`'s responsibility
- Aggregate context attributes or maintain context state — that is `ContextsHub`'s responsibility
- Buffer or ring-buffer log entries — that is `Datahub`'s responsibility
- Access the `Client` actor from a signal handler context under any circumstances — signal handlers must write raw crash markers using async-signal-safe POSIX syscalls only

---

## 2. Public Interface

```swift
import Foundation

// MARK: - TracingContext

/// The current session's tracing coordinates.
///
/// Plugins use this to inject W3C `traceparent` headers into outgoing network requests
/// and to correlate their own spans with the active session span. Obtained by calling
/// `Client.currentTracingContext()`.
///
/// Conforms to `Codable` so it can be serialized into crash marker files and recovered
/// on the next launch without requiring a live session.
public struct TracingContext: Sendable, Codable {
    /// The trace ID of the active session. Stable for the entire lifetime of one session.
    /// 128-bit, 32-character lowercase hex string (e.g. "0123456789abcdef0123456789abcdef").
    public let traceID: TraceID

    /// The span ID of the active session span (the root span of this session's trace).
    /// 64-bit, 16-character lowercase hex string (e.g. "a1b2c3d4e5f6a7b8").
    public let sessionSpanID: SpanID

    /// The span ID of the innermost currently-active APM span, if any.
    ///
    /// Nil when no APM span is open. Plugins should use this as the `parentSpanID`
    /// component in W3C header injection so network spans nest correctly under the
    /// in-flight APM span rather than directly under the session root.
    public let activeSpanID: SpanID?

    /// Returns a W3C `traceparent` header value of the form `00-<traceID>-<spanID>-01`.
    ///
    /// Uses `activeSpanID` when non-nil; falls back to `sessionSpanID` when no APM span
    /// is active. The sampling flag byte is always `01` (recorded).
    ///
    /// Example output: `"00-0123456789abcdef0123456789abcdef-a1b2c3d4e5f6a7b8-01"`
    public func w3cTraceParent() -> String
}

// MARK: - ReplayChunk

/// A bounded, sequential segment of session replay data submitted by the Session Replay plugin.
///
/// The Client is intentionally opaque to the internal encoding of `data` — it treats this as
/// raw bytes plus routing metadata. The MIME type and binary container format are decided by
/// the Session Replay plugin and the Backend contract (see Open Question §10.1).
///
/// Chunks must arrive in monotonically increasing `sequenceNumber` order within a session.
/// The Client does not validate ordering — it is the Session Replay plugin's responsibility
/// to emit chunks in order.
public struct ReplayChunk: Sendable {
    /// Monotonically increasing counter, starting at 0 for the first chunk of each session.
    /// Used as the on-disk filename: `{sessionDir}/replay/{sequenceNumber:08d}.chunk`.
    public let sequenceNumber: UInt64

    /// Wall-clock timestamp of the first captured frame in this chunk.
    /// Nanoseconds since Unix epoch.
    public let startTimeNanos: UInt64

    /// Wall-clock timestamp of the last captured frame in this chunk.
    /// Nanoseconds since Unix epoch. Must be >= `startTimeNanos`.
    public let endTimeNanos: UInt64

    /// Encoded replay segment bytes. Hard ceiling: 5 MB. Chunks exceeding this are dropped.
    public let data: Data

    /// MIME type hint forwarded to Transport and ultimately to the Backend endpoint.
    /// Example: `"application/x-luciq-replay"`. Format TBD — see Open Question §10.1.
    public let mimeType: String
}

// MARK: - EnrichedEventPayload (internal; exposed here for test-mockability)

/// The fully-enriched, serialized wire representation of one `SDKEvent`.
///
/// Constructed by `Client` after enrichment is complete. Exposed as `internal` (not `private`)
/// so the unit test suite can assert on enrichment correctness by inspecting `ndjsonData`
/// directly without routing through the full Transport stack.
///
/// Conforms to `TransmittablePayload` so it can be handed to `Transport.enqueue()` without
/// Transport needing to know anything about event structure.
internal struct EnrichedEventPayload: TransmittablePayload {
    /// Stable identifier for this payload instance. Used for deduplication in Transport.
    public let payloadID: UUID

    /// Transmission priority. Defaults to `.high` for all SDKEvent types.
    /// Configurable via `ClientConfiguration.eventTransmissionPriority`.
    public let priority: TransmissionPriority

    /// Timestamp at which enrichment completed. Nanoseconds since Unix epoch.
    public let createdAt: UInt64

    /// NDJSON-encoded bytes representing the full enriched event.
    ///
    /// Line structure:
    ///   Line 1 — event envelope: `{ "type": "event", "event": { ... }, "traceID": "...", "sessionSpanID": "...", "enrichedAt": <nanos> }`
    ///   Line 2 — context snapshot: `{ "type": "context", "deviceContext": { ... }, "appContext": { ... }, "userContext": { ... }, "featureFlags": { ... }, "capturedAt": <nanos> }`
    ///   Lines 3..N — log entries: `{ "type": "log", "id": "...", "timestamp": <nanos>, "level": "error", "tag": "...", "body": "..." }`
    ///
    /// The total byte length of `ndjsonData` is guaranteed to be <= 1 MB (enforced by Client
    /// during serialization by truncating the log tail if needed).
    internal let ndjsonData: Data

    /// Returns `ndjsonData` directly. No additional encoding step.
    public func encode() throws -> Data { ndjsonData }
}

// MARK: - Client (actor)

/// Central gateway for all SDK-produced data. Implements the Direct Attribution architecture
/// principle: reporter plugins submit raw data here and the Client enriches, persists, and
/// routes it — plugins themselves have zero storage or network awareness.
///
/// Implemented as a Swift `actor` to serialize access to shared mutable state
/// (active session reference, tracing context cache, lifecycle flags) without manual locking.
///
/// All `submit*` methods are fire-and-forget from the caller's perspective: they are called
/// with `await` (to cross the actor boundary) but do not return a result or throw. Errors
/// are logged internally and the submission is dropped rather than propagated to the plugin.
///
/// Construction:
/// ```swift
/// let client = Client(
///     configuration: ClientConfiguration(),
///     sessionHub: sessionHub,
///     contextsHub: contextsHub,
///     datahub: datahub,
///     transport: transport,
///     fileWriter: SessionFileWriter()
/// )
/// ```
public actor Client: SDKLifecycleAware {

    // MARK: - Submission: Events

    /// Submit a reporter event (crash, non-fatal, bug report, ANR, fatal hang, termination).
    ///
    /// This method performs the full enrichment pipeline:
    ///   1. Resolve the active session from `SessionHub` (drop and warn if nil)
    ///   2. Capture a `ContextSnapshot` from `ContextsHub` (use empty snapshot on failure)
    ///   3. Fetch recent logs from `Datahub` up to `configuration.maxLogsPerEvent` entries
    ///      at or above `configuration.minimumLogLevel` (use empty array on failure)
    ///   4. Build enriched payload: event + traceID + sessionSpanID + contextSnapshot + logs
    ///   5. Serialize to NDJSON; enforce 1 MB ceiling by truncating log tail if needed
    ///   6. Append NDJSON bytes to `{sessionDir}/events.json` via `SessionFileWriter`
    ///   7. Enqueue `EnrichedEventPayload` with `Transport` at `.high` priority
    ///
    /// This method never throws. All error paths are handled internally (see §5).
    ///
    /// - Parameter event: The raw event submitted by a reporter plugin.
    public func submitEvent(_ event: SDKEvent) async

    // MARK: - Submission: APM Spans

    /// Submit a completed OTel `Span` produced by the APM plugin.
    ///
    /// Validation:
    ///   - `span.endTimeNanos` must be non-nil (closed span). Open spans are dropped with a warning.
    ///   - `span.traceID` must equal the active session's `traceID`. Mismatched spans are dropped.
    ///
    /// Spans are NOT enriched with a `ContextSnapshot` — context is captured once per session
    /// in `metadata.json` / `contexts.json`. Span-level `attributes` carry any supplementary
    /// context required (e.g. active user ID, feature flags at span open time).
    ///
    /// Pipeline:
    ///   1. Resolve the active session and validate span membership
    ///   2. Append span as NDJSON to `{sessionDir}/spans.json` via `SessionFileWriter`
    ///   3. Enqueue `SpanPayload` with `Transport` at `.normal` priority
    ///
    /// - Parameter span: A fully closed `Span` (`endTimeNanos` must be non-nil).
    public func submitSpan(_ span: Span) async

    // MARK: - Submission: Replay Chunks

    /// Submit a bounded replay chunk from the Session Replay plugin.
    ///
    /// The Client is opaque to the encoding of `chunk.data`. It validates only that the
    /// chunk size does not exceed the 5 MB hard ceiling and that a session is active.
    ///
    /// Pipeline:
    ///   1. Resolve the active session from `SessionHub`
    ///   2. Validate `chunk.data.count <= 5_242_880` bytes (5 MB); drop if exceeded
    ///   3. Write raw bytes to `{sessionDir}/replay/{sequenceNumber:08d}.chunk` (binary)
    ///   4. Enqueue `ReplayChunkPayload` with `Transport` at `.normal` priority
    ///
    /// - Parameter chunk: An encoded replay segment with a monotonically increasing sequence number.
    public func submitReplayChunk(_ chunk: ReplayChunk) async

    // MARK: - Tracing Context

    /// Returns the current session's tracing coordinates for W3C header injection.
    ///
    /// This is a pure in-memory read of the cached `TracingContext` value held by the actor.
    /// It performs no I/O and involves no cross-actor hops. Guaranteed to return in < 1 ms.
    ///
    /// Returns `nil` in three situations:
    ///   - The SDK has not yet been started (`start()` not called)
    ///   - The SDK has been stopped (`stop()` called)
    ///   - No session is currently active (e.g. between session transitions)
    ///
    /// Plugins should call this immediately before injecting headers into a network request.
    /// The returned value is a snapshot — it may become stale if a session rotation occurs
    /// between the call and the request being dispatched.
    public func currentTracingContext() async -> TracingContext?

    // MARK: - Crash Marker Recovery

    /// Scans the sessions root directory for raw crash markers written by signal handlers
    /// during a previous process lifetime, enriches them, and enqueues them for transmission.
    ///
    /// **Must be called once by the SDK initializer before `start()` is called and before
    /// any plugin is started.** Calling this after `start()` is a programming error (DEBUG
    /// precondition failure; RELEASE no-op).
    ///
    /// The method is synchronous from the SDK initializer's perspective: the initializer
    /// `await`s this call before proceeding. The entire operation must complete within
    /// 500 ms for up to 10 markers.
    ///
    /// For each `.crash_marker` file found:
    ///   1. Attempt to read and decode the raw signal / exception data
    ///   2. Load the corresponding `metadata.json` from the same session directory
    ///   3. Build a `CrashEvent` with the recovered `sessionID` and signal data
    ///   4. Capture a `ContextSnapshot` from `ContextsHub` (current launch context)
    ///   5. Serialize to NDJSON
    ///   6. Append to `{sessionDir}/events.json`
    ///   7. Enqueue with `Transport` at `.high` priority
    ///   8. Delete the `.crash_marker` file
    ///
    /// Malformed or unreadable marker files are skipped individually (error logged); other
    /// markers in the same scan are still processed. The marker file is NOT deleted for
    /// malformed entries (preserves it for post-mortem investigation).
    ///
    /// - Parameter sessionDirectory: The root `luciq/sessions/` directory URL.
    public func recoverPendingCrashMarkers(from sessionDirectory: URL) async

    // MARK: - SDKLifecycleAware

    /// Activates the Client actor.
    ///
    /// During `start()`:
    ///   - Fetches the current `SessionMetadata` from `SessionHub` and caches the
    ///     `TracingContext` in actor-isolated memory for sub-millisecond reads
    ///   - Sets internal `isRunning = true` flag; submissions received before `start()`
    ///     are silently dropped
    ///   - Registers for session-change notifications from `SessionHub` so the cached
    ///     `TracingContext` is updated when a new session begins
    ///
    /// After `start()` returns, all `submit*` methods are operational.
    public func start()

    /// Deactivates the Client actor.
    ///
    /// During `stop()`:
    ///   - Sets internal `isRunning = false`; subsequent `submit*` calls are no-ops
    ///   - Waits up to `configuration.stopFlushTimeout` (default: 2.0 s) for any
    ///     in-progress `submitEvent` or `submitSpan` operation on the actor queue to complete
    ///   - Calls `Transport.flushIfNeeded()` (bounded by the same timeout budget)
    ///   - After the timeout, abandons remaining in-progress work (disk-persisted data
    ///     from previous writes is safe; in-memory-only payloads are lost)
    public func stop()
}

// MARK: - ClientProtocol (for dependency injection and testing)

/// Protocol projection of `Client` used by all reporter plugins and test doubles.
///
/// Plugins declare their dependency as `any ClientProtocol` (or a typed `some ClientProtocol`),
/// not as the concrete `Client` actor. This allows plugins to be unit-tested with a
/// `MockClient` or `SpyClient` without requiring a real session directory, Transport, or
/// ContextsHub.
///
/// The `Actor` constraint ensures Swift concurrency enforces isolation correctly for any
/// conforming type, including mock actors used in tests.
public protocol ClientProtocol: Actor {
    func submitEvent(_ event: SDKEvent) async
    func submitSpan(_ span: Span) async
    func submitReplayChunk(_ chunk: ReplayChunk) async
    func currentTracingContext() async -> TracingContext?
}

/// `Client` satisfies `ClientProtocol` without additional implementation — all four
/// methods are already declared on the actor with matching signatures.
extension Client: ClientProtocol {}

// MARK: - ClientConfiguration

/// Value-type configuration bag for `Client`. Injected at construction time and
/// immutable after `init`. All properties are `Sendable` by construction.
///
/// Default values are chosen to be safe for production use at scale. Adjust during
/// testing to tighten budgets (e.g. reduce `maxLogsPerEvent` for unit tests that
/// assert on exact payload structure).
public struct ClientConfiguration: Sendable {
    /// Maximum number of `LogEntry` records fetched from `Datahub` per event enrichment.
    /// Increasing this value increases per-event memory pressure and NDJSON payload size.
    /// The 1 MB payload ceiling is enforced regardless of this limit.
    ///
    /// Default: `100`
    public let maxLogsPerEvent: Int

    /// Minimum log level to include in event log attachment.
    /// Entries below this level are excluded from the `Datahub` query entirely.
    ///
    /// Default: `.verbose` (all log levels included)
    public let minimumLogLevel: LogLevel

    /// Maximum time `stop()` will wait for in-progress work and Transport flush to complete
    /// before abandoning. Must leave headroom within iOS background execution budget (~30 s).
    ///
    /// Default: `2.0` seconds
    public let stopFlushTimeout: TimeInterval

    /// `TransmissionPriority` assigned to all `EnrichedEventPayload` instances.
    /// Events (crashes, non-fatals, ANRs) are high-priority because they are user-impacting
    /// and time-sensitive for backend alerting.
    ///
    /// Default: `.high`
    public let eventTransmissionPriority: TransmissionPriority

    /// `TransmissionPriority` assigned to `SpanPayload` instances.
    /// APM spans are lower priority than error events; they can tolerate short transmission delays.
    ///
    /// Default: `.normal`
    public let spanTransmissionPriority: TransmissionPriority
}
```

---

## 3. Dependencies

| Dependency | Interface | Direction | Purpose |
|---|---|---|---|
| `SessionHub` | `SessionHubProtocol` — `func currentSession() async -> SessionMetadata?` | Client → SessionHub | Resolve the active session's `traceID`, `sessionSpanID`, and session directory path on every submission. Returns `nil` if no session is active. |
| `ContextsHub` | `ContextsHubProtocol` — `func currentSnapshot() async throws -> ContextSnapshot` | Client → ContextsHub | Capture a point-in-time context snapshot at event submission time. Attached to every `SDKEvent` enrichment. Not called for spans or replay chunks. |
| `Datahub` | `DatahubProtocol` — `func recentLogs(limit: Int, minimumLevel: LogLevel) async -> [LogEntry]` | Client → Datahub | Fetch the most recent N log entries for attachment to event payloads. Not called for spans or replay chunks. |
| `Transport` | `TransportProtocol` — `func enqueue(_ payload: any TransmittablePayload) async throws` | Client → Transport | Enqueue enriched payloads for queuing, batching, and network transmission. Client is the sole caller of `enqueue`. |
| `SessionFileWriter` | Internal service — `func append(_ data: Data, to url: URL) async throws` and `func write(_ data: Data, to url: URL) async throws` | Client → FileSystem | Persist NDJSON event and span lines to session files (append-only) and write binary replay chunks. Performs I/O on its own serial `DispatchQueue`, not on the actor executor. |
| Reporter plugins (APM, Crash, BugReport, ANR, SessionReplay) | `ClientProtocol` | Plugins → Client | Submit collected data to the gateway. Dependency is inverted: plugins hold a `ClientProtocol` reference injected by the SDK coordinator, not a concrete `Client`. |
| SDK Coordinator / `SDKLifecycle` | `SDKLifecycleAware` | SDK-010 → Client | Start and stop the Client as part of the SDK-wide lifecycle sequence. The coordinator calls `recoverPendingCrashMarkers` before `start()`. |

**Dependency graph (this component only):**

```
Reporter Plugins
  │  submitEvent / submitSpan / submitReplayChunk
  ▼
Client (actor) ──────── SessionHub  (reads: traceID, sessionDir)
  │              ──────── ContextsHub (reads: ContextSnapshot, on events only)
  │              ──────── Datahub     (reads: [LogEntry], on events only)
  │              ──────── SessionFileWriter (writes: events.json, spans.json, replay/*.chunk)
  └──────────────────────── Transport  (enqueues: TransmittablePayload)
```

---

## 4. Data Flow

### 4a. SDKEvent Submission (happy path)

```
Reporter Plugin
  │
  │  await client.submitEvent(.nonFatal(nonFatalEvent))
  ▼
Client.submitEvent(_:)                             [actor executor — serial]
  │
  ├─ [Guard] isRunning == true (else: no-op, return)
  │
  ├─ Step 1: await sessionHub.currentSession()
  │            → SessionMetadata(
  │                sessionID:    SpanID("a1b2c3d4e5f6a7b8"),
  │                traceID:      TraceID("0123456789abcdef0123456789abcdef"),
  │                startTimeNanos: 1740835100000000000,
  │                isGhost:      false
  │              )
  │            [nil → log .warn, increment missedEventCounter, return]
  │
  ├─ Step 2: await contextsHub.currentSnapshot()
  │            → ContextSnapshot(
  │                deviceContext: DeviceContext(model: "iPhone16,2", osVersion: "18.3.1", ...),
  │                appContext:    AppContext(appVersion: "4.2.1", sdkVersion: "2.0.0", ...),
  │                userContext:   UserContext(userID: "u-42", email: nil, ...),
  │                featureFlags:  ["dark_mode": "enabled"],
  │                capturedAt:    1740835200000000000
  │              )
  │            [throws → use empty ContextSnapshot, log .warn, continue]
  │
  ├─ Step 3: await datahub.recentLogs(
  │                limit: configuration.maxLogsPerEvent,   // 100
  │                minimumLevel: configuration.minimumLogLevel // .verbose
  │              )
  │            → [
  │                LogEntry(level: .error, tag: "network", body: "timeout on /api/checkout"),
  │                LogEntry(level: .warn,  tag: "session", body: "background threshold reached"),
  │                ...  // up to 100 entries, newest first
  │              ]
  │            [throws / empty → use [], log .debug, continue]
  │
  ├─ Step 4: Enrich in-memory
  │            enrichedPayload = {
  │              event:           nonFatalEvent,
  │              traceID:         "0123456789abcdef0123456789abcdef",
  │              sessionSpanID:   "a1b2c3d4e5f6a7b8",
  │              contextSnapshot: <ContextSnapshot from Step 2>,
  │              logs:            [<LogEntry>, ...],
  │              enrichedAt:      clock.nowNanos()
  │            }
  │
  ├─ Step 5: Serialize to NDJSON
  │            Line 1: {"type":"event","event":{...},"traceID":"0123456789abcdef...","sessionSpanID":"a1b2c3d4...","enrichedAt":1740835200000001234}
  │            Line 2: {"type":"context","deviceContext":{...},"appContext":{...},"userContext":{...},"featureFlags":{...},"capturedAt":1740835200000000000}
  │            Line 3: {"type":"log","id":"uuid","timestamp":1740835199000000000,"level":"error","tag":"network","body":"timeout on /api/checkout"}
  │            ...
  │            Line N: {"type":"log", ...}
  │            [total bytes > 1_048_576 → truncate log lines from the tail until ≤ 1 MB]
  │            [serialization throws → log .error, increment missedEventCounter, return]
  │
  ├─ Step 6: await fileWriter.append(ndjsonData, to: sessionDir.appendingPathComponent("events.json"))
  │            [throws → log .error with sessionID, continue to Step 7 — payload still valid in memory]
  │
  └─ Step 7: await transport.enqueue(
                 EnrichedEventPayload(
                   payloadID: UUID(),
                   priority: configuration.eventTransmissionPriority,  // .high
                   createdAt: clock.nowNanos(),
                   ndjsonData: ndjsonData
                 )
               )
               [throws → log .error with payloadID, payload lost]
```

### 4b. Span Submission (APM)

```
APM Plugin
  │
  │  await client.submitSpan(span)
  ▼
Client.submitSpan(_:)                              [actor executor — serial]
  │
  ├─ [Guard] isRunning == true
  │
  ├─ Step 1: Validate span.endTimeNanos != nil
  │            [nil → log .warn("Attempted to submit open span '\(span.name)'"), return]
  │
  ├─ Step 2: await sessionHub.currentSession()
  │            [nil → log .warn, return]
  │
  ├─ Step 3: Validate span.traceID == session.traceID
  │            [mismatch → log .warn("Span traceID \(span.traceID) != session traceID \(session.traceID)"), return]
  │
  ├─ Step 4: Serialize span to NDJSON line
  │            {"type":"span","traceID":"...","spanID":"...","parentSpanID":"...","name":"network.request","kind":"SPAN_KIND_CLIENT","startTimeNanos":...,"endTimeNanos":...,"attributes":{...},"status":{...}}
  │
  ├─ Step 5: await fileWriter.append(spanNDJSON, to: sessionDir.appendingPathComponent("spans.json"))
  │            [throws → log .error, continue to Step 6]
  │
  └─ Step 6: await transport.enqueue(
                 SpanPayload(
                   span: span,
                   priority: configuration.spanTransmissionPriority  // .normal
                 )
               )
               [throws → log .error with span.spanID]
```

### 4c. Replay Chunk Submission

```
Session Replay Plugin
  │
  │  await client.submitReplayChunk(ReplayChunk(sequenceNumber: 17, data: <2.1 MB>, mimeType: "application/x-luciq-replay"))
  ▼
Client.submitReplayChunk(_:)                       [actor executor — serial]
  │
  ├─ [Guard] isRunning == true
  │
  ├─ Step 1: Validate chunk.data.count <= 5_242_880 (5 MB)
  │            [exceeded → log .error("Replay chunk \(chunk.sequenceNumber) exceeds 5 MB ceiling (\(chunk.data.count) bytes). Dropping."), return]
  │
  ├─ Step 2: await sessionHub.currentSession()
  │            [nil → log .warn, return]
  │
  ├─ Step 3: Construct filename
  │            let filename = String(format: "%08d.chunk", chunk.sequenceNumber)
  │            let chunkURL = sessionDir.appendingPathComponent("replay/\(filename)")
  │
  ├─ Step 4: await fileWriter.write(chunk.data, to: chunkURL)
  │            [throws → log .error with sequenceNumber, continue to Step 5]
  │
  └─ Step 5: await transport.enqueue(
                 ReplayChunkPayload(
                   chunk: chunk,
                   priority: .normal
                 )
               )
               [throws → log .error with sequenceNumber]
```

### 4d. Crash Marker Recovery (SDK init, before plugins start)

```
SDK Coordinator (during init, before start())
  │
  │  await client.recoverPendingCrashMarkers(from: sessionsRootURL)
  ▼
Client.recoverPendingCrashMarkers(from:)           [actor executor — serial]
  │
  ├─ [Guard] isRunning == false (called pre-start)
  │            [isRunning == true → DEBUG: preconditionFailure, RELEASE: log .warn, return]
  │
  ├─ Step 1: Enumerate {sessionsRootURL}/*/.crash_marker using FileManager
  │            (synchronous enumeration on actor executor — acceptable at init time only)
  │            → [
  │                URL(".../sessions/a1b2c3d4e5f6a7b8/.crash_marker"),
  │                URL(".../sessions/b2c3d4e5f6a7b801/.crash_marker"),
  │                URL(".../sessions/zzzzzmalformed/.crash_marker")   // malformed
  │              ]
  │
  ├─ Step 2: For each marker URL (sequential):
  │
  │   ├─ a. Read marker file bytes
  │   │       [unreadable → log .error("Cannot read crash marker at \(url.path). Skipping."), continue]
  │   │
  │   ├─ b. Decode marker payload (signal number, timestamp, thread state)
  │   │       [decode failure → log .error("Malformed crash marker at \(url.path). Skipping."), continue (do NOT delete)]
  │   │
  │   ├─ c. Load metadata.json from the parent session directory
  │   │       [missing or decode failure → log .error, continue (do NOT delete)]
  │   │
  │   ├─ d. Build CrashEvent:
  │   │       CrashEvent(
  │   │         id:              UUID(),
  │   │         timestamp:       markerPayload.timestamp,
  │   │         type:            .signal,
  │   │         signal:          markerPayload.signalName,
  │   │         exceptionName:   nil,
  │   │         exceptionReason: nil,
  │   │         stackTrace:      markerPayload.stackFrames,
  │   │         sessionID:       recoveredMetadata.sessionID
  │   │       )
  │   │
  │   ├─ e. await contextsHub.currentSnapshot()   (current launch context — best available)
  │   │       [throws → use empty ContextSnapshot, log .warn]
  │   │
  │   ├─ f. Serialize CrashEvent + context to NDJSON (same format as submitEvent)
  │   │       [serialization failure → log .error, continue (do NOT delete marker)]
  │   │
  │   ├─ g. await fileWriter.append(ndjsonData, to: "{sessionDir}/events.json")
  │   │       [throws → log .error, continue to h — in-memory payload still valid]
  │   │
  │   ├─ h. await transport.enqueue(EnrichedEventPayload(ndjsonData, priority: .high))
  │   │       [throws → log .error with marker URL]
  │   │
  │   └─ i. Delete .crash_marker file (best-effort; failure → log .warn, do not abort)
  │
  └─ Step 3: Return → SDK Coordinator proceeds to call start() and then start all plugins
```

---

## 5. Error Handling

| Failure | Behavior | Recoverable? |
|---|---|---|
| `SessionHub.currentSession()` returns `nil` (no active session, SDK stopped, or between session rotations) | Log SDK-internal warning at `.warn`. Drop the submission (event, span, or chunk). Increment the `missedEventCounter` telemetry counter for events. For spans and chunks: drop silently. | No — the absence of a session is intentional state; the caller cannot retry meaningfully. |
| `ContextsHub.currentSnapshot()` throws or times out during event enrichment | Proceed with enrichment using an empty `ContextSnapshot` (all device/app/user fields at zero values). Log at `.warn` with the error description. Do not drop the event. | Partial — event is submitted and transmitted with degraded context. The Backend must tolerate empty context. |
| `Datahub.recentLogs(...)` returns empty array or throws | Proceed with enrichment with `logs: []`. Log at `.debug` (expected at SDK startup before any logs are recorded). Do not drop the event. | Yes — event is complete and valid; log attachment is optional. |
| NDJSON serialization failure (e.g. non-UTF-8 string in attributes, `JSONEncoder` internal error) | Log at `.error` with the event ID and error description. Drop this specific event. Increment `missedEventCounter`. Do not attempt to enqueue a partially-serialized payload. | No — a corrupt payload must not be enqueued or written to disk. |
| `SessionFileWriter.append()` or `.write()` fails (disk full, permissions error, sandbox violation) | Log at `.error` with the file URL and error description. Continue to `Transport.enqueue()` — the in-memory `EnrichedEventPayload` is still valid for transmission even though disk persistence failed. On next launch, the event will not be recoverable from disk (already lost). | Partial — transmission may succeed; disk-side persistence and local replay audit are lost. |
| `Transport.enqueue()` throws | Log at `.error` with the `payloadID`. The payload is lost from Client's perspective. Transport owns all retry logic; Client does not re-enqueue or buffer. | No — this is a Transport-layer failure; Client cannot recover it. |
| Span submitted with `endTimeNanos == nil` (open/in-flight span) | Log at `.warn` with the span name and span ID. Drop the span. No disk write. No Transport enqueue. | No — this is a caller bug (APM plugin submitted an incomplete span). |
| Span submitted with `traceID != session.traceID` (stale plugin reference after session rotation) | Log at `.warn` with both trace IDs and the span name. Drop the span. | No — indicates the plugin is using a stale reference. Plugin must re-fetch `currentTracingContext()` after each session rotation. |
| `ReplayChunk.data.count > 5_242_880` (exceeds 5 MB hard ceiling) | Log at `.error` with the sequence number and actual byte count. Drop the chunk. No disk write. No Transport enqueue. | No — oversized chunks indicate a Session Replay plugin bug. |
| Crash marker file is unreadable (permissions, deleted between enumeration and read) | Log at `.error` with the file URL. Skip this marker. Continue with remaining markers. Do not delete the marker file. | Partial — other markers are still processed. |
| Crash marker file content is malformed or fails decoding | Log at `.error` with the file URL and decode error. Skip this marker. Continue with remaining markers. Do not delete the marker file (preserve for post-mortem). | Partial — other markers still processed. The malformed marker remains on disk for investigation. |
| `recoverPendingCrashMarkers(from:)` called after `start()` | In DEBUG builds: `preconditionFailure("recoverPendingCrashMarkers must be called before start()")`. In RELEASE builds: log at `.warn`, no-op return. | N/A — this is a programming error in the SDK coordinator. |
| `stop()` flush timeout exceeded (in-progress `submitEvent` still running) | Abandon remaining queued actor work. Log at `.warn("Client stop() flush timeout exceeded after \(configuration.stopFlushTimeout)s")`. Any in-progress disk write is abandoned; any in-memory payload not yet enqueued is lost. Already-persisted data is safe on disk. | Partial — persisted payloads survive; in-flight payloads may be lost. |
| `start()` called when already started (double-start) | No-op. Log at `.debug`. Do not re-initialize state or re-fetch session. | Yes — idempotent guard. |

---

## 6. Threading & Concurrency

### Actor isolation

`Client` is a Swift `actor`. All mutable state — `isRunning: Bool`, `cachedTracingContext: TracingContext?`, `missedEventCounter: Int`, and any in-flight enrichment state — is actor-isolated and protected by the actor's serial executor. No additional `NSLock`, `os_unfair_lock`, or `DispatchSemaphore` is required or permitted inside the actor.

`ClientConfiguration` is a `Sendable` struct injected at `init` time. It is immutable after construction and freely readable from the actor without synchronization concerns.

### Calling conventions

All `submit*` methods and `currentTracingContext()` are `async` and can be called from any Swift concurrency context: `Task { }`, `@MainActor`-isolated code, other actors, or detached tasks. The `await` at the actor boundary is the only synchronization point — there is no further blocking inside the actor beyond the `await`s to downstream actors.

Callers must NOT hold strong latency expectations on `submit*` returns. The actor may queue multiple concurrent submissions; each submission runs to completion before the next begins (Swift actor serialization guarantee).

### Signal handler constraint (hard rule)

Signal handlers (SIGSEGV, SIGABRT, SIGBUS, SIGILL, Mach exception handlers) execute on arbitrary threads outside Swift concurrency. They **must never** interact with the `Client` actor in any way — no `Task { await client.submitEvent(...) }`, no direct access to actor-isolated properties. The actor executor is not async-signal-safe and accessing it from a signal handler can cause deadlocks or undefined behavior.

Signal handlers must write crash markers using only POSIX async-signal-safe functions: `open(2)`, `write(2)`, `close(2)`. The marker file format must be decodable by `recoverPendingCrashMarkers` on the next launch without any runtime type information.

### File I/O threading

`SessionFileWriter` performs all disk operations on its own private serial `DispatchQueue` (e.g. `DispatchQueue(label: "com.luciq.session-file-writer", qos: .utility)`). It exposes async Swift wrappers using `withCheckedThrowingContinuation` or `withCheckedContinuation`. The Client `await`s these continuations, which suspends the actor task and releases the actor executor to process other work while the disk write is in flight.

Consequence: multiple `submitEvent` calls that are `await`-ed concurrently by different tasks will be serialized by the actor, but the disk I/O for each is non-blocking from the actor executor's perspective. The actor will not deadlock waiting for I/O.

### Downstream actor hops

`ContextsHub`, `Datahub`, `SessionHub`, and `Transport` are each independently actor-isolated components. Calls to them from `Client` cross actor boundaries with `await`. The order of cross-actor awaits within `submitEvent` is:

```
submitEvent enters Client actor
  → await sessionHub.currentSession()     [hop to SessionHub actor]
  → (back on Client actor executor)
  → await contextsHub.currentSnapshot()   [hop to ContextsHub actor]
  → (back on Client actor executor)
  → await datahub.recentLogs(...)         [hop to Datahub actor]
  → (back on Client actor executor)
  → [in-memory enrichment + serialization — no actor hops]
  → await fileWriter.append(...)          [hop to SessionFileWriter DispatchQueue]
  → (back on Client actor executor)
  → await transport.enqueue(...)          [hop to Transport actor]
  → (back on Client actor executor)
  → return
```

The three downstream reads (SessionHub, ContextsHub, Datahub) could theoretically be parallelized with `async let`. However, this is deliberately left sequential in the initial implementation to keep the control flow simple and the error handling linear. Parallelization can be introduced as a performance optimization if profiling shows the sequential await chain exceeds the 50 ms P95 budget under load.

### `@Sendable` requirements

`SDKEvent`, `Span`, `ReplayChunk`, `TracingContext`, `EnrichedEventPayload`, and `ClientConfiguration` all conform to `Sendable`. This is required for safe transmission across actor boundaries. The Swift compiler enforces this at the call site — any `SDKEvent` variant that contains a non-`Sendable` type will produce a compile-time warning or error.

### Background execution

The `Client` actor does not directly register for `UIApplication` lifecycle notifications. Background execution and flush-on-background behavior is coordinated by the SDK Lifecycle (SDK-010) coordinator, which calls `stop()` (or a dedicated `backgroundFlush()` hook) in response to `applicationDidEnterBackground`. The `stop()` method's 2-second flush timeout is calibrated to complete well within iOS's ~30-second background execution window.

---

## 7. Performance Constraints

| Metric | Budget | Notes |
|---|---|---|
| `submitEvent` end-to-end latency (from actor entry to disk write complete + Transport enqueue) | < 50 ms (P95) on device | Measured on iPhone 12 (A14 Bionic) or equivalent. Includes 3 cross-actor hops + serialization + 1 disk append + 1 Transport enqueue. |
| `submitSpan` end-to-end latency | < 20 ms (P95) | Only 1 cross-actor hop (SessionHub validation) + serialization + disk append + Transport enqueue. No context or log fetch. |
| `submitReplayChunk` end-to-end latency | < 30 ms (P95) | 1 cross-actor hop + binary disk write + Transport enqueue. Actual time is dominated by chunk size (e.g. 2 MB write ≈ 5-10 ms on NVMe flash). |
| `currentTracingContext()` latency | < 1 ms | Pure actor-isolated memory read. No I/O, no cross-actor hops. |
| Memory overhead of in-flight enrichment (per `submitEvent`) | < 512 KB | Includes the `ContextSnapshot`, `[LogEntry]` array, NDJSON-encoded `Data`. Actor serialization means at most one enrichment is in flight at a time. |
| `recoverPendingCrashMarkers` total wall time | < 500 ms for ≤ 10 markers | This is an SDK init blocker. The budget assumes sequential processing; markers are read, decoded, serialized, and written before the next marker is started. |
| Maximum NDJSON payload size per single event | 1 MB (1,048,576 bytes) | Enforced by truncating log lines from the tail during Step 5 of `submitEvent`. The event envelope (Line 1) and context line (Line 2) are never truncated — only log lines are candidates for truncation. |
| Maximum replay chunk size | 5 MB (5,242,880 bytes) | Enforced at the start of `submitReplayChunk`. Chunks exceeding this limit are dropped. |
| Disk write per `submitEvent` (`events.json` append) | Single `write(2)` syscall where possible (< 4 KB typical) | `SessionFileWriter` should open the file with `O_APPEND` to let the kernel serialize concurrent writes at the syscall level. Typical event NDJSON is 1-3 KB for simple non-fatals; log-heavy events may be up to 1 MB. |
| Maximum concurrent in-flight `submit*` operations | 1 (actor serialization guarantee) | Swift's actor model serializes all async calls. Callers with high submission rates will queue implicitly. No additional throttling needed at this layer. |
| `stop()` flush timeout | 2.0 s (configurable via `ClientConfiguration.stopFlushTimeout`) | Must complete within iOS background execution window. The 2.0 s default leaves ~28 s headroom for Transport and other teardown. |

---

## 8. Platform-Specific Notes

### Minimum deployment target

iOS 13.0 is the SDK-wide minimum deployment target. The Swift `actor` keyword and `async`/`await` require Swift 5.5 and are back-deployed to iOS 13 via the Swift concurrency runtime library distributed with Xcode 13+. Confirm with the build team that the SDK's minimum supported Xcode version is Xcode 13 or later and that the `SWIFT_DEPLOYMENT_TARGET` is set to `13.0`.

Typed throws (`throws(SomeError)`) require Swift 6.0. If the project targets Swift 5.9-5.10, use untyped `throws` in `SessionFileWriter`'s async wrappers. The `Client` itself does not surface thrown errors to callers.

### App Extensions

App extensions (Share Extension, Notification Content Extension, Widget Extension, etc.) cannot access `UIApplication.shared` and do not run a full app lifecycle. The `Client` must not import or call any `UIApplication` API directly. Any UIKit-dependent behavior (background task registration, scene lifecycle observation) must be:

1. Gated behind `#if canImport(UIKit) && !os(watchOS)` AND a runtime check for app extension context (e.g. `Bundle.main.bundlePath.hasSuffix(".appex")`), or
2. Delegated entirely to the SDK Lifecycle coordinator (SDK-010), which IS responsible for UIKit integration.

The `Client` actor itself is UIKit-free and can be safely instantiated in extension targets.

### Background execution limits

iOS grants approximately 30 seconds of background execution time after `applicationDidEnterBackground`. The `Client.stop()` flush is bounded to 2 seconds (configurable). Engineers must not increase `stopFlushTimeout` beyond 10 seconds without measuring the impact on background execution budget consumed by downstream components (Transport, ContextsHub teardown, etc.).

`BGProcessingTask` and `URLSession` background transfer sessions are managed by Transport (SDK-006), not by Client. Client does not need to register background task identifiers.

### Memory pressure

On `UIApplication.didReceiveMemoryWarning` (observed by the SDK coordinator, NOT by Client directly), the SDK coordinator may call a `Client.purgeCaches()` method (if defined) to release any optionally-cached `ContextSnapshot`. In practice, Client should not hold a `ContextSnapshot` in memory beyond the duration of a single `submitEvent` call — the snapshot is fetched fresh for each event. The actor's memory footprint at rest should be limited to:

- `cachedTracingContext: TracingContext?` (~80 bytes)
- `isRunning: Bool` (1 byte)
- `missedEventCounter: Int` (8 bytes)
- References to the five injected dependencies (5 × 8 bytes = 40 bytes)

### Signal handlers and crash reporting

Signal handlers and Mach exception ports registered by the Crash Reporting plugin (SDK-007) execute on threads that are outside the Swift concurrency runtime. These handlers:

- Must NOT call any Swift `async` function
- Must NOT interact with any Swift `actor` (including `Client`)
- Must NOT call `malloc`, `free`, or any non-async-signal-safe function
- MUST write crash markers using only `open(2)`, `write(2)`, `close(2)`, `strlcpy`, and similar POSIX primitives

The crash marker file format must be a flat binary or simple C-string layout that can be decoded by `recoverPendingCrashMarkers` without Swift's runtime type system (since the writing process may have a corrupt heap at time of write).

### File system sandboxing and iCloud backup

The session directory is located at:

```
<app-container>/Library/Application Support/luciq/sessions/{session_id}/
```

This path is:
- **Excluded from iCloud backup** — set `URLResourceKey.isExcludedFromBackupKey = true` on the `luciq/` root directory at first access. Failure to do this causes App Store review rejection for SDKs that store large data in iCloud-backed directories.
- **Not cleared on low storage** — `Library/Application Support/` is not purged by iOS automatically. The SDK coordinator (or Transport) must implement a session directory retention policy (e.g. delete sessions older than N days).
- **App Group accessible** — if the SDK is used in both the main app target and an app extension, both must access the session directory via a shared App Group container (`FileManager.default.containerURL(forSecurityApplicationGroupIdentifier:)`). See Open Question §10.4 regarding multi-process write safety.

### Swift Concurrency task priority

`submitEvent`, `submitSpan`, and `submitReplayChunk` run on the actor's executor at whatever priority the calling `Task` carries. Plugins should submit from `Task.detached(priority: .utility)` or equivalent to avoid elevating I/O-bound work to `.userInteractive` priority, which would interfere with UI responsiveness.

---

## 9. Testing Contract

### Mockable boundaries

All five external dependencies are protocol-typed, allowing complete substitution in tests:

| Boundary | Test Double | Purpose |
|---|---|---|
| `SessionHubProtocol` | `MockSessionHub` (stub returning fixed `SessionMetadata` or `nil`) | Control session presence, `traceID`, and session directory path in isolation |
| `ContextsHubProtocol` | `MockContextsHub` (stub returning fixed `ContextSnapshot` or throwing) | Test enrichment with/without context, and error handling when `ContextsHub` fails |
| `DatahubProtocol` | `MockDatahub` (stub returning fixed `[LogEntry]` or empty) | Test log attachment, truncation at 1 MB ceiling, and empty-log path |
| `TransportProtocol` | `SpyTransport` (captures all enqueued `TransmittablePayload`s in an array) | Assert payload count, priority, payload type, and decoded NDJSON content |
| `SessionFileWriter` | `InMemorySessionFileWriter` (writes to `[URL: Data]` dictionary, never touches disk) | Assert exact bytes written to each file path; test error injection by throwing on specific URLs |

The `ClientProtocol` itself is the mockable boundary for all plugin-level tests — plugins never need a real `Client` in their unit tests.

### Key test scenarios

| # | Scenario | Expected Outcome |
|---|---|---|
| 1 | `submitEvent(.nonFatal(...))` with all dependencies healthy, session active | `SpyTransport` receives exactly 1 payload with `.high` priority. `InMemorySessionFileWriter` has a non-empty `events.json` entry. Payload NDJSON Line 1 contains the correct `traceID` and `sessionSpanID`. |
| 2 | `submitEvent(...)` when `MockSessionHub` returns `nil` | Zero writes to `InMemorySessionFileWriter`. Zero payloads in `SpyTransport`. `missedEventCounter` increments by 1. No error thrown to caller. |
| 3 | `submitEvent(...)` when `MockContextsHub` throws | Event is still written to `events.json`. `SpyTransport` receives 1 payload. NDJSON Line 2 contains an empty context (all nil/zero fields). A `.warn`-level log is emitted. |
| 4 | `submitEvent(...)` when `MockDatahub` returns an empty `[LogEntry]` | Event is written with `logs: []` in NDJSON (no log lines after Line 2). `SpyTransport` receives 1 payload. No error emitted. |
| 5 | `submitEvent(...)` with 200 log entries that would produce a NDJSON payload > 1 MB | `ndjsonData.count <= 1_048_576`. Log lines are truncated from the tail. Event envelope (Line 1) and context line (Line 2) are present and intact. |
| 6 | `submitEvent(...)` when `InMemorySessionFileWriter.append()` throws | `SpyTransport` still receives 1 payload (in-memory payload is valid). An `.error`-level log is emitted. No crash or thrown error reaches the caller. |
| 7 | `submitSpan(span)` where `span.endTimeNanos == nil` | Zero writes to `spans.json`. Zero payloads in `SpyTransport`. A `.warn`-level log citing the span name is emitted. |
| 8 | `submitSpan(span)` where `span.traceID` does not match `session.traceID` | Zero writes to `spans.json`. Zero payloads in `SpyTransport`. A `.warn`-level log citing both trace IDs is emitted. |
| 9 | `submitSpan(span)` healthy path (closed span, matching traceID) | `InMemorySessionFileWriter` has a non-empty `spans.json` entry. `SpyTransport` receives 1 payload with `.normal` priority. |
| 10 | `submitReplayChunk(chunk)` where `chunk.data.count == 5_242_881` (exceeds 5 MB ceiling by 1 byte) | Zero writes to `replay/`. Zero payloads in `SpyTransport`. An `.error`-level log citing the sequence number and byte count is emitted. |
| 11 | `submitReplayChunk(chunk)` healthy path (sequence number 17, data within ceiling) | `InMemorySessionFileWriter` has an entry at `{sessionDir}/replay/00000017.chunk` with the exact chunk bytes. `SpyTransport` receives 1 payload with `.normal` priority. |
| 12 | `currentTracingContext()` called before `start()` | Returns `nil`. |
| 13 | `currentTracingContext()` called after `start()` with active session | Returns a `TracingContext` with correct `traceID` and `sessionSpanID`. `w3cTraceParent()` returns a string matching the regex `^00-[0-9a-f]{32}-[0-9a-f]{16}-01$`. |
| 14 | `currentTracingContext()` called with an active APM span (`activeSpanID` non-nil) | `w3cTraceParent()` uses `activeSpanID` as the span ID component, not `sessionSpanID`. |
| 15 | `recoverPendingCrashMarkers` with 2 valid markers and 1 malformed marker in the sessions root | 2 payloads enqueued in `SpyTransport` at `.high` priority. 2 valid marker files are deleted. Malformed marker file is NOT deleted. `.error`-level log emitted for malformed marker. Total wall time < 500 ms. |
| 16 | `recoverPendingCrashMarkers` called after `start()` in a DEBUG build | `preconditionFailure` is triggered (tested via `XCTExpectFailure` or by running this path only in RELEASE mode). In RELEASE: no-op, `.warn` log emitted. |
| 17 | 50 concurrent `submitEvent` calls from 50 different detached `Task`s | All 50 calls complete without data races (confirmed by Thread Sanitizer). `SpyTransport` receives exactly 50 payloads. `InMemorySessionFileWriter`'s `events.json` contains exactly 50 NDJSON lines with no interleaved partial lines. |
| 18 | `stop()` called immediately after `submitEvent` is enqueued | In-progress `submitEvent` (if mid-execution) completes. Subsequent `submitEvent` calls are no-ops. `SpyTransport.flushIfNeeded()` is called once. No crash or data race. |
| 19 | `submitEvent(.crash(...))` — crash event enriched with correct `CrashType` and signal name in NDJSON | NDJSON Line 1 `event.type == "signal_crash"` and `event.signal == "SIGSEGV"` (or the signal provided). Priority is `.high`. |
| 20 | `submitEvent(.bugReport(...))` with non-empty `attachments` array | Event NDJSON is written and enqueued. Attachment handling is deferred (see Open Question §10.3). No attachment data is written by Client. The `attachments` array appears as-is in the serialized event payload. |

---

## 10. Open Questions

- [ ] **10.1 — Replay wire format:** The MIME type and binary container format of `ReplayChunk.data` are not yet specified. The Backend's expected format for replay chunk files is unknown. Does the Backend accept raw opaque bytes, or does it require a specific envelope (e.g. FlatBuffers, protobuf, custom binary header)? The Client is designed to be pass-through for replay bytes, but if a Backend wrapper envelope is required, Client must be updated to apply it. Owner: Session Replay + Backend teams. Blocks: T8 and T22 replay path.

- [ ] **10.2 — Backend wire format for events.json and spans.json:** The NDJSON structure used for persistence and transmission is described at a high level in this spec (type-tagged JSON objects). The exact field names, schema version header, and envelope structure require a formal Backend API contract. Specifically: (a) Is there a manifest/header line at the top of each NDJSON file? (b) Are there schema version fields on each line? (c) What is the exact JSON key for each `SDKEvent` variant? This must be resolved before serialization code is written in T22. Owner: Backend + SDK teams. Blocks: T22.

- [ ] **10.3 — BugReportEvent attachment handling:** `BugReportEvent.attachments: [AttachmentRef]` references binary blobs (screenshots, video clips) at file URLs. This spec does not define how attachments are transmitted — are they enqueued as separate `TransmittablePayload` entries alongside the event NDJSON? Are they multipart-encoded into the same HTTP request as the event? What happens if the attachment file is deleted between submission and transmission (e.g. temp file eviction)? Client currently serializes the `AttachmentRef` metadata only (no binary read). Owner: Bug Reporting + Backend teams. Blocks: T24.

- [ ] **10.4 — Multi-process session directory safety (App Groups):** If the SDK runs in both the main app process and an app extension process simultaneously, both processes may call `SessionFileWriter.append()` on the same `events.json` file at the same time. The current design assumes single-process write access. Resolution options: (a) `flock(2)` advisory locking in `SessionFileWriter`, (b) separate per-process session subdirectories merged at sync time, (c) disallow SDK use in extension targets without explicit App Group isolation mode. Owner: SDK Architecture team. Blocks: any App Extension integration.

- [ ] **10.5 — Log attachment truncation strategy:** When log lines push the event NDJSON past the 1 MB ceiling, the current spec says "truncate log lines from the tail." The tail-truncation strategy drops the oldest logs (those appended first). An alternative is to drop the newest logs first (preserve the most recent behavior context) or to truncate individual log `body` strings. The Backend's preference for which logs matter most during crash analysis is unknown. Owner: Backend + Product teams. Blocks: T22 serialization implementation.

- [ ] **10.6 — Crash recovery context accuracy:** During `recoverPendingCrashMarkers`, Client calls `ContextsHub.currentSnapshot()` to obtain the context of the new (recovery) launch, not the crashed session. This means the crash event is enriched with the new launch's context (which may differ: new OS version after update, different user logged in after logout/login, etc.). A more accurate alternative is to read `contexts.json` from the crashed session directory and use that snapshot. This requires `SessionFileWriter` to support a read path, or a separate `SessionContextReader` service. Owner: Crash Reporting + SDK Architecture teams. Blocks: T25.

- [ ] **10.7 — Ghost session handling:** `SessionMetadata.isGhost == true` indicates a pre-configuration ghost session. This spec does not define differentiated Client behavior for ghost session submissions. Should events submitted during a ghost session be: (a) held in a local buffer and flushed if the session is materialized, (b) discarded if the session is never materialized, or (c) forwarded to Transport as normal (ghost sessions are transmitted if materialized, dropped by Transport if the session is purged)? The answer affects the completeness of crash events that occur between process load and `configure()` call. Owner: Session Architecture team. Blocks: SDK-008 + T22.

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial component-level spec authored from parent module spec (SDK-005 `gateway.md`) and architecture context. All 10 sections populated. 20 test scenarios defined. 7 open questions carried forward from parent spec. |
