# Module Spec: Client (Gateway)

> **Spec ID:** SDK-005
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** Client / Gateway — T5 (Client Contract), T22 (Client Implementation)

---

## 1. Responsibility

**Does:** Acts as the single gateway through which all SDK-produced data (events, spans, replay chunks) flows outward. Owns payload enrichment (tracing context, context snapshot, log tail), persistence to the session directory, and enqueuing with Transport. Is the only module permitted to write to the session directory or call `Transport.enqueue()`.

**Does not:** Collect or detect data — that is the responsibility of product plugins (APM, Crash Reporting, Session Replay, Bug Reporting). Does not manage Transport scheduling, retry logic, or network reachability. Does not own or advance the session lifecycle; Session Hub is responsible for session state transitions.

---

## 2. Component Index

| Spec ID | Component | File | Status |
|---|---|---|---|
| SDK-005.1 | Client actor + ClientProtocol + TracingContext + ReplayChunk + ClientConfiguration | [gateway/client.md](gateway/client.md) | Draft |

---

## 3. Public Interface (Protocol Level)

```swift
// MARK: - Value Types

public struct TracingContext: Sendable, Codable {
    public let traceID: TraceID
    public let sessionSpanID: SpanID
    public let activeSpanID: SpanID?
    public func w3cTraceParent() -> String
}

public struct ReplayChunk: Sendable {
    public let sequenceNumber: UInt64
    public let startTimeNanos: UInt64
    public let endTimeNanos: UInt64
    public let data: Data
    public let mimeType: String
}

public struct ClientConfiguration: Sendable {
    public let maxLogsPerEvent: Int               // default: 100
    public let minimumLogLevel: LogLevel          // default: .verbose
    public let stopFlushTimeout: TimeInterval     // default: 2.0
    public let eventTransmissionPriority: TransmissionPriority  // default: .high
    public let spanTransmissionPriority: TransmissionPriority   // default: .normal
}

// MARK: - ClientProtocol

public protocol ClientProtocol: Actor {
    func submitEvent(_ event: SDKEvent) async
    func submitSpan(_ span: Span) async
    func submitReplayChunk(_ chunk: ReplayChunk) async
    func currentTracingContext() async -> TracingContext?
}
```

---

## 4. Module Dependencies

| Dependency | Interface | Direction | Purpose |
|---|---|---|---|
| `SessionHub` | `SessionHubProtocol` | Client → SessionHub | Resolve active session traceID, sessionSpanID, and session directory path per submission |
| `ContextsHub` | `ContextsHubProtocol` | Client → ContextsHub | Capture a point-in-time context snapshot to attach to event payloads |
| `Datahub` | `DatahubProtocol` | Client → Datahub | Fetch recent log entries to attach as a log tail to event payloads |
| `Transport` | `TransportProtocol` | Client → Transport | Enqueue enriched, serialized payloads for queuing and network transmission |
| `FileSystem` (abstracted) | `SessionFileWriter` | Client → FileSystem | Persist events, spans, and replay chunks to the session directory |
| Reporter plugins (APM, Crash, BugReport, ANR, SessionReplay) | `ClientProtocol` | Plugins → Client | Submit data to the gateway; plugins hold a protocol reference, not the concrete actor |

---

## 5. Key Data Flows

### Event submission

1. Reporter plugin calls `submitEvent(_:)` (fire-and-forget).
2. Client resolves the active session from `SessionHub` — drops the event if no session is active.
3. Client fetches a `ContextSnapshot` from `ContextsHub` and recent `LogEntry` records from `Datahub`.
4. Client enriches the payload with `traceID`, `sessionSpanID`, snapshot, and log tail; serializes to NDJSON.
5. Client appends the NDJSON bytes to `{sessionDir}/events.json` via `SessionFileWriter`.
6. Client calls `Transport.enqueue()` with the serialized payload at `.high` priority.

### Span submission

