# Module Spec: Interceptors

> **Spec ID:** SDK-001
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** Raw Sources layer in the Data Collection pipeline; feeds into Datahub consumers (NetworkLogsPlugin, ConsoleLogsPlugin, UserTrackingPlugin, APMNetworkTracer, etc.)

---

## 1. Responsibility

**Does:** Hooks into iOS system APIs (URLProtocol, UIApplication touch callbacks, NotificationCenter, os_log streams) to capture raw events and re-emit them to a registered set of typed observers. Applies only the minimal structural transformation required to hand data off (e.g., copying URLRequest headers), never business-level interpretation.

**Does not:** Interpret, classify, filter, enrich, or store captured data; that is the responsibility of downstream consumers (Data Plugins). Interceptors do not know about Datahub, spans, sessions, or any feature-level concept.

---

## 2. Public Interface

```swift
// MARK: - Shared Observer Lifecycle

/// All observer tokens are reference-counted handles returned on registration.
/// Releasing the token automatically unregisters the observer.
public final class ObserverToken: @unchecked Sendable {
    private let cancellation: @Sendable () -> Void
    internal init(cancellation: @escaping @Sendable () -> Void) {
        self.cancellation = cancellation
    }
    deinit { cancellation() }
}


// MARK: - Network Interceptor

/// A single network event emitted by NetworkInterceptor.
/// Captures the full request/response cycle as immutable value types.
public struct NetworkEvent: Sendable {
    public enum Phase: Sendable {
        case requestStarted(URLRequest)
        /// `data` is the accumulated body bytes at the time of the callback.
        case dataReceived(taskID: UUID, data: Data)
        case requestCompleted(taskID: UUID, response: URLResponse, data: Data, durationNanos: UInt64)
        case requestFailed(taskID: UUID, error: Error, durationNanos: UInt64)
        case uploadProgress(taskID: UUID, bytesSent: Int64, totalBytes: Int64)
        case downloadProgress(taskID: UUID, bytesReceived: Int64, totalBytes: Int64)
    }
    public let taskID: UUID
    public let phase: Phase
    /// Monotonic timestamp (nanoseconds since boot).
    public let timestampNanos: UInt64
}

/// A raw gRPC call event for clients that do not use URLSession.
/// Consumers receive this via the same NetworkInterceptorObserver protocol.
public struct GRPCNetworkEvent: Sendable {
    public let callID: UUID
    public let serviceName: String
    public let methodName: String
    public let requestMetadata: [String: String]
    public let responseMetadata: [String: String]?
    public let statusCode: Int?
    public let error: Error?
    public let startTimeNanos: UInt64
    public let endTimeNanos: UInt64?
}

/// Conformors receive raw network events before any SDK processing.
public protocol NetworkInterceptorObserver: AnyObject, Sendable {
    /// Called for URLSession-based events.
    func networkInterceptor(_ interceptor: NetworkInterceptor, didCapture event: NetworkEvent)
    /// Called for gRPC events manually reported via `reportGRPCEvent(_:)`.
    func networkInterceptor(_ interceptor: NetworkInterceptor, didCaptureGRPC event: GRPCNetworkEvent)
}

/// Controls whether the interceptor injects W3C traceparent headers into outgoing requests.
public protocol TracingContextProvider: Sendable {
    /// Returns the current TracingContext at the moment a request is about to fire.
    /// Returning `nil` suppresses header injection for that request.
    func currentTracingContext() -> TracingContext?
}

/// Entry point for network traffic interception.
/// Implemented as a URLProtocol subclass internally; exposed through this actor facade.
public actor NetworkInterceptor: SDKLifecycleAware {

    // MARK: Shared singleton
    public static let shared = NetworkInterceptor()

    // MARK: Configuration
    /// When set, outgoing requests will receive an injected `traceparent` header.
    public func setTracingContextProvider(_ provider: (any TracingContextProvider)?)

    // MARK: Observer registry
    /// Register an observer to receive all future NetworkEvents.
    /// Returns an ObserverToken; the observer is unregistered when the token is deallocated.
    @discardableResult
    public func addObserver(_ observer: any NetworkInterceptorObserver) -> ObserverToken

    // MARK: URLSession configuration injection (session-scoped)
    /// Inserts the SDK's URLProtocol subclass into the given configuration's `protocolClasses`.
    /// Must be called before the URLSession is created. Has no effect if already registered.
    public static func inject(into configuration: URLSessionConfiguration)

    // MARK: gRPC manual injection API
    /// For non-URLSession gRPC clients, call this from your gRPC interceptor to feed events
    /// into the same observer pipeline.
    public func reportGRPCEvent(_ event: GRPCNetworkEvent)

    // MARK: SDKLifecycleAware
    public func start()
    public func stop()
}

// MARK: - Touch Interceptor

/// A raw touch event captured from UIApplication or UIWindow.
public struct TouchEvent: Sendable {
    public enum Kind: Sendable {
        case began, moved, ended, cancelled
    }
    /// Normalized coordinate in the key window's coordinate space.
    public struct Point: Sendable {
        public let x: CGFloat
        public let y: CGFloat
    }
    public let kind: Kind
    public let points: [Point]
    public let timestampNanos: UInt64
    /// The accessibility identifier of the hit-tested view, if available.
    public let targetAccessibilityID: String?
}

public protocol TouchInterceptorObserver: AnyObject, Sendable {
    func touchInterceptor(_ interceptor: TouchInterceptor, didCapture event: TouchEvent)
}

public actor TouchInterceptor: SDKLifecycleAware {
    public static let shared = TouchInterceptor()

    @discardableResult
    public func addObserver(_ observer: any TouchInterceptorObserver) -> ObserverToken

    // MARK: SDKLifecycleAware
    /// Installs UIApplication sendEvent swizzle on start; removes on stop.
    public func start()
    public func stop()
}

// MARK: - App Lifecycle Interceptor

public enum AppLifecycleEvent: Sendable {
    case willEnterForeground
    case didBecomeActive
    case willResignActive
    case didEnterBackground
    case willTerminate
    case didReceiveMemoryWarning
    /// UIScene-level transitions (iOS 13+).
    case sceneWillEnterForeground(sceneID: String)
    case sceneDidEnterBackground(sceneID: String)
}

public protocol AppLifecycleInterceptorObserver: AnyObject, Sendable {
    func appLifecycleInterceptor(
        _ interceptor: AppLifecycleInterceptor,
        didCapture event: AppLifecycleEvent,
        at timestampNanos: UInt64
    )
}

public actor AppLifecycleInterceptor: SDKLifecycleAware {
    public static let shared = AppLifecycleInterceptor()

    @discardableResult
    public func addObserver(_ observer: any AppLifecycleInterceptorObserver) -> ObserverToken

    public func start()
    public func stop()
}

// MARK: - Console Interceptor

/// A single captured log line from any of the configured sources.
public struct ConsoleLogEvent: Sendable {
    public enum Source: Sendable {
        /// Captured via pipe(2) redirect of STDERR/STDOUT.
        case standardStream
        /// Injected directly by SDK internals (e.g., a thin os_log shim).
        case sdkInjected
    }
    public let source: Source
    public let rawLine: String
    public let timestampNanos: UInt64
}

public protocol ConsoleInterceptorObserver: AnyObject, Sendable {
    func consoleInterceptor(_ interceptor: ConsoleInterceptor, didCapture event: ConsoleLogEvent)
}

public actor ConsoleInterceptor: SDKLifecycleAware {
    public static let shared = ConsoleInterceptor()

    @discardableResult
    public func addObserver(_ observer: any ConsoleInterceptorObserver) -> ObserverToken

    public func start()
    public func stop()
}
```

