# Module Spec: Session Tracer

> **Spec ID:** SDK-008
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** T18 (Session Tracing), depends on T3 (Tracing Infrastructure)

---

## 1. Responsibility

**Does:** Owns the full session lifecycle — creates, materializes, transitions, and ends sessions — and is the single source of truth for the active `TracingContext` (traceID + sessionSpanID) that the rest of the SDK reads. Manages the on-disk session directory structure for each session.

**Does not:** Submit telemetry, events, or spans to any backend; make networking calls; own the `Client` actor or know anything about upload scheduling. The dependency arrow is strictly one-way: the Client reads from the SessionTracer, not the reverse.

---

## 2. Public Interface

```swift
import Foundation

// MARK: - SessionDirectory

/// Handles the filesystem layout for a single session under
/// {libraryDir}/luciq/sessions/{sessionID}/
public struct SessionDirectory: Sendable {

    public let sessionID: SpanID
    public let root: URL

    // Well-known child paths — callers write/read through these URLs directly.
    public var metadataURL: URL    { root.appendingPathComponent("metadata.json") }
    public var contextsURL: URL    { root.appendingPathComponent("contexts.json") }
    public var spansURL: URL       { root.appendingPathComponent("spans.json") }
    public var eventsURL: URL      { root.appendingPathComponent("events.json") }
    public var replayDirectory: URL { root.appendingPathComponent("replay", isDirectory: true) }

    /// Initialises the directory object. Does NOT create files on disk.
    public init(sessionID: SpanID, libraryDirectory: URL) {
        self.sessionID = sessionID
        self.root = libraryDirectory
            .appendingPathComponent("luciq", isDirectory: true)
            .appendingPathComponent("sessions", isDirectory: true)
            .appendingPathComponent(sessionID.rawValue, isDirectory: true)
    }

    /// Creates the directory tree on disk (root + replay/).
    /// Idempotent — safe to call more than once.
    public func createOnDisk() throws {
        let fm = FileManager.default
        try fm.createDirectory(at: root, withIntermediateDirectories: true)
        try fm.createDirectory(at: replayDirectory, withIntermediateDirectories: true)
    }

    /// Removes the entire session directory from disk.
    public func deleteFromDisk() throws {
        try FileManager.default.removeItem(at: root)
    }
}

// MARK: - SessionTracerDelegate

/// Interested parties implement this to react to session lifecycle events.
/// All callbacks are delivered synchronously on the SessionTracer's actor executor.
public protocol SessionTracerDelegate: AnyObject, Sendable {

    /// Called immediately after a ghost session is materialized (isGhost cleared, directory written to disk).
    /// The delegate should write `contexts.json` inside `directory` at this point.
    func sessionTracer(
        _ tracer: any SessionTracerProtocol,
        didMaterializeSession metadata: SessionMetadata,
        directory: SessionDirectory
    )

    /// Called immediately after a new live session starts.
    /// The delegate should write `contexts.json` inside `directory` at this point.
    func sessionTracer(
        _ tracer: any SessionTracerProtocol,
        didBeginSession metadata: SessionMetadata,
        directory: SessionDirectory
    )

    /// Called immediately before the current session's end is written to disk.
    func sessionTracer(
        _ tracer: any SessionTracerProtocol,
        didEndSession metadata: SessionMetadata,
        directory: SessionDirectory,
        reason: SessionEndReason
    )
}

// MARK: - SessionTracerProtocol

/// The primary interface for the Client and SDK lifecycle to interact with session state.
public protocol SessionTracerProtocol: Actor {

    // MARK: Lifecycle

    /// Creates the initial ghost session. Must be called once at SDK init, before build().
    /// Calling start() a second time is a no-op.
    func start()

    /// Tears down the active session (ghost or live) and releases resources.
    func stop()

    // MARK: Session Transitions

    /// Clears the ghost flag on the active ghost session, persists metadata.json and
    /// the session directory to disk. No-op if the active session is already materialized.
    func materializeGhostSession()

    /// Ends the current session (any reason) and immediately starts a new live (non-ghost) session.
    /// The new session's `previousSessionID` is set to the ID of the session that just ended.
    func beginNewSession()

    /// Marks the current session as ended with the given reason and flushes metadata to disk.
    /// Does not start a new session.
    func endCurrentSession(reason: SessionEndReason)

    // MARK: Tracing Context

    /// Returns the TracingContext for the currently active session.
    /// Always succeeds — the ghost session satisfies all reads before materialization.
    func currentTracingContext() -> TracingContext

    // MARK: Delegate

    /// Register a delegate. Stored as a weak reference.
    /// Safe to call at any time including before start().
    func addDelegate(_ delegate: any SessionTracerDelegate)
    func removeDelegate(_ delegate: any SessionTracerDelegate)
}

// MARK: - SessionTracer (Concrete Actor)

/// Concrete implementation. Conforms to SDKLifecycleAware so the SDK container
/// can start/stop it uniformly alongside other lifecycle-aware components.
public actor SessionTracer: SessionTracerProtocol, SDKLifecycleAware {

    // MARK: Configuration

    public struct Configuration: Sendable {
        /// Base Library directory. Defaults to FileManager's .libraryDirectory.
        public let libraryDirectory: URL
        /// If true, session directories are written to disk. Set false in unit tests.
        public let persistToDisk: Bool

        public init(
            libraryDirectory: URL = FileManager.default
                .urls(for: .libraryDirectory, in: .userDomainMask)[0],
            persistToDisk: Bool = true
        ) {
            self.libraryDirectory = libraryDirectory
            self.persistToDisk = persistToDisk
        }
    }

    // MARK: Stored State

    private let configuration: Configuration
    private var activeSession: ActiveSession?
    private var lifecycleObservations: [Any] = []
    private var delegates: [WeakDelegate] = []
    private var started = false

    // MARK: Init

    public init(configuration: Configuration = Configuration()) {
        self.configuration = configuration
    }

    // MARK: SDKLifecycleAware

    public func start() {
        guard !started else { return }
        started = true
        createGhostSession()
        subscribeToAppLifecycle()
    }

    public func stop() {
        guard started else { return }
        started = false
        unsubscribeFromAppLifecycle()
        if let session = activeSession {
            endSessionInternal(session: session, reason: .sdkTeardown)
        }
        activeSession = nil
    }

    // MARK: Session Transitions (public — protocol conformance)

    public func materializeGhostSession() {
        guard var session = activeSession, session.metadata.isGhost else { return }
        session.metadata = SessionMetadata(
            sessionID:         session.metadata.sessionID,
            traceID:           session.metadata.traceID,
            startTimeNanos:    session.metadata.startTimeNanos,
            endTimeNanos:      nil,
            previousSessionID: session.metadata.previousSessionID,
            isGhost:           false,          // ← key: ghost flag cleared
            endReason:         nil
        )
        activeSession = session
        persistMetadata(session: session)
        notifyDidMaterialize(metadata: session.metadata, directory: session.directory)
    }

    public func beginNewSession() {
        let previousID = activeSession.map { $0.metadata.sessionID }
        if let session = activeSession {
            endSessionInternal(session: session, reason: .foreground)
        }
        let newSession = makeSession(isGhost: false, previousSessionID: previousID)
        activeSession = newSession
        persistMetadata(session: newSession)
        notifyDidBegin(metadata: newSession.metadata, directory: newSession.directory)
    }

    public func endCurrentSession(reason: SessionEndReason) {
        guard let session = activeSession else { return }
        endSessionInternal(session: session, reason: reason)
        activeSession = nil
    }

    public func currentTracingContext() -> TracingContext {
        guard let session = activeSession else {
            // Should not happen in normal operation — start() guarantees a ghost session.
            // Return a synthetic throwaway context so callers never receive nil.
            return TracingContext(
                traceID:       TraceID.generate(),
                sessionSpanID: SpanID.generate(),
                activeSpanID:  nil
            )
        }
        return TracingContext(
            traceID:       session.metadata.traceID,
            sessionSpanID: session.metadata.sessionID,
            activeSpanID:  nil
        )
    }

    public func addDelegate(_ delegate: any SessionTracerDelegate) {
        delegates.removeAll { $0.value == nil }
        delegates.append(WeakDelegate(delegate))
    }

    public func removeDelegate(_ delegate: any SessionTracerDelegate) {
        delegates.removeAll { $0.value == nil || $0.value === (delegate as AnyObject) }
    }

    // MARK: Private — Session Helpers

    private func createGhostSession() {
        let session = makeSession(isGhost: true, previousSessionID: nil)
        activeSession = session
        // Ghost sessions are NOT persisted to disk until materialization.
    }

    private func makeSession(isGhost: Bool, previousSessionID: SpanID?) -> ActiveSession {
        let sessionID = SpanID.generate()
        let metadata = SessionMetadata(
            sessionID:         sessionID,
            traceID:           TraceID.generate(),
            startTimeNanos:    currentNanos(),
            endTimeNanos:      nil,
            previousSessionID: previousSessionID,
            isGhost:           isGhost,
            endReason:         nil
        )
        let directory = SessionDirectory(
            sessionID:        sessionID,
            libraryDirectory: configuration.libraryDirectory
        )
        return ActiveSession(metadata: metadata, directory: directory)
    }

    private func endSessionInternal(session: ActiveSession, reason: SessionEndReason) {
        notifyWillEnd(metadata: session.metadata, directory: session.directory, reason: reason)
        var ended = session
        ended.metadata = SessionMetadata(
            sessionID:         session.metadata.sessionID,
            traceID:           session.metadata.traceID,
            startTimeNanos:    session.metadata.startTimeNanos,
            endTimeNanos:      currentNanos(),
            previousSessionID: session.metadata.previousSessionID,
            isGhost:           session.metadata.isGhost,
            endReason:         reason
        )
        persistMetadata(session: ended)
    }

    private func persistMetadata(session: ActiveSession) {
        guard configuration.persistToDisk, !session.metadata.isGhost else { return }
        do {
            try session.directory.createOnDisk()
            let data = try JSONEncoder().encode(session.metadata)
            try data.write(to: session.directory.metadataURL, options: .atomic)
        } catch {
            // Non-fatal: log internally, do not propagate to callers.
            // The in-memory state remains authoritative.
        }
    }

    private func currentNanos() -> UInt64 {
        UInt64(Date().timeIntervalSince1970 * 1_000_000_000)
    }

    // MARK: Private — App Lifecycle Subscription

    private func subscribeToAppLifecycle() {
        // Subscribe on the main thread (NotificationCenter requires it for UIApplication notifications).
        // The handler dispatches back to the actor to perform synchronous state mutation.
        let center = NotificationCenter.default

        // UIApplication-based lifecycle (works for all iOS apps, including scene-based).
        // We observe willEnterForeground instead of didBecomeActive to start the new session
        // as early as possible, before the app has painted.
        let obs = center.addObserver(
            forName: UIApplication.willEnterForegroundNotification,
            object: nil,
            queue: .main
        ) { [weak self] _ in
            guard let self else { return }
            Task { await self.handleForegroundTransition() }
        }
        lifecycleObservations.append(obs)

        // NOTE: Scene-based lifecycle — see Platform-Specific Notes (Section 8).
    }

    private func unsubscribeFromAppLifecycle() {
        for obs in lifecycleObservations {
            NotificationCenter.default.removeObserver(obs)
        }
        lifecycleObservations.removeAll()
    }

    private func handleForegroundTransition() {
        // Called on actor executor (via Task). Safe to mutate state.
        beginNewSession()
    }

    // MARK: Private — Delegate Notification

    private func notifyDidMaterialize(metadata: SessionMetadata, directory: SessionDirectory) {
        forEachDelegate { $0.sessionTracer(self, didMaterializeSession: metadata, directory: directory) }
    }

    private func notifyDidBegin(metadata: SessionMetadata, directory: SessionDirectory) {
        forEachDelegate { $0.sessionTracer(self, didBeginSession: metadata, directory: directory) }
    }

    private func notifyWillEnd(metadata: SessionMetadata, directory: SessionDirectory, reason: SessionEndReason) {
        forEachDelegate { $0.sessionTracer(self, didEndSession: metadata, directory: directory, reason: reason) }
    }

    private func forEachDelegate(_ body: (any SessionTracerDelegate) -> Void) {
        delegates.removeAll { $0.value == nil }
        for wrapper in delegates {
            if let d = wrapper.value { body(d) }
        }
    }
}

// MARK: - Internal Supporting Types

private struct ActiveSession {
    var metadata: SessionMetadata
    let directory: SessionDirectory
}

/// Type-erased weak box for delegates.
private struct WeakDelegate {
    weak var value: AnyObject?
    init(_ delegate: any SessionTracerDelegate) { self.value = delegate as AnyObject }
}
```

