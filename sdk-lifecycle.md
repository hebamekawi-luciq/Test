# Module Spec: SDK Lifecycle

> **Spec ID:** SDK-010
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** Initializer component (Abstract Overview §Components); SDK lifecycle transitions (Abstract Overview §Lifecycle & Sequences); Session ghost model (Sessions Deep Dive §Core)

---

## 1. Responsibility

**Does:** Orchestrates the entire SDK startup sequence, dependency injection graph, plugin discovery, and lifecycle state machine from first-process-load through activation, deactivation, and teardown.

**Does not:** Implement any observability functionality itself — it only wires together modules that do.

---

## 2. Public Interface

```swift
import Foundation
import UIKit

// MARK: - Luciq (public entry point)

/// The top-level SDK entry point. All SDK configuration and lifecycle control
/// flows through this type. Consumers interact with this type only — they
/// never instantiate internal modules directly.
///
/// Usage:
/// ```swift
/// // AppDelegate.application(_:didFinishLaunchingWithOptions:)
/// Luciq.configure(appToken: "your-app-token") { config in
///     config.reportingEnabled = .all
///     config.networkLoggingEnabled = true
/// }
/// ```
public enum Luciq {

    // MARK: Configuration & Startup

    /// Configures and activates the SDK.
    ///
    /// Must be called from `application(_:didFinishLaunchingWithOptions:)` or
    /// `scene(_:willConnectTo:options:)`. Calling this more than once is a no-op
    /// after the first call; subsequent calls are silently ignored.
    ///
    /// - Parameters:
    ///   - appToken: The app token from the Luciq dashboard.
    ///   - configure: Optional closure to customise default configuration.
    ///     Called synchronously before the SDK starts.
    @MainActor
    public static func configure(
        appToken: String,
        configure: ((inout SDKConfiguration.Builder) -> Void)? = nil
    )

    // MARK: Runtime Control

    /// Enables the SDK if it was built in a disabled state or previously disabled.
    /// No-op if already enabled.
    public static func enable()

    /// Disables the SDK. Purges all collected data and shuts down all components.
    /// The SDK can be re-enabled by calling `enable()`.
    public static func disable()

    // MARK: State Query

    /// Whether the SDK is currently in the Activated state.
    public static var isEnabled: Bool { get }

    // MARK: Background Session Events (must be forwarded from AppDelegate)

    /// Forward this call from `application(_:handleEventsForBackgroundURLSession:completionHandler:)`.
    /// Required for Transport's background URLSession to function correctly.
    public static func handleEventsForBackgroundURLSession(
        identifier: String,
        completionHandler: @escaping () -> Void
    )
}

// MARK: - SDKConfiguration.Builder

extension SDKConfiguration {

    /// Mutable builder used inside the `configure` closure.
    public struct Builder {
        /// Whether the SDK starts in enabled or disabled mode.
        /// Default: `true`.
        public var isEnabled: Bool = true

        /// Controls which reporter types are active.
        /// Default: `.all`.
        public var reportingEnabled: ReportingOptions = .all

        /// Whether network requests are captured and logged.
        /// Default: `true`.
        public var networkLoggingEnabled: Bool = true

        /// Whether session replay is active.
        /// Default: `false` (opt-in).
        public var sessionReplayEnabled: Bool = false

        /// Whether APM (performance monitoring) is active.
        /// Default: `true`.
        public var apmEnabled: Bool = true

        /// Minimum log level for SDK's own internal diagnostic output.
        /// Default: `.warn` in release, `.debug` in debug builds.
        public var sdkLogLevel: LogLevel = {
            #if DEBUG
            return .debug
            #else
            return .warn
            #endif
        }()

        /// Override the default backend endpoint. Leave nil for production default.
        public var endpoint: URL? = nil
    }
}

// MARK: - SDKLifecycleState