---

## 3. Dependencies

| Dependency | Interface | Direction | Purpose |
|---|---|---|---|
| `TracingContext` (from `gateway.md`) | `TracingContext.w3cTraceParent()` | Inbound (pulled by NetworkInterceptor via `TracingContextProvider`) | Inject W3C `traceparent` header into outgoing URLRequests |
| `SDKLifecycleAware` (shared types) | `start()` / `stop()` | Inbound (SDK coordinator calls) | Activate and deactivate system hooks in a controlled order |
| `NetworkLogsPlugin` (consumer) | `NetworkInterceptorObserver` | Outbound (observer registration) | Logs plugin subscribes to NetworkInterceptor for Datahub writes |
| `APMNetworkTracer` (consumer) | `NetworkInterceptorObserver` | Outbound (observer registration) | Tracing consumer subscribes to same NetworkInterceptor instance |
| `ConsoleLogsPlugin` (consumer) | `ConsoleInterceptorObserver` | Outbound (observer registration) | Console plugin subscribes to raw log lines for Datahub writes |
| `UserTrackingPlugin` / `ReplayPlugin` (consumers) | `TouchInterceptorObserver` | Outbound (observer registration) | Both subscribe independently to raw touch events |
| `UserEventsPlugin` (consumer) | `AppLifecycleInterceptorObserver` | Outbound (observer registration) | App lifecycle events feed into session and user event tracking |