---

## 3. Dependencies

| Dependency | Interface | Direction | Purpose |
|---|---|---|---|
| T3 Tracing Infrastructure | `TraceID`, `SpanID`, `Span`, `TracingContext` | SessionTracer → T3 | Generates IDs; constructs TracingContext values |
| `SessionMetadata` | Shared struct (Codable) | SessionTracer → shared types | Persisted to `metadata.json`; carries all session identity fields |
| `SDKLifecycleAware` | Protocol | SessionTracer conforms | Allows the SDK container to start/stop the tracer uniformly |
| `FileManager` | System | SessionTracer → OS | Creates and writes the session directory tree in Library |
| `NotificationCenter` / `UIApplication` | System | SessionTracer → OS | Observes `willEnterForegroundNotification` for session transitions |
| `Client` (gateway.md) | Reads `currentTracingContext()` | Client → SessionTracer | **One-way only.** The Client calls into SessionTracer; SessionTracer never imports or references the Client. |
| `SessionTracerDelegate` implementors | `SessionTracerDelegate` | Delegate → SessionTracer (register) | e.g. the Client registers to write `contexts.json` on session start |

---

## 4. Data Flow

### 4.1 Normal path — from SDK init to first user action

```
1. SDK.init()
   └─ SessionTracer.start()
       ├─ createGhostSession()
       │   ├─ SpanID.generate()     → sessionID
       │   ├─ TraceID.generate()    → traceID
       │   └─ SessionMetadata(isGhost: true) stored in memory only
       └─ subscribeToAppLifecycle()

2. [Pre-build telemetry (crashes, logs, etc.)]
   └─ any SDK component calls currentTracingContext()
       └─ returns ghost session's traceID + sessionSpanID  ← fully attributed

3. SDK.build(enabled: true)
   └─ SessionTracer.materializeGhostSession()
       ├─ clears isGhost flag in memory
       ├─ SessionDirectory.createOnDisk()     → Library/luciq/sessions/{id}/
       ├─ writes metadata.json                → isGhost: false, no endTime
       └─ notifies delegates
           └─ Client (delegate) writes contexts.json into the session directory

4. SDK.build(enabled: false)
   └─ SessionTracer.endCurrentSession(reason: .userDisabled)
       ├─ purges ghost session (no disk write, since it was never materialized)
       └─ activeSession = nil
```