/// The SDK's lifecycle state machine.
public enum SDKLifecycleState: Sendable {
    /// SDK is initializing. Ghost session is active. Only light components running.
    case initializing
    /// `configure()` has been called. SDK is wiring up and starting components.
    case starting
    /// SDK is fully operational.
    case activated
    /// SDK is disabled. All components are stopped. Data is purged.
    case deactivated
    /// SDK is in the process of shutting down (during `disable()` or `deinit`).
    case stopping
}
```

---

## 3. Dependencies

| Dependency | Interface | Direction | Purpose |
|---|---|---|---|
| `SessionTracer` | `SessionTracerProtocol` (actor) | Outbound | Creates ghost session at init, materializes on activate, ends on deactivate |
| `Client` | `Client` (actor) | Outbound | Wired up with Transport, Datahub, ContextsHub; starts on activate |
| `Transport` | `Transport` | Outbound | Instantiated with config (NetworkTransport by default); owned by Client |
| `Datahub` | `Datahub` (actor) | Outbound | Instantiated at startup; injected into all DataPlugin instances |
| `ContextsHub` | `ContextsHub` (actor) | Outbound | Instantiated at startup; injected into all ContextAttributor instances |
| `NetworkInterceptor` | `NetworkInterceptor` (actor) | Outbound | Started early (pre-build) for pre-build network log capture |
| `AppLifecycleInterceptor` | `AppLifecycleInterceptor` (actor) | Outbound | Feeds foreground/background events to SessionTracer |
| `CrashReportingPlugin` | `SDKPlugin` | Outbound | Started early; crash markers written pre-build |
| All `DataPlugin` instances | `DataPlugin` | Outbound | Started on activate |
| All `ContextAttributor` instances | `ContextAttributor` | Outbound | Started on activate |
| `BugReportingPlugin` | `SDKPlugin` | Outbound | Started on activate |
| `APMPlugin` | `SDKPlugin` | Outbound | Started on activate |

---

## 4. Data Flow

### 4.1 Lifecycle State Machine

```
Process load
     │
     ▼
┌──────────────────────────────────────────────────────┐
│  INITIALIZING (pre-configure)                         │
│  • NetworkInterceptor registered (light mode)         │
│  • AppLifecycleInterceptor registered                 │
│  • CrashReportingPlugin started (crash markers only)  │
│  • SessionTracer creates ghost session                │
│  • Datahub + ContextsHub instantiated                 │
└────────────────────┬─────────────────────────────────┘
                     │ Luciq.configure(appToken:) called
                     ▼
┌──────────────────────────────────────────────────────┐
│  STARTING (synchronous, on main thread)               │
│  • Configuration resolved                             │
│  • Transport instantiated (NetworkTransport)          │
│  • Client instantiated (with Transport, Datahub,      │
│    ContextsHub, SessionTracer)                        │
│  • Client calls recoverPendingCrashMarkers()          │
│  • If isEnabled == false → transition to DEACTIVATED  │
│  • If isEnabled == true  → transition to ACTIVATED    │
└────────────────────┬─────────────────────────────────┘
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
  isEnabled = true       isEnabled = false
          │                     │
          ▼                     ▼
┌─────────────────┐   ┌─────────────────────┐
│  ACTIVATED      │   │  DEACTIVATED         │
│  • Ghost        │   │  • Ghost session      │
│    session      │   │    purged             │
│    materialized │   │  • All plugins stopped│
│  • All plugins  │   │  • Datahub purged     │
│    started      │   │  • ContextsHub cleared│
│  • Attributors  │   └─────────────────────-┘
│    capture      │
│    contexts     │
└────────┬────────┘
         │ Luciq.disable()
         ▼
┌─────────────────────────────────────────────────────┐
│  STOPPING                                            │
│  • Current session ended (reason: .userDisabled)     │
│  • All plugins stopped (reverse start order)         │
│  • Transport.flush() awaited (best-effort)           │
│  • Datahub.purge()                                   │
│  • ContextsHub.clearUserContext()                    │
│  • SessionTracer.stop()                              │
└─────────────────────────────────────────────────────┘
         │
         ▼
   DEACTIVATED
         │ Luciq.enable()
         ▼
   (re-run STARTING sequence)
```

### 4.2 Concrete Startup Example

```
t=0ms   Process loads. SDKBootstrapper.onLoad() runs via +load or static init.
t=1ms   NetworkInterceptor.registerURLProtocol() called (pre-build network capture).
t=1ms   SessionTracer.start() → ghost session created.
          ghost.metadata = { sessionID: "a1b2c3d4", traceID: "4bf92f...", isGhost: true }