> Interceptors have **no direct dependency on `Datahub`**. All Datahub interaction is the responsibility of consumer plugins.

---

## 4. Data Flow

### Step-by-step: Outgoing HTTPS request captured, enriched with trace, and delivered to two consumers

1. App code creates a `URLSession` using a configuration that was previously passed to `NetworkInterceptor.inject(into:)`. The SDK's `URLProtocol` subclass (`IBGURLProtocol`) is present in `protocolClasses`.

2. The app fires a `URLSessionDataTask`. UIFoundation routes the request through the registered protocol class list. `IBGURLProtocol.canInit(with:)` returns `true` for http/https schemes not already marked as SDK-internal.

3. `IBGURLProtocol.startLoading()` is called on an arbitrary background thread. The protocol:
   a. Stamps the task with a new `UUID` (task ID).
   b. Calls `NetworkInterceptor.shared`'s `TracingContextProvider` (if set) to retrieve the current `TracingContext`.
   c. If a context is available, clones the `URLRequest` and appends the header `traceparent: <w3cTraceParent string>`.
   d. Fires the modified request using an internal `URLSession` (marked with a sentinel header to prevent re-interception).
   e. Emits a `NetworkEvent(taskID:, phase: .requestStarted(modifiedRequest), timestampNanos:)` to the observer registry.

4. As response data arrives, `IBGURLProtocol` accumulates body bytes and emits `.dataReceived` events. On completion it emits `.requestCompleted` (or `.requestFailed`).

5. The observer registry iterates all registered `NetworkInterceptorObserver` instances (e.g., `NetworkLogsPlugin` and `APMNetworkTracer`) and calls `networkInterceptor(_:didCapture:)` on each. This dispatch happens on an internal serial queue inside `NetworkInterceptor`; observers must not block this queue.

6. `NetworkLogsPlugin` converts the `NetworkEvent` into a `LogEntry` and calls `Datahub.append(_:)`.
   `APMNetworkTracer` opens or closes a `Span` and writes it to the Telemetry Hub.

### Concrete example: gRPC call (non-URLSession)

1. App's gRPC interceptor (outside the SDK) receives an outgoing call to `UserService/GetProfile`.
2. It constructs a `GRPCNetworkEvent` and calls `NetworkInterceptor.shared.reportGRPCEvent(event)`.
3. `NetworkInterceptor` emits the event to all registered observers' `networkInterceptor(_:didCaptureGRPC:)` method.
4. `APMNetworkTracer` records a gRPC span; `NetworkLogsPlugin` logs the call metadata.

---

## 5. Error Handling

| Failure | Behavior | Recoverable? |
|---|---|---|
| `IBGURLProtocol.startLoading()` internal session fails | Propagates the error back to the client via `URLProtocolClient.urlProtocol(_:didFailWithError:)`; emits a `.requestFailed` event to observers | Yes — client request surfaces the error normally |
| Observer throws / crashes during event dispatch | Each observer is called inside a separate `do/catch`; a faulting observer is silently removed from the registry and an internal SDK warning is logged | Partial — other observers continue unaffected |
| `ObserverToken` released while event is in-flight | The actor serializes registry mutations; in-flight dispatch completes before the observer entry is removed (copy-on-write snapshot of the observer list is taken before iteration) | Yes |
| Pipe redirect for console stream fails (STDERR/STDOUT redirect) | `ConsoleInterceptor` logs an SDK-internal warning and starts in degraded mode (no stream capture); SDK-injected log lines still flow | Partial — injected lines work, native print/os_log capture unavailable |
| `URLProtocol.registerClass()` rejected (e.g., in App Extension) | `NetworkInterceptor.start()` detects the failure via environment check and no-ops; emits an SDK-internal warning | No — network interception unavailable in that extension context |
| Recursive re-interception of SDK's own internal requests | Sentinel header check in `canInit(with:)` returns `false`; request is passed through untouched | Yes — by design |