1. APM plugin calls `submitSpan(_:)` with a fully closed span.
2. Client validates the span belongs to the active trace (traceID must match); drops on mismatch or open span.
3. Client appends the span to `{sessionDir}/spans.json` via `SessionFileWriter`.
4. Client calls `Transport.enqueue()` at `.normal` priority.

### Crash marker recovery (SDK init, before plugins start)

1. SDK initializer calls `recoverPendingCrashMarkers(from:)` before any plugin is started.
2. Client enumerates `{sessionsRootURL}/*/.crash_marker` files left by signal handlers in a prior process.
3. For each marker: reads signal data, loads session `metadata.json`, builds a `CrashEvent`, enriches with a current context snapshot, serializes, appends to `events.json`, enqueues with Transport at `.high` priority, then deletes the marker file.
4. SDK init proceeds to start plugins only after recovery completes.

### Replay chunk submission

1. Session Replay plugin calls `submitReplayChunk(_:)`.
2. Client resolves the session directory from `SessionHub`.
3. Client writes raw chunk bytes (binary, not NDJSON) to `{sessionDir}/replay/{sequenceNumber}.chunk`.
4. Client calls `Transport.enqueue()` at `.normal` priority.

---

## 6. Design Decisions

- **Actor isolation over manual locking.** `Client` is a Swift `actor`, serializing access to shared mutable state (active session reference, context snapshot cache) without explicit locks. All `submit*` methods are fire-and-forget from the caller's perspective and execute on the actor's serial executor.

- **Client is the enrichment hub, not product modules.** Reporter plugins submit raw, unenriched data. The Client is the single place where tracing context, device/user context, and log tails are attached — keeping product modules free of enrichment concern.

- **Protocol-based dependency inversion for testability.** Plugins depend on `ClientProtocol`, not the concrete `Client` actor. This allows plugins to be tested independently with a mock gateway.

- **Signal handlers are out-of-bounds.** Signal handlers must write crash markers using only async-signal-safe POSIX calls and must never interact with the `Client` actor. The actor picks up those markers at the next launch via `recoverPendingCrashMarkers`.

- **Disk persistence and transmission are decoupled.** A `SessionFileWriter` failure does not suppress a `Transport.enqueue()` call — the in-memory payload is still valid for transmission. Persistence and delivery are independent best-effort operations.

---

## 7. Open Questions

- [ ] **Replay wire format (10.1):** The MIME type and binary encoding of `ReplayChunk.data` are unspecified. Does the Backend expect a container format (FlatBuffers, protobuf, custom binary)? If the Backend requires a wrapper envelope, the Client module boundary changes.

- [ ] **Backend wire format for events and spans (10.2):** Exact NDJSON field names, schema version header, and envelope structure are not yet defined. A Backend API contract is required before serialization code begins in T22.

- [ ] **Attachment handling for BugReportEvent (10.3):** `BugReportEvent` contains `[AttachmentRef]` (file URLs for screenshots and binary blobs). Are attachments enqueued as separate `TransmittablePayload` entries or multipart-encoded into the event payload? This affects the module's interface with Transport.

- [ ] **Multi-process session directory access (10.4):** If the SDK runs in both the main app and an app extension sharing an App Group, two processes may write to the same session directory simultaneously. Does the architecture require file-level locking or separate per-process directories?

- [ ] **Crash recovery context accuracy (10.6):** `recoverPendingCrashMarkers` enriches crash events with a snapshot from the new launch, not from the crashed session. Should crash events instead use the snapshot from the crashed session's `contexts.json` to reflect state at crash time?

- [ ] **Ghost session behavior (10.7):** `SessionMetadata.isGhost` is defined in shared types but the Client module does not differentiate ghost sessions. Should events submitted during a ghost session be held, discarded, or forwarded as normal?

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial module spec |
| 2026-03-01 | Claude (draft) | Trimmed to module-level overview; implementation detail moved to SDK-005.1 |