### 4.2 Background / foreground cycle

```
5. User presses Home button
   └─ UIApplication posts didEnterBackground
       └─ (SessionTracer does nothing — session CONTINUES)

6. User returns to app
   └─ UIApplication posts willEnterForeground
       └─ SessionTracer.handleForegroundTransition()       [actor-isolated Task]
           └─ beginNewSession()
               ├─ endSessionInternal(reason: .foreground)
               │   ├─ notifyWillEnd(...)                   [delegates react]
               │   └─ writes metadata.json with endTimeNanos + endReason
               ├─ makeSession(isGhost: false, previousSessionID: <ended id>)
               ├─ SessionDirectory.createOnDisk()
               ├─ writes metadata.json for new session
               └─ notifyDidBegin(...)                      [delegates write contexts.json]
```

### 4.3 Crash recovery (next launch)

```
7. App re-launches after crash
   └─ SDK.init() → createGhostSession()      [new ghost, unrelated to crashed session]

   [Crash reporter reads orphaned session directory from disk — no endTimeNanos —
    and synthesizes a processKilled end event. This is out of scope for SessionTracer itself.]
```

---

## 5. Error Handling

| Failure | Behavior | Recoverable? |
|---|---|---|
| `FileManager.createDirectory` fails (disk full, permissions) | Error is caught silently inside `persistMetadata`. In-memory state remains authoritative. SDK continues operating without disk persistence for this session. | Yes — memory-only session still provides valid TracingContext |
| `JSONEncoder.encode` fails on `SessionMetadata` | Same as above — caught silently, no crash. | Yes |
| `data.write(to:)` fails (disk full mid-write) | Caught silently. Partial writes are avoided via `.atomic` write option. | Yes |
| `materializeGhostSession()` called when no ghost is active | No-op guard at top of method. | N/A |
| `beginNewSession()` called with no active session | Creates a new session with `previousSessionID: nil`. | Yes |
| `currentTracingContext()` called before `start()` | Returns a synthetic one-shot `TracingContext`. Logged as a programming error. | Yes — callers never receive nil |
| Delegate throws (if delegate impls were throwing) | Delegates are non-throwing by design; any error handling is the delegate's responsibility. | Yes |
| Notification observer block fires after `stop()` | `[weak self]` guard in closure prevents any state mutation after teardown. | Yes |