---

## 6. Threading & Concurrency

### URLProtocol callbacks

`IBGURLProtocol` methods (`startLoading`, `stopLoading`, delegate callbacks) arrive on **arbitrary background threads** managed by CFNetwork. All mutable state within the protocol instance is confined to that instance and accessed only from its own callback thread. Cross-instance shared state (the observer registry) is accessed only through the `NetworkInterceptor` actor.

### NetworkInterceptor actor

`NetworkInterceptor` is a Swift `actor`. Observer registration/unregistration and event fan-out are serialized on the actor's executor. URLProtocol callbacks bridge onto the actor using `Task { await NetworkInterceptor.shared.emit(event) }`. The actor holds a snapshot (`Array`) of current observers at the start of each fan-out to avoid holding a lock while calling into observers.

### Observer requirements

Observer methods (`networkInterceptor(_:didCapture:)` etc.) are called from within the actor's executor. Observers **must not** perform synchronous blocking work or re-entrantly call back into the interceptor. Long-running work must be dispatched to the observer's own queue or actor.

### TouchInterceptor

`UIApplication.sendEvent(_:)` is called on the **main thread**. The `TouchInterceptor` reads the event synchronously on the main thread (to avoid a copy of UITouch, which is not Sendable), extracts a value-typed `TouchEvent` struct, and then emits it to observers via a background-dispatched `Task`.

### AppLifecycleInterceptor

`NotificationCenter` posts lifecycle notifications on the **main thread**. The interceptor receives them on the main thread, constructs the value-typed `AppLifecycleEvent`, and fans out to observers via `Task { await AppLifecycleInterceptor.shared.emit(...) }`.

### ConsoleInterceptor

The pipe-redirect read loop runs on a **dedicated background thread** (not a Swift concurrency thread, to avoid pool starvation). Captured strings are packaged as `ConsoleLogEvent` and emitted to observers via `Task`.

### Summary

| Interceptor | Incoming thread | Fan-out mechanism |
|---|---|---|
| `NetworkInterceptor` | Arbitrary CFNetwork thread | Actor serialized; `Task` bridge |
| `TouchInterceptor` | Main thread | Value copy on main; `Task` to actor |
| `AppLifecycleInterceptor` | Main thread | Value copy on main; `Task` to actor |
| `ConsoleInterceptor` | Dedicated background read thread | `Task` to actor |

---

## 7. Performance Constraints

| Metric | Budget |
|---|---|
| NetworkInterceptor added latency per request (header injection + fan-out) | < 1 ms p99 on the hot path |
| TouchInterceptor overhead per `sendEvent` call | < 50 µs (main thread; must not drop frames) |
| AppLifecycleInterceptor overhead per event | < 100 µs (infrequent; budget is generous) |
| ConsoleInterceptor pipe read latency | < 5 ms; log lines may be batched up to 100 ms before fan-out |
| Observer registry size (practical maximum) | 16 observers per interceptor type |
| Memory overhead of accumulated network response body (before `.requestCompleted`) | Capped at 4 MB per task; bytes beyond cap are truncated and flagged in the event |
| Background thread count introduced by interceptors | 1 (console pipe reader); all others use Swift concurrency cooperative pool |

---

## 8. Platform-Specific Notes

### URLProtocol Registration

There are two registration paths, and **both may be needed** depending on how the host app creates URLSessions:

1. **Global registration** via `URLProtocol.registerClass(IBGURLProtocol.self)` — intercepts requests made through `URLSession.shared` and any session created with a default configuration **after** registration. Does not retroactively affect existing sessions.

2. **Per-session injection** via `NetworkInterceptor.inject(into: configuration)` — inserts the class into `configuration.protocolClasses` before the session is created. This is the **only reliable path** for custom `URLSessionConfiguration` instances (e.g., background sessions, ephemeral sessions). Must be documented for host app integration.

