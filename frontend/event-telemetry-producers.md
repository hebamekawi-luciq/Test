# Module Spec: Event & Telemetry Producers

> **Spec ID:** SDK-007
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** CrashReportingPlugin (T25), BugReportingPlugin (T24), APMPlugin (T14), NetworkInterceptor (T9)

---

## 1. Responsibility

**Does:** Provides the three event and telemetry producer plugins — `CrashReportingPlugin`, `BugReportingPlugin`, and `APMPlugin` — each of which detects or receives incident signals, packages raw data into typed events or spans, and submits them to the `Client` in fire-and-forget style.

**Does not:** Enrich submitted events (enrichment is the Client's responsibility), own a network stack, manage per-event storage silos, or implement any cross-plugin coordination beyond shared `ReporterPlugin` base protocol conformance.

---

## 2. Public Interface

### 2.1 Base Protocol: `ReporterPlugin`

```swift
/// Base protocol for all event-reporting plugins.
/// Extends SDKPlugin (which extends SDKLifecycleAware) and captures a
/// reference to the Client so each reporter can submit events.
public protocol ReporterPlugin: SDKPlugin {
    /// Weak reference to the owning Client, injected at plugin registration time.
    /// Must be set before `start()` is called. Unowned or weak depends on
    /// ownership model decided in T22/Client integration — marked as var so
    /// the Client can inject itself.
    var client: Client? { get set }
}
```

---

### 2.2 `CrashReportingPlugin`

```swift
// MARK: - Public API

/// Plugin responsible for detecting and reporting crash-class events:
///   - Non-fatal exceptions (user-reported via public API)
///   - Fatal hangs (run loop observer + watchdog thread)
///   - Non-terminal ANRs (watchdog thread)
///   - Terminal ObjC/C signal crashes (PLCrashReporter + signal handler)
///   - Pending crash markers written on previous launch (recovered at init)
public final class CrashReportingPlugin: ReporterPlugin {

    public static let pluginID = "com.sdk.crash-reporting"

    public weak var client: Client?

    // MARK: Lifecycle

    public func start() {
        recoverPendingMarkersIfNeeded()
        installObjCExceptionHandler()
        installSignalHandlers()
        startRunLoopObserver()
        startWatchdogThread()
    }

    public func stop() {
        stopWatchdogThread()
        stopRunLoopObserver()
        // Signal and exception handlers are intentionally left installed;
        // removing them after stop() could mask crashes during teardown.
    }

    // MARK: Non-Fatal Public API

    /// Reports a non-fatal error captured in user code.
    /// Safe to call from any thread. Bridges into async context internally.
    public func reportError(_ error: Error) {
        reportError(error, groupingString: nil)
    }

    /// Reports a non-fatal error with an explicit grouping key.
    /// `groupingString` overrides the SDK's default grouping heuristic for
    /// this event, allowing callers to bucket related errors together.
    public func reportError(_ error: Error, groupingString: String?) {
        let codableError = CodableError(from: error)
        let sessionID = currentSessionID()
        let event = NonFatalEvent(
            id: UUID(),
            timestamp: currentTimestampNanos(),
            error: codableError,
            groupingString: groupingString,
            userAttributes: [:],
            attributes: [:],
            sessionID: sessionID
        )
        submitNonFatal(event)
    }

    // MARK: Internal Detection API (not public; used by watchdog / signal handler)

    /// Called by the watchdog thread when the main run loop has exceeded the
    /// hang threshold. Captures the main thread's stack trace synchronously.
    internal func reportFatalHang(duration: TimeInterval, stackTrace: [StackFrame]) {
        let sessionID = currentSessionID()
        let event = FatalHangEvent(
            id: UUID(),
            timestamp: currentTimestampNanos(),
            duration: duration,
            stackTrace: stackTrace,
            attributes: [:],
            sessionID: sessionID
        )
        submitFatalHang(event)
    }

    /// Called by the watchdog thread for non-terminal ANRs (process survives).
    internal func reportANR(duration: TimeInterval, stackTrace: [StackFrame]) {
        let sessionID = currentSessionID()
        let event = ANREvent(
            id: UUID(),
            timestamp: currentTimestampNanos(),
            duration: duration,
            stackTrace: stackTrace,
            attributes: [:],
            sessionID: sessionID
        )
        submitANR(event)
    }

    // MARK: Configuration

    public struct Configuration {
        /// Duration (seconds) the main run loop must be unresponsive before
        /// the watchdog thread classifies the event as a hang. Default: 5.0s.
        public var hangThreshold: TimeInterval = 5.0

        /// Duration after which an unresponsive main thread is promoted from
        /// ANR to fatal hang classification. Default: 45.0s (app kill threshold).
        public var fatalHangThreshold: TimeInterval = 45.0

        /// Path where signal handlers write raw crash markers.
        /// Must be set before `start()`. Defaults to a path inside the app's
        /// Caches directory so it survives normal termination but not reinstall.
        public var crashMarkerDirectory: URL = defaultCrashMarkerDirectory()
    }

    public var configuration: Configuration

    public init(configuration: Configuration = Configuration()) {
        self.configuration = configuration
    }
}

// MARK: - Signal-Handler-Safe Crash Marker Writer (internal)

/// Writes a minimal crash marker to disk from within a POSIX signal handler.
/// ALL functions called from this context MUST be async-signal-safe.
/// See Section 6 (Threading & Concurrency) for the complete constraint list.
internal enum CrashMarkerWriter {
    /// Writes a fixed-size binary crash marker using only write(2) and open(2).
    /// No Swift runtime, no malloc, no Objective-C messaging.
    static func writeMarker(
        signal: Int32,
        markerDirectoryFD: Int32  // pre-opened file descriptor; no open(2) at signal time
    ) {
        // Implementation uses only async-signal-safe syscalls.
        // The marker format is a fixed 64-byte struct written atomically.
        // Full detail in the signal handler implementation file.
    }
}
```

---

### 2.3 `BugReportingPlugin`

```swift
// MARK: - Public API

/// Plugin responsible for user-initiated bug reports.
/// Triggered either by a shake gesture (default) or programmatic call.
/// Captures a screenshot of the current UI and optionally prompts the user
/// for a comment before submitting a BugReportEvent to the Client.
public final class BugReportingPlugin: ReporterPlugin {

    public static let pluginID = "com.sdk.bug-reporting"

    public weak var client: Client?

    // MARK: Lifecycle

    public func start() {
        installGestureRecognizer()
    }

    public func stop() {
        removeGestureRecognizer()
    }

    // MARK: Public API

    /// Programmatically triggers the bug report flow, identical to the
    /// shake gesture trigger. Captures a screenshot at call time.
    /// Must be called from the main thread.
    @MainActor
    public func invoke() {
        let screenshot = captureScreenshot()
        presentBugReportUI(screenshot: screenshot)
    }

    // MARK: Configuration

    public struct Configuration {
        /// Whether the default shake-to-report gesture is enabled.
        public var shakeGestureEnabled: Bool = true

        /// Whether the bug report UI prompts for a user comment. Default: true.
        public var promptForComment: Bool = true

        /// Maximum number of file attachments a user may add per report.
        public var maxAttachments: Int = 5

        /// Maximum size (bytes) for any single attachment. Default: 10 MB.
        public var maxAttachmentBytes: Int = 10 * 1024 * 1024
    }

    public var configuration: Configuration

    public init(configuration: Configuration = Configuration()) {
        self.configuration = configuration
    }

    // MARK: Internal Capture

    /// Captures the current key window as a UIImage using UIGraphicsImageRenderer.
    /// Called synchronously on the main thread immediately at trigger time,
    /// before any UI is presented, so the screenshot reflects the state at
    /// the moment the report was initiated.
    @MainActor
    internal func captureScreenshot() -> UIImage? {
        // Implementation uses UIGraphicsImageRenderer on the key window.
        // Full detail in BugReportingPlugin+Screenshot.swift.
        return nil // placeholder
    }

    /// Presents the bug report sheet modally over the current key window.
    @MainActor
    internal func presentBugReportUI(screenshot: UIImage?) {
        // Implementation presents BugReportViewController.
    }

    /// Called by the UI layer when the user confirms submission.
    internal func submitReport(
        userComment: String?,
        screenshot: UIImage?,
        extraAttachments: [AttachmentRef]
    ) {
        Task {
            var attachments: [AttachmentRef] = []
            if let screenshot {
                if let ref = await saveScreenshot(screenshot) {
                    attachments.append(ref)
                }
            }
            attachments.append(contentsOf: extraAttachments)

            let event = BugReportEvent(
                id: UUID(),
                timestamp: currentTimestampNanos(),
                userComment: userComment,
                attachments: attachments,
                attributes: [:],
                sessionID: currentSessionID()
            )
            await client?.submitEvent(.bugReport(event))
        }
    }

    /// Persists a UIImage as a JPEG to the SDK's temporary attachment directory
    /// and returns an AttachmentRef. Called off the main thread.
    internal func saveScreenshot(_ image: UIImage) async -> AttachmentRef? {
        // Implementation writes JPEG to a temp URL and constructs AttachmentRef.
        return nil // placeholder
    }
}
```

---

### 2.4 `APMPlugin`

```swift
// MARK: - SpanHandle

/// A user-held token representing an in-flight span.
/// Thread-safe: all mutations are serialised internally.
/// The handle does NOT retain the APMPlugin; ending a handle after the
/// plugin has stopped is a no-op.
public final class SpanHandle: @unchecked Sendable {

    private let lock = NSLock()
    private var span: Span
    private weak var plugin: APMPlugin?

    internal init(span: Span, plugin: APMPlugin) {
        self.span = span
        self.plugin = plugin
    }

    // MARK: Mutation API

    /// Sets a string, integer, double, or boolean attribute on the span.
    public func setAttribute(_ key: String, value: AttributeValue) {
        lock.withLock { span.attributes[key] = value }
    }

    /// Appends a timestamped event to the span's event list.
    public func addEvent(_ name: String, attributes: [String: AttributeValue] = [:]) {
        let event = SpanEvent(
            name: name,
            timestampNanos: currentTimestampNanos(),
            attributes: attributes
        )
        lock.withLock { span.events.append(event) }
    }

    /// Sets the span's status. Calling after `end()` is a no-op.
    public func setStatus(_ status: SpanStatus) {
        lock.withLock { span.status = status }
    }

    /// Ends the span, recording `endTimeNanos`, and submits it to the Client
    /// via the APMPlugin. Subsequent calls to `end()` are no-ops.
    public func end() {
        let completedSpan: Span? = lock.withLock {
            guard span.endTimeNanos == nil else { return nil }
            span.endTimeNanos = currentTimestampNanos()
            return span
        }
        guard let completedSpan else { return }
        plugin?.completeSpan(completedSpan)
    }
}

// MARK: - APMPlugin

/// Plugin responsible for all APM telemetry: app launch spans, UI screen load
/// spans, network spans (via NetworkInterceptor), and custom user spans.
/// Emits `Span` objects directly to the Client's APM submission API.
public final class APMPlugin: ReporterPlugin {

    public static let pluginID = "com.sdk.apm"

    public weak var client: Client?

    // MARK: Lifecycle

    public func start() {
        startAppLaunchTracking()
        installScreenLoadTracking()
        // Network spans are activated by NetworkInterceptor (T9) which calls
        // into APMPlugin via the internal NetworkSpanDelegate protocol.
    }

    public func stop() {
        finalizeAppLaunchSpanIfNeeded()
        uninstallScreenLoadTracking()
    }

    // MARK: Custom Span Public API

    /// Creates and starts a custom span with the given name.
    /// Returns a `SpanHandle` the caller uses to mutate and end the span.
    /// Safe to call from any thread.
    public func startSpan(name: String) -> SpanHandle {
        return startSpan(name: name, kind: .internal, parentHandle: nil)
    }

    /// Creates a child span whose parent is the provided `SpanHandle`.
    /// If `parentHandle` is nil, the span is a root span linked to the
    /// current session span from `Client.currentTracingContext()`.
    public func startSpan(
        name: String,
        kind: SpanKind = .internal,
        parentHandle: SpanHandle? = nil
    ) -> SpanHandle {
        let context = client?.currentTracingContext() ?? .detached()
        let parentSpanID: SpanID? = parentHandle.map { h in
            h.lock.withLock { h.span.spanID }
        } ?? context.activeSpanID ?? context.sessionSpanID

        let span = Span(
            traceID: context.traceID,
            spanID: SpanID(),
            parentSpanID: parentSpanID,
            name: name,
            kind: kind,
            startTimeNanos: currentTimestampNanos(),
            endTimeNanos: nil,
            attributes: [:],
            events: [],
            status: .unset
        )
        return SpanHandle(span: span, plugin: self)
    }

    // MARK: App Launch Tracking (internal)

    /// Begins recording the app launch span. Called at plugin `start()`, but
    /// the span's start time is back-dated to `ProcessInfo.processInfo.systemUptime`
    /// delta from the process start epoch, so the full cold-launch time is captured
    /// even though the SDK initialises after UIApplicationDidFinishLaunching.
    internal func startAppLaunchTracking() {
        // Implementation creates a SpanHandle with kind = .internal and
        // name = "app.launch". Ends on first UIWindowDidBecomeKeyNotification
        // or a configurable timeout, whichever comes first.
    }

    internal func finalizeAppLaunchSpanIfNeeded() {
        // Ends the launch span if it has not already ended (e.g. on stop()).
    }

    // MARK: Screen Load Tracking (internal)

    /// Installs method swizzling (or UIViewController lifecycle observation)
    /// so that each ViewController transition produces a screen load span.
    /// See Open Questions §10 regarding the swizzling vs. observation trade-off.
    internal func installScreenLoadTracking() { }

    internal func uninstallScreenLoadTracking() { }

    // MARK: Span Completion (internal; called by SpanHandle.end())

    /// Receives a completed Span from a SpanHandle and submits it to the Client.
    internal func completeSpan(_ span: Span) {
        Task { await client?.submitSpan(span) }
    }

    // MARK: Network Span Delegate (internal; called by NetworkInterceptor T9)

    /// Creates a network span for an outbound request. Called by the
    /// NetworkInterceptor at the moment the request is dispatched.
    internal func beginNetworkSpan(
        url: URL,
        method: String,
        traceParent: String
    ) -> SpanHandle {
        let handle = startSpan(name: "\(method) \(url.host ?? url.absoluteString)", kind: .client)
        handle.setAttribute("http.method", value: .string(method))
        handle.setAttribute("http.url", value: .string(url.absoluteString))
        handle.setAttribute("http.traceparent", value: .string(traceParent))
        return handle
    }

    // MARK: Configuration

    public struct Configuration {
        /// Whether app launch tracking is automatically enabled. Default: true.
        public var trackAppLaunch: Bool = true

        /// Whether UIViewController transitions are automatically tracked. Default: true.
        public var trackScreenLoads: Bool = true

        /// Whether outbound network requests are automatically traced. Default: true.
        /// Requires the NetworkInterceptor (T9) to be active.
        public var trackNetworkRequests: Bool = true

        /// Maximum duration (seconds) to wait for the launch span to end
        /// naturally. If exceeded the span is ended with a timeout attribute.
        public var launchSpanTimeout: TimeInterval = 30.0
    }

    public var configuration: Configuration

    public init(configuration: Configuration = Configuration()) {
        self.configuration = configuration
    }
}

// MARK: - TracingContext detached fallback

private extension TracingContext {
    /// Returns a detached context with freshly generated IDs, used when the
    /// Client is unavailable (e.g. span created before SDK start).
    static func detached() -> TracingContext {
        TracingContext(
            traceID: TraceID(),
            sessionSpanID: SpanID(),
            activeSpanID: nil
        )
    }
}
```

---

## 3. Dependencies

| Dependency | Interface | Direction | Purpose |
|---|---|---|---|
| `Client` (T22) | `submitEvent(_:) async`, `submitSpan(_:) async`, `currentTracingContext()`, `recoverPendingCrashMarkers() async` | Outbound | All producers submit events/spans here; crash plugin delegates marker recovery to Client |
| `PLCrashReporter` (third-party) | `PLCrashReporter` ObjC API | Inbound | Installs ObjC exception + signal handlers; provides symbolicated crash reports for terminal crashes |
| `NetworkInterceptor` (T9) | Internal `NetworkSpanDelegate` protocol | Bidirectional | NetworkInterceptor notifies APMPlugin of outbound requests; APMPlugin provides `SpanHandle` and W3C traceparent header value |
| `UIKit` | `UIApplication`, `UIWindow`, `UIViewController`, `UIGraphicsImageRenderer` | Inbound | Screenshot capture (BugReportingPlugin), screen load tracking (APMPlugin), gesture recognition (BugReportingPlugin) |
| `RunLoop` / `CFRunLoop` | `CFRunLoopObserver` | Inbound | Fatal hang detection run loop observation (CrashReportingPlugin) |
| File system (POSIX) | `open(2)`, `write(2)`, `close(2)` | Outbound | Signal-handler-safe crash marker writing (CrashReportingPlugin) |
| `Foundation` | `ProcessInfo`, `NotificationCenter`, `NSLock` | Inbound | Process uptime (APM launch span), lifecycle notifications, SpanHandle thread-safety |

---

## 4. Data Flow

### 4.1 Non-Fatal Exception (CrashReportingPlugin — Non-Terminal)

1. User code calls `CrashReportingPlugin.reportError(_:groupingString:)` on any thread.
2. Plugin wraps the `Error` in a `CodableError` value and reads the current `sessionID` from a thread-safe cache.
3. Plugin constructs a `NonFatalEvent` with a fresh UUID and nanosecond timestamp.
4. Plugin calls `await client?.submitEvent(.nonFatal(event))` inside a detached `Task`. Fire-and-forget; the calling thread is not blocked.
5. Client enriches the event (device context, session attributes) and routes it to the network stack.

### 4.2 Terminal Crash (CrashReportingPlugin — Terminal, ObjC/Signal)

1. At SDK `start()`, `CrashReportingPlugin` calls PLCrashReporter to install the NSException handler and POSIX signal handlers.
2. A fatal signal fires (e.g. `SIGSEGV`). The process is dying.
3. The signal handler executes in an async-signal-safe context. It calls `CrashMarkerWriter.writeMarker(signal:markerDirectoryFD:)`, which writes a fixed-size binary marker to a pre-opened file descriptor using only `write(2)`. No malloc, no Swift runtime, no Objective-C messaging.
4. PLCrashReporter's own handler runs and writes its crash report to its standard location on disk.
5. Process terminates.
6. On the **next launch**, the `Client` calls `recoverPendingCrashMarkers()` during SDK init (before plugins start). The Client reads the SDK's marker directory and PLCrashReporter's pending report, constructs a `CrashEvent`, and submits it normally.
7. The markers are deleted after successful read to prevent duplicate reporting.

### 4.3 Fatal Hang (CrashReportingPlugin — Non-Terminal)

1. At `start()`, a `CFRunLoopObserver` is added to the main run loop on the `.beforeWaiting` and `.afterWaiting` activity stages, toggling an atomic boolean flag.
2. A dedicated watchdog thread polls the flag at a 500 ms interval.
3. If the flag has not toggled within `configuration.hangThreshold` (default 5 s), the watchdog thread captures the main thread's stack trace via `thread_get_state` / `backtrace`.
4. If duration is below `fatalHangThreshold`, the watchdog calls `reportANR(duration:stackTrace:)`, which constructs an `ANREvent` and submits it via `client?.submitEvent(.anr(event))`.
5. If duration reaches `fatalHangThreshold`, the watchdog calls `reportFatalHang(duration:stackTrace:)`, which constructs a `FatalHangEvent` and submits it via `client?.submitEvent(.fatalHang(event))`.
6. Both are fire-and-forget; the watchdog thread does not block.

### 4.4 Bug Report (BugReportingPlugin)

1. User shakes the device (gesture recognizer fires on main thread) or calls `plugin.invoke()` directly.
2. `captureScreenshot()` is called synchronously on the main thread using `UIGraphicsImageRenderer` over the key window. Screenshot reflects UI state at the exact moment of trigger.
3. `presentBugReportUI(screenshot:)` presents a modal sheet over the current key window.
4. User optionally types a comment and attaches additional files.
5. On confirm, `submitReport(userComment:screenshot:extraAttachments:)` is called.
6. Screenshot is written to a temporary file as JPEG on a background thread; an `AttachmentRef` is constructed.
7. A `BugReportEvent` is constructed and submitted via `await client?.submitEvent(.bugReport(event))`.
8. Client enriches the event and routes attachments and metadata to the network stack.

### 4.5 Custom APM Span (APMPlugin)

1. User code calls `apmPlugin.startSpan(name: "checkout")` from any thread.
2. `APMPlugin` reads `client?.currentTracingContext()` to obtain the current `traceID` and `parentSpanID`.
3. A `Span` value is created with a fresh `SpanID` and `startTimeNanos`.
4. A `SpanHandle` wrapping the `Span` is returned to the caller.
5. Caller mutates the handle via `setAttribute`, `addEvent`, `setStatus` from any thread (guarded by `NSLock`).
6. Caller calls `handle.end()`. The handle records `endTimeNanos` and calls `plugin.completeSpan(_:)`.
7. `APMPlugin.completeSpan(_:)` calls `await client?.submitSpan(span)` inside a detached `Task`.

### 4.6 Network Span (APMPlugin + NetworkInterceptor)

1. App code issues a `URLSession` request. The `NetworkInterceptor` (T9) intercepts it.
2. The interceptor calls `apmPlugin.beginNetworkSpan(url:method:traceParent:)`.
3. APMPlugin returns a `SpanHandle` and a W3C `traceparent` header string (`context.w3cTraceParent()`).
4. The interceptor injects the `traceparent` header into the outbound request and holds the `SpanHandle`.
5. When the response arrives (or the request fails/times out), the interceptor sets HTTP status attributes and calls `handle.end()`.
6. The completed network span is submitted to the Client as in §4.5 steps 6–7.

---

## 5. Error Handling

| Failure | Behavior | Recoverable? |
|---|---|---|
| `client` is `nil` when `submitEvent` is called | Event is silently dropped; a `os_log` debug message is emitted. Plugin must not crash. | No — event is lost |
| Screenshot capture returns `nil` (e.g. no key window) | `BugReportEvent` is submitted without a screenshot attachment. User comment and other attachments are preserved. | Partial — report survives |
| Attachment file write fails | The failed `AttachmentRef` is omitted from the event. Remaining attachments proceed. Error is logged via `os_log`. | Partial — report survives without that attachment |
| `SpanHandle.end()` called after `APMPlugin.stop()` | `plugin` weak reference is nil; `completeSpan` is never called. Span is silently discarded. | No — span is lost |
| `SpanHandle.end()` called more than once | Second and subsequent calls detect `endTimeNanos != nil` and return immediately. No duplicate submission. | Yes — idempotent |
| Signal handler fails to open marker file | Signal handler cannot recover; crash marker is not written. On next launch, no recovery occurs for that crash. Root cause is typically sandbox permission misconfiguration. | No — crash not reported |
| PLCrashReporter installation fails | `CrashReportingPlugin.start()` logs the error and continues. Non-fatal and hang detection remain active; only terminal crash symbolication is degraded. | Partial |
| Watchdog thread cannot capture main thread stack trace | ANR/hang event is submitted without a stack trace. `stackTrace` field contains an empty array. | Partial — event survives without stack |
| `recoverPendingCrashMarkers()` finds a corrupt marker file | Corrupt file is deleted. No `CrashEvent` is submitted for it. Loss is logged via `os_log`. | No — that crash is lost |

---

## 6. Threading & Concurrency

### General model

All producer plugins operate within Swift's structured concurrency model at their async boundaries. The `Client` is a Swift `actor`; all calls into it (`submitEvent`, `submitSpan`, `currentTracingContext`) are `async` and correctly hop to the actor's executor.

### Per-plugin detail

**CrashReportingPlugin — Signal Handlers (CRITICAL)**

POSIX signal handlers execute on an arbitrary thread with most OS services suspended. The following constraints are absolute and non-negotiable:

- Signal handlers MUST NOT allocate memory (no `malloc`, no Swift ARC operations, no `Array` or `Dictionary` literals, no `String` interpolation).
- Signal handlers MUST NOT call into the Swift runtime (no protocol witness table lookups, no `is`/`as` casts, no `@objc` messaging).
- Signal handlers MUST NOT use Swift `async`/`await` or actors.
- Signal handlers MUST NOT call `pthread_mutex_lock` or any non-reentrant synchronisation primitive.
- Signal handlers MUST use only POSIX async-signal-safe functions: `write(2)`, `open(2)`, `close(2)`, `_exit(2)`, `sigaction(2)`. The full list is defined in POSIX.1-2017 §2.4.3.
- The crash marker file descriptor MUST be opened (via `open(2)`) during `start()` and stored in a C global `int`. The signal handler uses this pre-opened fd to write the marker.
- The marker format MUST be a fixed-size C struct written in a single `write(2)` call to guarantee atomicity on the local filesystem.

**CrashReportingPlugin — Watchdog Thread**

- Runs on a dedicated POSIX thread (`pthread_create`) with a name of `com.sdk.crash.watchdog`.
- The "main run loop alive" flag is an `_Atomic(Bool)` C atomic (or Swift's `ManagedAtomic<Bool>` from `swift-atomics`) — no locks.
- Stack trace capture uses `thread_suspend` + `thread_get_state` + `backtrace` on the main thread handle. The main thread is suspended for less than 1 ms.
- ANR/hang events are submitted via `Task { await client?.submitEvent(...) }` from the watchdog thread; the task inherits the global concurrent executor.

**CrashReportingPlugin — Non-Fatal Submission**

- `reportError(_:groupingString:)` is callable from any thread.
- Session ID read is guarded by an `NSLock` around the cached value.
- Submission is via `Task { await client?.submitEvent(.nonFatal(event)) }` — detached, fire-and-forget.

**BugReportingPlugin**

- Gesture recognition and screenshot capture run on the main thread (`@MainActor`).
- Screenshot file I/O and event submission run in a Swift `Task` (cooperative thread pool).
- `submitReport` is called from the UI layer on the main thread; it immediately bridges to async via `Task { }`.

**APMPlugin**

- `startSpan(name:)` is callable from any thread. `currentTracingContext()` on the Client actor is called via `Task.synchronous` only if already in an async context; otherwise the plugin uses a cached synchronous snapshot. (See Open Questions for the `currentTracingContext()` synchronous-access design decision.)
- `SpanHandle` mutation methods (`setAttribute`, `addEvent`, `setStatus`, `end`) are guarded by an `NSLock`. This permits concurrent access from any thread without actor hops.
- `completeSpan(_:)` submits via `Task { await client?.submitSpan(span) }` — detached, fire-and-forget.
- Screen load observation runs on the main thread via `NotificationCenter` (or swizzled `viewDidAppear`).

---

## 7. Performance Constraints

| Metric | Budget |
|---|---|
| `reportError(_:groupingString:)` — time on calling thread | < 1 ms (stack snapshot + Task dispatch only) |
| Signal handler execution time | < 500 µs (single `write(2)` syscall to pre-opened fd) |
| Screenshot capture (`UIGraphicsImageRenderer`) | < 100 ms on main thread (blocks UI briefly; acceptable at gesture trigger time) |
| Watchdog thread poll interval | 500 ms (configurable; lower values increase CPU usage) |
| Main thread suspension for stack trace capture | < 1 ms |
| `SpanHandle` lock contention | Lock held for < 5 µs per mutation (array append or dictionary set) |
| `SpanHandle.end()` — time on calling thread | < 1 ms (lock + Task dispatch) |
| App launch span start latency | < 5 ms from `plugin.start()` to span creation |
| Memory overhead per active `SpanHandle` | < 4 KB (Span struct + events array with no events) |
| Crash marker file size | Fixed 64 bytes |
| Bug report screenshot JPEG file size | < 2 MB (quality tuned to balance fidelity vs. upload cost) |

---

## 8. Platform-Specific Notes

**PLCrashReporter integration**

`CrashReportingPlugin` wraps PLCrashReporter (Objective-C framework). PLCrashReporter must be initialised before any other crash handler is installed. The plugin calls `[PLCrashReporter sharedReporter]` and configures it with a `PLCrashReporterConfig` specifying the `PLCrashReporterSignalHandlerTypeMach` backend on Apple Silicon (preferred) and `PLCrashReporterSignalHandlerTypeBSD` as a fallback. PLCrashReporter's reports are recovered on next launch; the plugin reads `[sharedReporter loadPendingCrashReportData]` and merges it with the SDK's own raw marker before constructing the `CrashEvent`.

**POSIX Signal Handlers**

Signal handlers are installed via `sigaction(2)` (not `signal(3)`, which has undefined re-entrancy semantics). The `sa_flags` field includes `SA_SIGINFO` so the handler receives a `siginfo_t` with the faulting address. The SDK chains to any previously installed handler (reads the old `sa_handler` before installing and calls it at the end of the SDK handler).

**Run Loop Observer**

The `CFRunLoopObserver` is added to `CFRunLoopGetMain()` on the `.commonModes` set. The observer is added with `repeats: true` and order `0`. The watchdog thread references the main run loop via `CFRunLoopGetMain()` called during `start()` on the main thread; the reference is stored and not re-fetched from the watchdog thread.

**UIKit Screenshot Capture**

`UIGraphicsImageRenderer` is used in preference to the deprecated `UIGraphicsBeginImageContextWithOptions`. The renderer operates on the key window's layer via `CALayer.render(in:)`, which captures the composited view hierarchy including `UIVisualEffectView` blur layers. System-owned UI (status bar, keyboard) may not be captured depending on iOS version and privacy policy — this is a known limitation documented in the user-facing SDK docs.

**Background Task Budget for Crash Recovery**

`recoverPendingCrashMarkers()` is called during SDK init, which typically occurs in `application(_:didFinishLaunchingWithOptions:)`. At this point the app has not yet called `UIApplication.beginBackgroundTask`, so recovery runs within the normal foreground launch window. If the app is launched in background (silent push, background fetch), the recovery window is constrained to the background execution time limit (~30 s on iOS 17+). See Open Questions for the background task budget design decision.

**OOM Crash Detection**

iOS terminates processes for OOM without delivering a signal or invoking the NSException handler. Detection is necessarily heuristic: the SDK compares the presence of a "session started" marker (written at session open) with the absence of a "session ended" marker (written at clean shutdown). If the process info from the prior session indicates the app was in the foreground, an OOM is inferred. This is the same heuristic used by Firebase Crashlytics. See Open Questions for the memory pressure API alternative.

---

## 9. Testing Contract

**Mockable boundaries:**

- `Client` (via `MockClient: Client` test double — submit calls recorded, not transmitted)
- `PLCrashReporter` (wrapped behind a `CrashReporterBackend` protocol with a `MockCrashReporterBackend` for unit tests)
- File system marker writing (injectable `MarkerFileWriter` protocol with in-memory implementation for unit tests)
- `CFRunLoopObserver` installation (injectable `RunLoopObserverInstaller` for watchdog unit tests)
- `UIGraphicsImageRenderer` screenshot (injectable `ScreenshotProvider` protocol)
- `currentTimestampNanos()` (injectable `Clock` abstraction to control time in span duration tests)
- `NetworkInterceptor` (stub that directly calls `APMPlugin.beginNetworkSpan`)

**Key test scenarios:**

| # | Scenario | Expected |
|---|---|---|
| 1 | `reportError(_:)` called on background thread | `NonFatalEvent` submitted to Client with correct `domain`, `code`, and non-nil `sessionID`; calling thread not blocked |
| 2 | `reportError(_:groupingString:)` with explicit grouping string | `NonFatalEvent.groupingString` matches provided value |
| 3 | `reportError(_:)` called when `client` is `nil` | No crash; event silently dropped |
| 4 | Crash marker written by signal handler | Fixed-size binary file present in `crashMarkerDirectory` after simulated signal |
| 5 | `recoverPendingCrashMarkers()` called with valid marker on disk | `CrashEvent` submitted to Client; marker file deleted after read |
| 6 | `recoverPendingCrashMarkers()` called with corrupt marker | No event submitted; corrupt file deleted; `os_log` debug message emitted |
| 7 | Watchdog detects main thread unresponsive for ANR threshold | `ANREvent` submitted with non-empty `stackTrace` and correct `duration` |
| 8 | Watchdog detects main thread unresponsive for fatal hang threshold | `FatalHangEvent` submitted; `ANREvent` NOT submitted for same incident |
| 9 | `BugReportingPlugin.invoke()` called on main thread | Screenshot captured; modal UI presented over key window |
| 10 | Bug report submitted with comment and no attachments | `BugReportEvent` with `userComment` set and empty `attachments` submitted to Client |
| 11 | Bug report submitted with screenshot and extra attachment | `BugReportEvent` with two `AttachmentRef` entries; screenshot JPEG file exists at referenced URL |
| 12 | Screenshot capture returns `nil` | `BugReportEvent` submitted without screenshot attachment; no crash |
| 13 | `apmPlugin.startSpan(name:)` called from background thread | Returns `SpanHandle` with correct `traceID` and `parentSpanID` from `currentTracingContext()` |
| 14 | `SpanHandle.end()` called once | `Span.endTimeNanos` set; `client.submitSpan` called exactly once |
| 15 | `SpanHandle.end()` called twice | `client.submitSpan` called exactly once; second `end()` is a no-op |
| 16 | `SpanHandle.setAttribute` called concurrently from 10 threads | No data race; all attributes present in submitted span |
| 17 | `SpanHandle.end()` called after `APMPlugin.stop()` | No crash; span silently discarded |
| 18 | App launch span | Span submitted with `name == "app.launch"` and `startTimeNanos` before SDK `start()` wall time |
| 19 | Network span via `beginNetworkSpan` | Submitted span has `http.method`, `http.url`, and `http.traceparent` attributes; `kind == .client` |
| 20 | OOM inferred from marker state | `CrashEvent` with `type == .oom` submitted on next launch when session-started marker present but session-ended marker absent |

---

## 10. Open Questions

- [ ] **OOM crash detection method**: Should OOM detection use the session marker heuristic (described in §8) or the `os_proc_available_memory` / memory pressure notification API (`DISPATCH_SOURCE_TYPE_MEMORYPRESSURE`) to write a more precise pre-OOM snapshot? The marker heuristic has false positives (force-quit by user); the pressure API has implementation complexity and may fire on non-fatal pressure events.
- [ ] **Background task budget for crash recovery**: If the app is launched in the background (e.g. silent push), `recoverPendingCrashMarkers()` must complete within the background execution budget (~30 s). Should the Client request a `UIBackgroundTask` before calling this method, and if so, who is responsible for requesting it — the Client or the plugin?
- [ ] **APM screen load tracking — swizzling vs. observation**: Auto-instrumented UIViewController tracking can be implemented via method swizzling (`viewDidAppear`) or via a base class / UIViewController extension with a notification. Swizzling is fragile across Swift versions and App Store review policy may flag it. The notification-based approach requires host apps to opt in. Decision needed before T14 implementation begins.
- [ ] **`currentTracingContext()` synchronous access from `SpanHandle`**: `Client.currentTracingContext()` is declared on a Swift actor, making it `async`. `SpanHandle.end()` is a synchronous function that needs the tracing context to set the parent span. Current draft caches the context at `startSpan` time; if the active span changes between `startSpan` and `end`, the parent reference may be stale. Is snapshot-at-creation the correct semantic, or should spans capture context at end time?
- [ ] **Signal handler fd lifetime**: The crash marker file descriptor is opened in `CrashReportingPlugin.start()` and must remain open for the process lifetime. If `stop()` is called and `start()` is called again (hot restart), the fd must be closed and reopened. Confirm whether the Client lifecycle supports start/stop cycles, and whether PLCrashReporter supports re-initialisation.
- [ ] **PLCrashReporter licensing and binary distribution**: PLCrashReporter is MIT-licensed but distributed as a pre-built XCFramework. Confirm whether the team will vendor it, use Swift Package Manager remote reference, or replace it with a first-party crash capture implementation.
- [ ] **NDK/C crash support scope for v2**: The architecture doc mentions NDK/C crashes (signal handler) but the primary platform is iOS. Clarify whether v2 scope includes a separate C/C++ crash handler for games or Flutter embedding, and whether PLCrashReporter's signal handling is sufficient for those use cases.
- [ ] **Hang threshold configurability surface**: Should `hangThreshold` and `fatalHangThreshold` be configurable via remote config (fetched from the Client at runtime) in addition to the local `Configuration` struct? Remote control would allow threshold tuning without a host-app release.
- [ ] **SpanHandle memory management**: `SpanHandle` holds a weak reference to `APMPlugin`. If the user retains a `SpanHandle` beyond the plugin's lifetime (e.g. stores it in a global), the span is silently lost. Should the plugin maintain a strong set of in-flight handles and forcibly end them on `stop()`?
- [ ] **BugReportingPlugin UI framework**: The modal bug report sheet is described generically. Confirm whether it is implemented in UIKit (`.xib` / programmatic), SwiftUI (`UIHostingController` wrapper), or as a configurable hook that lets the host app provide its own UI (headless mode).

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial draft from architecture docs |