---

## 6. Threading & Concurrency

**Actor isolation:** `SessionTracer` is declared `public actor`. All state mutations (`activeSession`, `delegates`, `lifecycleObservations`, `started`) are confined to the actor's executor. Callers from other actors use `await`.

**Synchronous transitions:** Within the actor, all session state transitions are synchronous (no `await` inside `materializeGhostSession`, `beginNewSession`, `endCurrentSession`). This guarantees that a call to `currentTracingContext()` immediately after a transition sees the new session, with no interleaving.

**Lifecycle notification dispatch:** `NotificationCenter` observers for UIKit notifications must be registered on the main thread. The `subscribeToAppLifecycle()` method is called from within the actor, but the observer block is dispatched to `OperationQueue.main`. The block captures `self` weakly and wraps the actor call in an unstructured `Task { await self.handleForegroundTransition() }`, which re-enters the actor executor.

**Delegate callbacks:** All delegate notifications are delivered synchronously on the actor's executor. Delegates must not perform blocking work or re-enter `SessionTracer` methods from within a callback (would deadlock on the actor).

**`currentTracingContext()` is not `async`:** This is intentional. Callers on any actor can call this with `await tracer.currentTracingContext()` (standard actor hop), and the method body is synchronous so there is no suspension point inside it. This keeps tracing-context reads cheap.