### Swift Concurrency / async-await URLSession

On iOS 15+, `URLSession.data(for:)` and related `async` methods do **not** transparently go through registered `URLProtocol` subclasses in all configurations. Specifically:

- If the session was created with a configuration that includes the protocol class (via `inject(into:)`), async tasks **are** intercepted.
- `URLSession.shared.data(for:)` uses a system-managed session that may bypass custom protocol classes on some OS versions.

This is a known platform limitation. The spec acknowledges that **100% coverage of async URLSession calls cannot be guaranteed** without per-session injection. The SDK documentation must instruct integrators to use `NetworkInterceptor.inject(into:)` for any custom URLSession they create.

### App Extensions

`URLProtocol.registerClass()` is **not available** in Network Extensions (e.g., `NEPacketTunnelProvider`). `NetworkInterceptor.start()` checks the extension context via `Bundle.main.bundlePath` conventions and no-ops silently if running in an unsupported extension type.

**Share extensions** and **Today widgets** also cannot use `UIApplication.shared`, so `TouchInterceptor.start()` must guard on `UIApplication.responds(to: #selector(UIApplication.sendEvent))` and no-op if unavailable.

### Method Swizzling

`TouchInterceptor` requires swizzling `UIApplication.sendEvent(_:)` (or, for SwiftUI-only apps, `UIWindow.sendEvent(_:)`) to intercept raw touch events. This uses Objective-C runtime (`class_getInstanceMethod` / `method_exchangeImplementations`). Swizzling is performed exactly once at `start()` and reversed at `stop()`.

**SwiftUI gap:** In apps using the SwiftUI App lifecycle without a `UIApplicationDelegate`, a `UIWindow` is still created internally by UIKit. Touch interception through `UIWindow.sendEvent(_:)` swizzle remains valid. However, precise view identity (accessibility ID) for hit testing is less reliable in pure SwiftUI hierarchies where views lack explicit `.accessibilityIdentifier` modifiers.

### gRPC (non-URLSession)

iOS gRPC clients (e.g., `grpc-swift` using `NIOHTTP2` transport) do not go through URLSession and are invisible to `IBGURLProtocol`. The `reportGRPCEvent(_:)` injection API is the **only interception path** for these clients. Integration requires the host app (or a provided gRPC client interceptor helper) to call this API. A ready-made `GRPCSDKInterceptor` conforming to `grpc-swift`'s `ClientInterceptor` protocol is out of scope for this spec but should be a follow-up task.

### Background Sessions

`URLSessionConfiguration.background(withIdentifier:)` sessions run in a separate process (`com.apple.nsurlsessiond`). `IBGURLProtocol` is **not** injected into background sessions. Network events from background sessions are not captured. This is a known platform constraint.

---

## 9. Testing Contract

**Mockable boundaries:**
- `TracingContextProvider` (protocol) — inject a mock to test header injection logic in isolation
- `NetworkInterceptorObserver` (protocol) — use a `MockNetworkObserver` to assert emitted events without a real plugin
- `TouchInterceptorObserver`, `AppLifecycleInterceptorObserver`, `ConsoleInterceptorObserver` — same pattern
- `IBGURLProtocol` internal session — injectable via a `URLSessionFactory` closure on `NetworkInterceptor` (internal, for testing)

**Key test scenarios:**