t=1ms   CrashReportingPlugin.start() → installs NSException handler, signal handlers.

t=50ms  AppDelegate.application(_:didFinishLaunchingWithOptions:) called.
t=50ms  Luciq.configure(appToken: "abc-123") { $0.sessionReplayEnabled = true }
t=50ms  → SDKConfiguration resolved.
t=50ms  → NetworkTransport(config: NetworkTransportConfiguration(endpoint: URL("https://api.luciq.io")))
t=50ms  → Client(transport: transport, datahub: datahub, contextsHub: contextsHub, sessionTracer: tracer)
t=51ms  → Task { await client.recoverPendingCrashMarkers() }  // async, non-blocking
t=51ms  → SessionTracer.materializeGhostSession()
           writes luciq/sessions/a1b2c3d4/metadata.json
t=51ms  → DeviceContextAttributor.start()
           writes DeviceContext + AppContext to ContextsHub
t=51ms  → UserContextAttributor.start() (restores persisted user context)
t=51ms  → ConsoleLogsPlugin.start()
t=51ms  → NetworkLogsPlugin.start() (subscribes to NetworkInterceptor already running)
t=51ms  → UserStepsPlugin.start()
t=51ms  → APMPlugin.start() (back-dates app launch span to process start time)
t=51ms  SDK fully activated. state = .activated
```

---

## 5. Error Handling

| Failure | Behavior | Recoverable? |
|---|---|---|
| `configure()` called with empty `appToken` | Logs error, SDK stays in `.initializing` state | No |
| `configure()` called after already activated | No-op, silent | N/A |
| Transport instantiation fails | Falls back to `ConsoleTransport`; logs warning | Partial |
| Session directory creation fails on disk | Logs error; SDK continues with in-memory only | Yes (degraded) |
| A plugin's `start()` throws | Caught and logged; remaining plugins continue starting | Yes |
| `recoverPendingCrashMarkers()` fails | Logged; SDK continues operating normally | Yes (lost crash) |
| `disable()` called while Transport is flushing | `flush()` is awaited with a 5s timeout then cancelled | Yes |

---

## 6. Threading & Concurrency

- `Luciq.configure()` is `@MainActor` — must be called from the main thread. This is enforced by the compiler.
- `Luciq.enable()` and `Luciq.disable()` are thread-safe; they dispatch to an internal SDK serial actor.
- All module instantiation during `configure()` occurs synchronously on the calling thread (main).
- Post-configure async work (crash marker recovery, context persistence restore) is dispatched as detached `Task`s that do not block the caller.
- Plugin `start()` calls occur synchronously during `configure()`. Plugins must not block the main thread in `start()` — any I/O must be dispatched asynchronously inside their own actor.
- `Luciq.handleEventsForBackgroundURLSession` must be forwarded immediately from `AppDelegate` (main thread); Transport handles this internally.

**SDK startup is synchronous on the main thread up to the point of plugin `start()` calls.** Total synchronous budget: < 10 ms.

---

## 7. Performance Constraints

| Metric | Budget |
|---|---|
| `configure()` wall-clock time (main thread, synchronous portion) | < 10 ms |
| Memory overhead at SDK init (before configure) | < 1 MB |
| Memory overhead at full activation | < 5 MB (excl. Datahub entries) |
| `disable()` flush timeout before force-stop | 5 s |
| Plugin start sequence (sum of all plugin `start()` calls) | < 5 ms |

---

## 8. Platform-Specific Notes

### iOS Minimum Deployment Target
iOS 13.0. Swift 5.9+ required (for `actor`, structured concurrency).

### Static Initializer / Early Registration
The `NetworkInterceptor` and `CrashReportingPlugin` must be installed before `configure()` is called to capture pre-build data. On iOS, this is done via a type's `+load` equivalent: a `@_silgen_name("_sdk_pre_init")` function or a `static let` in a module-level type that Swift guarantees initialises before `main()`. The exact mechanism must not break App Extension constraints.

### App Extensions
Several components must be disabled in extension targets:
- `TouchInterceptor` — no `UIApplication` in extensions.
- `SessionReplay` — no `UIWindow` in most extension types.
- `NetworkInterceptor` via `URLProtocol` — not available in Network Extensions.

The SDK detects extension context via `Bundle.main.bundlePath.hasSuffix(".appex")` and disables incompatible components automatically.

### Scene-Based Lifecycle (iOS 13+)
Apps using `UIWindowSceneDelegate` receive `willEnterForeground` per scene, not per app. The `AppLifecycleInterceptor` must handle both `UIApplication.willEnterForegroundNotification` (legacy) and `UIScene.willEnterForegroundNotification` (scenes). Session lifecycle defers to the `SessionTracer` to decide how to handle multi-scene scenarios (see SessionTracer §10 Open Questions).

### Background Execution
`Luciq.disable()` uses `UIApplication.beginBackgroundTask` to request extra background time while `Transport.flush()` completes (up to 5s before timeout).

### `configure()` Call Timing
Calling `configure()` before `applicationDidFinishLaunching` returns is strongly recommended. Calling it lazily (e.g., after an async remote config fetch) is supported but creates a gap in the ghost session's pre-build capture window.

---

## 9. Testing Contract

**Mockable boundaries:**
- `SDKBootstrapper` — injectable hook for pre-`configure()` setup (test can verify crash handlers installed)
- All modules (`Transport`, `Datahub`, `ContextsHub`, `SessionTracer`, each plugin) — injected via DI container, all swappable with mocks
- `SDKConfiguration` — constructed directly in tests

**Key test scenarios:**
| # | Scenario | Expected |
|---|---|---|
| 1 | `configure()` with valid token, default config | State → `.activated`, all plugins started, ghost session materialized |
| 2 | `configure()` with `isEnabled = false` | State → `.deactivated`, ghost session purged, no plugins started |
| 3 | `configure()` called twice | Second call is no-op; all plugin `start()` counts = 1 |
| 4 | `disable()` after activation | State → `.deactivated`, `datahub.purge()` called, all plugins stopped |
| 5 | `enable()` after `disable()` | State → `.activated`, fresh session created |
| 6 | `configure()` with empty `appToken` | SDK stays in `.initializing`, error logged |
| 7 | Plugin `start()` throws | Remaining plugins still started; error logged |
| 8 | `handleEventsForBackgroundURLSession` forwarded | Transport's background session completion handler invoked |
| 9 | `configure()` called from background thread | Compile error (enforced by `@MainActor`) |
| 10 | Transport instantiation fails | SDK falls back to ConsoleTransport, activation succeeds |

---

## 10. Open Questions

- [ ] **Static init mechanism**: What is the approved approach for running pre-`configure()` code (crash handler + interceptor registration) without `+load` (banned in Swift) or `@objc initialize` (deprecated)? Options: `@_silgen_name`, module-level `let`, or a `ContentProvider`-style inject for iOS (there isn't one — this needs a team decision).
- [ ] **DI container**: Should modules be wired up manually (explicit constructor injection, current spec assumption) or via a lightweight service locator? Manual injection is testable but verbose at scale.
- [ ] **Plugin discovery**: Are plugins hard-coded at compile time or dynamically discovered (e.g., via a registered array in each module's `+load` equivalent)? Dynamic discovery enables modular SDK builds but complicates ordering.
- [ ] **`configure()` re-entrancy across processes**: If the app is killed mid-`configure()`, is there any cleanup needed at the next launch (e.g., half-written session directory)?
- [ ] **App Extension SDK variant**: Should the SDK ship a separate slim target for extensions, or should the main SDK auto-detect and self-limit? Auto-detect is simpler for integrators but harder to test.
- [ ] **`disable()` data purge scope**: Does `disable()` purge ALL session directories from disk, or only the current session? Old sessions not yet uploaded could be valuable; immediate purge could be a privacy requirement.
- [ ] **Remote config bootstrap**: Feature flags from the BE arrive after network is available. How should the SDK behave between activation and first BE response? Default-on? Cached previous values?

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial draft from architecture docs |