**No background queues owned by this module:** `SessionTracer` does not create any dispatch queues or threads. Disk I/O (`persistMetadata`) is performed synchronously on the actor's executor. If disk I/O latency becomes a concern, a future revision may offload writes to a detached `Task`; this is flagged as an open question.

---

## 7. Performance Constraints

| Metric | Budget |
|---|---|
| `currentTracingContext()` wall time (actor hop + return) | < 0.1 ms p99 |
| `materializeGhostSession()` wall time (including disk write) | < 5 ms p99 on modern device |
| `beginNewSession()` wall time (end + create + disk write) | < 10 ms p99; must not block the foreground animation frame |
| `endCurrentSession()` wall time | < 5 ms p99 |
| Session directory size at session end (metadata.json only) | < 2 KB |
| Max concurrent sessions in memory | 1 (the active session) |
| Delegate notification overhead per callback | Negligible — no async dispatch, no locks |

---

## 8. Platform-Specific Notes

### UIApplication vs. UIScene lifecycle

iOS 13+ scene-based apps receive `UIScene.willEnterForegroundNotification` per scene, not per application. `UIApplication.willEnterForegroundNotification` is still posted in scene-based apps, but is posted once per application lifecycle event, not per scene. For most cases — a single-scene iPhone app — observing `UIApplication.willEnterForegroundNotification` is correct and sufficient.

The current implementation observes `UIApplication.willEnterForegroundNotification` only. This is intentional: it provides correct behavior for single-scene apps and avoids the multi-scene ambiguity problem (see Open Questions).

### Multi-window iPad (UIWindowScene)

An iPad app may have multiple `UIWindowScene` instances simultaneously in the foreground (Slide Over, Split View, Stage Manager). In this case, each scene posts its own `UIScene.willEnterForegroundNotification` on activation. With the current UIApplication-level observer, a scene coming to front when another scene is already foreground does NOT trigger a new session. This is conservative and correct — it avoids session thrashing. Whether individual scene activations should create sessions is an open question.

### Background execution limits

iOS aggressively suspends apps shortly after `didEnterBackground`. `SessionTracer` does not perform any work in the background (no background tasks are registered). If an upload scheduler wants to upload session data during a background execution window, it reads the session directory independently — the SessionTracer does not participate.

### ProcessInfo.processIdentifier and crash detection

`metadata.json` written without `endTimeNanos` on next launch indicates a crash or process kill. The crash reporter (a separate module) is responsible for reading orphaned session directories; `SessionTracer` only writes them.

### App Extensions

App extensions (widgets, share extensions) have separate processes and do not share the SessionTracer instance with the host app. If SDK is used inside an extension, a separate `SessionTracer` instance runs in that process. The session directory path (`Library/luciq/sessions/`) must be inside an App Group container if sessions from extensions and the host app need to be co-located. This is out of scope for the initial implementation.

---

## 9. Testing Contract

**Mockable boundaries:**
- `SessionTracerProtocol` — the full actor protocol. Tests inject a `MockSessionTracer: SessionTracerProtocol` into components that depend on session tracing.
- `SessionDirectory` — initialised with a temp directory URL in tests; `persistToDisk: false` in `Configuration` avoids real disk I/O.
- `SessionTracerDelegate` — use a `SpyDelegate` conformer to assert callbacks are delivered in order with correct arguments.
- `NotificationCenter` — post lifecycle notifications from test code to drive foreground/background transitions without needing a running UIApplication.

**Key test scenarios:**