| # | Scenario | Expected |
|---|---|---|
| 1 | Request fired through a URLSession created with `inject(into:)` | `IBGURLProtocol` intercepts it; `.requestStarted` event emitted to all registered observers |
| 2 | `TracingContextProvider` returns a non-nil context | Outgoing `URLRequest` contains `traceparent` header matching `context.w3cTraceParent()` |
| 3 | `TracingContextProvider` returns `nil` | No `traceparent` header injected; request forwarded unmodified |
| 4 | SDK's own internal request fired | `canInit(with:)` returns `false`; no re-interception; no event emitted |
| 5 | Two observers registered; request completes | Both observers receive `.requestCompleted` event with identical payload |
| 6 | Observer's `ObserverToken` released mid-session | Observer is removed from registry; subsequent events not delivered to it; other observers unaffected |
| 7 | Faulting observer throws on `didCapture` | Error caught; observer removed; remaining observers still receive the event |
| 8 | `reportGRPCEvent(_:)` called with a synthetic `GRPCNetworkEvent` | All observers receive `didCaptureGRPC` callback with the exact event payload |
| 9 | Response body exceeds 4 MB cap | `.requestCompleted` event contains truncated data and a flag attribute; no crash |
| 10 | `TouchInterceptor.start()` called in App Extension context | No-op; no crash; SDK logs internal warning |
| 11 | `AppLifecycleInterceptor` receives `UIApplicationDidEnterBackgroundNotification` | Observer receives `.didEnterBackground` with a monotonic timestamp within 1 ms of notification receipt |
| 12 | `ConsoleInterceptor` captures a `print("hello")` on STDERR redirect | Observer receives `ConsoleLogEvent` with `rawLine` containing "hello" and `source: .standardStream` |
| 13 | `ConsoleInterceptor` fails to install pipe | Interceptor emits SDK-internal warning; SDK-injected events still reach observers |
| 14 | `NetworkInterceptor.stop()` called | Protocol class unregistered; no new events emitted; in-flight tasks complete normally and their events are dropped after stop |

---

## 10. Open Questions

- [ ] **Swizzling vs. subclassing for TouchInterceptor:** Is `UIApplication.sendEvent(_:)` swizzling the right approach, or should the SDK require integrators to subclass `UIApplication` and forward events? Swizzling is simpler for integrators but carries risks if multiple SDKs swizzle the same method. Need to audit the old SDK's approach and check for conflicts with popular 3rd-party SDKs (e.g., Firebase, Datadog).

- [ ] **SwiftUI touch interception completeness:** For SwiftUI apps with deeply nested `View` hierarchies, `UIWindow.sendEvent` gives us raw CGPoints but no reliable view identity. Should `TouchInterceptor` attempt a best-effort hit-test, or should view identity be the responsibility of the consumer (e.g., ReplayPlugin)? This has implications for the `targetAccessibilityID` field on `TouchEvent`.

- [ ] **async/await URLSession coverage:** Should the SDK document a lint rule or build-time check that flags direct use of `URLSession.shared.data(for:)` without `inject(into:)`? Or should we attempt a more invasive swizzle of `URLSession.__async_data(for:)` private methods (fragile, App Store risk)?

- [ ] **gRPC interceptor helper:** A first-class `GRPCSDKInterceptor` for `grpc-swift` would significantly reduce the burden on integrators. Should this be in scope for the v2 initial release or a fast-follow? This affects T9 (Network Spans) timeline.

- [ ] **Background URLSession events:** Background session network activity is unobservable via URLProtocol. Is there a use case where the SDK needs to capture background download/upload events? If so, what is the interception strategy (e.g., requiring integrators to call a manual reporting API similar to gRPC)?

- [ ] **os_log interception depth:** `OSLog` / `os_log` output is not directly capturable via STDERR/STDOUT redirect on modern iOS. The current design uses a pipe-redirect approach that catches `print()` but may miss structured `os_log` entries. Options: (a) require integrators to use a thin wrapper that calls both `os_log` and `ConsoleInterceptor.reportLine(_:)`, (b) attempt private API access to the `OSLogStore` (App Store risk), or (c) document the gap and only promise `print()` capture. Decision needed before T10 implementation.

- [ ] **ObserverToken thread safety:** `ObserverToken.deinit` can be called from any thread. The current design calls `cancellation()` in `deinit`, which posts to the actor. Confirm this is safe and does not risk actor re-entrancy deadlocks in edge-case teardown sequences.

- [ ] **ConsoleInterceptor and App Extensions:** Pipe redirection of STDOUT/STDERR in App Extensions (e.g., Share Extension) may have unexpected side effects or be disallowed. Need to test in each extension type the SDK claims to support.

- [ ] **Multi-process architecture (iPhone mirroring, macCatalyst):** Does the interceptor model need to account for multi-process UIKit contexts (e.g., macCatalyst, Stage Manager multi-window)? `AppLifecycleInterceptor` scene events partially address this but scene lifecycle parity with foreground/background needs validation.

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial draft from architecture docs |