| # | Scenario | Expected |
|---|---|---|
| 1 | `start()` called | Active session exists, `isGhost = true`, no files on disk |
| 2 | `currentTracingContext()` before `start()` | Returns synthetic non-nil context; does not crash |
| 3 | `materializeGhostSession()` on ghost session | `isGhost` becomes false; `metadata.json` written to disk; `didMaterializeSession` delegate called once |
| 4 | `materializeGhostSession()` on already-materialized session | No-op; no delegate callback; metadata.json not rewritten |
| 5 | `build(enabled: false)` path — `endCurrentSession(reason: .userDisabled)` on ghost | No disk write (ghost never persisted); `activeSession` is nil after call |
| 6 | `willEnterForegroundNotification` posted | `beginNewSession()` fires: old session ends with `reason: .foreground`, new session starts; new session's `previousSessionID` equals old session's ID |
| 7 | Multiple foreground notifications posted rapidly | Each triggers exactly one `beginNewSession()`; sessions are chained via `previousSessionID` |
| 8 | `stop()` called on live session | `didEndSession` delegate called with `.sdkTeardown`; `activeSession` is nil; metadata.json has `endTimeNanos` |
| 9 | Delegate added after `start()` | Delegate receives subsequent session events; does not receive past events |
| 10 | Delegate deallocated | Weak reference purged on next delegate iteration; no crash |
| 11 | Disk write fails (`persistToDisk: false` or injected failing FileManager) | No crash; in-memory state correct; `currentTracingContext()` still returns valid context |
| 12 | `currentTracingContext()` returns same traceID/sessionSpanID within one session | TracingContext values are stable between foreground events |
| 13 | `currentTracingContext()` returns NEW traceID after `beginNewSession()` | New session generates fresh `TraceID` and `SpanID` |
| 14 | Session directory path | Resolves to `{libraryDir}/luciq/sessions/{sessionID}/` |
| 15 | `SessionDirectory.createOnDisk()` idempotent | Calling twice does not throw; directory and replay/ subdirectory exist |

---

## 10. Open Questions

- [ ] **Multi-scene session strategy:** Should each `UIWindowScene` activation create a new session, or should all scenes share the same session? The current implementation uses UIApplication-level lifecycle and treats all scenes as one. This is conservative but loses per-scene attribution. Decision needed before Stage Manager / iPad multi-window is officially supported.

- [ ] **Session TTL:** Should sessions have a maximum wall-clock duration (e.g. 4 hours) after which they are ended and a new one started, even if the app stays in the foreground? Long-lived sessions (kiosk apps, etc.) could produce very large `spans.json` and `events.json` files.

- [ ] **Maximum stored sessions:** How many session directories should the SDK retain on disk before pruning old ones? What eviction policy — oldest first, smallest first? Who is responsible for pruning (SessionTracer or a separate StorageManager)?

- [ ] **Background session budget:** Should a background execution window (BGTask, VoIP push) extend the current session or start a new one? Currently, the session continues through background without change, and a new session starts on foreground return. Is this the desired attribution semantics?

- [ ] **Session upload timing:** Should the session's spans.json and events.json be uploaded during a background execution window, or only when the app is foreground? This affects whether the upload scheduler needs to interact with SessionTracer at all.

- [ ] **Disk I/O on the actor executor:** `persistMetadata` currently performs synchronous file I/O on the actor's executor. On a cold disk or slow device this could introduce latency on the foreground thread path (`beginNewSession` is called from `willEnterForeground`). Consider offloading writes to a detached `Task` with a `nonisolated` helper.

- [ ] **Scene-based lifecycle observation:** Should the implementation also (or instead) observe `UIScene.willEnterForegroundNotification` for correctness in scene-based apps, and if so, how should it deduplicate when both the scene and application notifications fire?

- [ ] **Session metadata schema versioning:** `metadata.json` is Codable-derived. If `SessionMetadata` fields change across SDK versions, old session directories on disk may fail to decode. Should the JSON include a schema version field?

- [ ] **Ghost session traceID stability:** The ghost session's `traceID` becomes the session's permanent `traceID` after materialization. Pre-build telemetry is attributed to this traceID. If the ghost session is purged (disabled SDK), is there any need to retain the ghost's traceID for diagnostic purposes, or is silent discard acceptable?

- [ ] **Thread safety of `SessionDirectory`:** `SessionDirectory` is a plain `struct` (value type, `Sendable`). File operations are called from the actor executor but `FileManager` itself is thread-safe. Confirm there are no coordination issues if multiple actors ever call `createOnDisk()` concurrently on the same path (e.g. during crash recovery).

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial draft from architecture docs |
