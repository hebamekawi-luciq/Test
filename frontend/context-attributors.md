# Module Spec: Context Attributors

> **Spec ID:** SDK-009
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** T15 (Device, OS, Application and SDK Contexts), T16 (User Management and Context), T17 (Tags); frontend-layer writers to T4/T21 (Contexts Hub)

---

## 1. Responsibility

**Does:** Collects environment data from platform APIs and user-supplied input, then writes it into the Contexts Hub using the `ContextsHub` write interface. Each attributor owns one slice of the context namespace: device/app identity, user identity, arbitrary tags, or backend-sourced feature flags.

**Does not:** Read from or aggregate the Contexts Hub; that is the Client's responsibility via `snapshot()`. Attributors do not produce events, store data themselves, or communicate with the network — they are pure writers that delegate all state management to the hub.

---

## 2. Public Interface

### 2.1 Base Protocol — `ContextAttributor`

All attributors share a common base that extends `SDKPlugin` and carries a typed reference to the Contexts Hub. The reference is injected at construction time and held weakly to avoid a retain cycle with the hub actor.

```swift
import Foundation
import UIKit

// MARK: - ContextAttributor (base protocol)

/// Base protocol for all components that write context into the Contexts Hub.
/// Extends `SDKPlugin` so the SDK orchestrator can start/stop attributors
/// via the standard lifecycle mechanism.
public protocol ContextAttributor: SDKPlugin {
    /// The hub this attributor writes into. Injected at construction time.
    var contextsHub: any ContextsHub { get }
}
```

---

### 2.2 DeviceContextAttributor

Captures a `DeviceContext` and `AppContext` from platform APIs on `start()` and writes them into the hub. After the initial write the captured values are treated as static for the lifetime of the process, with the sole exception of locale, which is refreshed on `NSLocale.currentLocaleDidChangeNotification`.

`UIDevice.current` and `UIScreen` must be accessed on the main thread. `ProcessInfo.processInfo` is thread-safe and may be read from any context. Screen dimensions are sourced from the key window's `UIWindowScene` on iOS 16+ to avoid the deprecated `UIScreen.main` API.

```swift
// MARK: - DeviceContextAttributor

/// Reads UIDevice, ProcessInfo, Bundle.main, and the active UIWindowScene,
/// then writes DeviceContext + AppContext to the Contexts Hub at SDK init.
/// After init, only the locale field is refreshed dynamically.
public final class DeviceContextAttributor: ContextAttributor, @unchecked Sendable {

    // MARK: SDKPlugin

    public static let pluginID = "com.sdk.attributor.device"

    // MARK: ContextAttributor

    public let contextsHub: any ContextsHub

    // MARK: Private state

    /// Configuration injected at SDK init (supplies appToken + sdkVersion).
    private let configuration: SDKConfiguration

    /// Token held so NotificationCenter observation stays alive.
    private var localeObserver: NSObjectProtocol?

    // MARK: Init

    public init(contextsHub: any ContextsHub, configuration: SDKConfiguration) {
        self.contextsHub = contextsHub
        self.configuration = configuration
    }

    // MARK: SDKLifecycleAware

    public func start() {
        // UIDevice.current and UIScreen APIs require the main thread.
        // ProcessInfo.processInfo is thread-safe.
        // We hop to MainActor to capture device/screen fields, then write
        // the result to the hub from a detached async context.
        Task { @MainActor in
            let device = DeviceContextAttributor.captureDeviceContext()
            let app    = self.captureAppContext()
            await self.writeContexts(device: device, app: app)
            self.registerLocaleObserver()
        }
    }

    public func stop() {
        if let observer = localeObserver {
            NotificationCenter.default.removeObserver(observer)
            localeObserver = nil
        }
    }

    // MARK: Platform capture (main-thread)

    /// Must be called on the main thread.
    @MainActor
    private static func captureDeviceContext() -> DeviceContext {
        let device = UIDevice.current
        let screen = DeviceContextAttributor.screenBounds()

        return DeviceContext(
            manufacturer: "Apple",
            model: DeviceContextAttributor.resolveModelIdentifier(),
            osName: device.systemName,                      // "iOS"
            osVersion: device.systemVersion,                // e.g. "18.3.1"
            screenWidth: Int(screen.width),
            screenHeight: Int(screen.height),
            screenScale: Float(DeviceContextAttributor.screenScale()),
            locale: Locale.current.identifier              // e.g. "en_US"
        )
    }

    /// Returns the logical pixel dimensions of the main display.
    /// On iOS 16+ reads from the key UIWindowScene to avoid the deprecated
    /// UIScreen.main. Falls back to UIScreen.main on older OS versions.
    @MainActor
    private static func screenBounds() -> CGSize {
        if #available(iOS 16.0, *) {
            // UIWindowScene is the correct API post-deprecation of UIScreen.main.
            let scene = UIApplication.shared
                .connectedScenes
                .compactMap { $0 as? UIWindowScene }
                .first(where: { $0.activationState == .foregroundActive })
                ?? UIApplication.shared
                    .connectedScenes
                    .compactMap { $0 as? UIWindowScene }
                    .first
            if let scene = scene {
                // coordinateSpace.bounds gives points in portrait-invariant space.
                return scene.screen.bounds.size
            }
        }
        // iOS 13–15 fallback. UIScreen.main is deprecated but not yet removed.
        return UIScreen.main.bounds.size
    }

    /// Returns the native display scale factor.
    @MainActor
    private static func screenScale() -> CGFloat {
        if #available(iOS 16.0, *) {
            let scene = UIApplication.shared
                .connectedScenes
                .compactMap { $0 as? UIWindowScene }
                .first
            if let scene = scene {
                return scene.screen.scale
            }
        }
        return UIScreen.main.scale
    }

    /// Returns the machine identifier string (e.g. "iPhone16,2").
    /// Resolution to a human-readable name (e.g. "iPhone 15 Pro Max") is an
    /// open question — see §10.
    private static func resolveModelIdentifier() -> String {
        var systemInfo = utsname()
        uname(&systemInfo)
        // Mirror(reflecting:) gives us tuple-typed storage; we convert via withUnsafeBytes.
        let machineMirror = Mirror(reflecting: systemInfo.machine)
        let identifier = machineMirror.children.reduce("") { identifier, element in
            guard let value = element.value as? Int8, value != 0 else { return identifier }
            return identifier + String(UnicodeScalar(UInt8(bitPattern: value)))
        }
        return identifier // e.g. "iPhone16,2"
    }

    // MARK: App context (thread-safe)

    private func captureAppContext() -> AppContext {
        let bundle = Bundle.main
        return AppContext(
            bundleID:   bundle.bundleIdentifier ?? "unknown",
            appVersion: bundle.infoDictionary?["CFBundleShortVersionString"] as? String ?? "0.0.0",
            buildNumber: bundle.infoDictionary?["CFBundleVersion"] as? String ?? "0",
            sdkVersion: configuration.sdkVersion,
            appToken:   configuration.appToken,
            launchID:   UUID().uuidString          // unique per process; generated once at capture
        )
    }

    // MARK: Hub writes

    private func writeContexts(device: DeviceContext, app: AppContext) async {
        await contextsHub.setDeviceContext(device)
        await contextsHub.setAppContext(app)
    }

    // MARK: Locale observation

    /// Registers for NSLocale.currentLocaleDidChangeNotification so that a
    /// language change while the app is running is reflected in subsequent snapshots.
    @MainActor
    private func registerLocaleObserver() {
        localeObserver = NotificationCenter.default.addObserver(
            forName: NSLocale.currentLocaleDidChangeNotification,
            object: nil,
            queue: .main   // UIDevice.current requires main thread
        ) { [weak self] _ in
            guard let self else { return }
            Task { @MainActor in
                var updated = DeviceContextAttributor.captureDeviceContext()
                // Re-capture only locale; keep other fields stable.
                await self.contextsHub.setDeviceLocale(updated.locale)
            }
        }
    }
}

// MARK: - SDKConfiguration (extended fields used by DeviceContextAttributor)
// These two properties must be added to SDKConfiguration in 00-shared-types.md:
//
//   public let sdkVersion: String   // Hard-coded SDK semver string, e.g. "2.0.0"
//
// `appToken` is already present in SDKConfiguration.
```

---

### 2.3 UserContextAttributor

Exposes the public-facing user identity API that SDK consumers call via `Luciq.*`. All methods are thin facades over the `ContextsHub` write interface — no local state is maintained. This is the single source of truth for user identity mutation; callers must not write to the hub directly.

```swift
// MARK: - UserContextAttributor

/// The SDK consumer's entry point for user identity management.
/// Methods here are surfaced as `Luciq.setUserID(_:)`, `Luciq.setEmail(_:)`, etc.
/// All mutations are delegated directly to the Contexts Hub; no local state is kept.
public final class UserContextAttributor: ContextAttributor, @unchecked Sendable {

    // MARK: SDKPlugin

    public static let pluginID = "com.sdk.attributor.user"

    // MARK: ContextAttributor

    public let contextsHub: any ContextsHub

    // MARK: Init

    public init(contextsHub: any ContextsHub) {
        self.contextsHub = contextsHub
    }

    // MARK: SDKLifecycleAware

    /// No setup required; user context is persisted and restored by the hub itself.
    public func start() {}

    /// No teardown required; the hub retains in-memory state after stop.
    public func stop() {}

    // MARK: Public User Identity API

    /// Sets or replaces the current user identifier. Pass `nil` to clear (anonymous session).
    ///
    /// Surfaced as `Luciq.setUserID(_:)`.
    public func setUserID(_ userID: String?) async {
        await contextsHub.setUserID(userID)
    }

    /// Sets or replaces the user's email address. Pass `nil` to clear.
    ///
    /// Surfaced as `Luciq.setEmail(_:)`.
    public func setEmail(_ email: String?) async {
        await contextsHub.setEmail(email)
    }

    /// Sets or replaces the user's display name. Pass `nil` to clear.
    ///
    /// Surfaced as `Luciq.setName(_:)`.
    public func setName(_ name: String?) async {
        await contextsHub.setName(name)
    }

    /// Merges `attributes` into the current custom attribute map.
    /// Existing keys are overwritten; keys absent from `attributes` are preserved.
    ///
    /// Surfaced as `Luciq.setCustomAttributes(_:)`.
    public func mergeCustomAttributes(_ attributes: [String: String]) async {
        await contextsHub.mergeCustomAttributes(attributes)
    }

    /// Removes a single custom attribute by key.
    ///
    /// Surfaced as `Luciq.removeCustomAttribute(key:)`.
    public func removeCustomAttribute(key: String) async {
        await contextsHub.removeCustomAttribute(key: key)
    }

    /// Clears all user context fields. Call this on sign-out.
    ///
    /// Surfaced as `Luciq.clearUserContext()`.
    public func clearUserContext() async {
        await contextsHub.clearUserContext()
    }
}
```

---

### 2.4 TagsAttributor

Exposes the public-facing tags API. Tags are arbitrary key-value strings attached to every outgoing event. Like `UserContextAttributor`, this is a pure facade over the `ContextsHub` tags write interface.

```swift
// MARK: - TagsAttributor

/// Manages arbitrary key-value tags attached to all events.
/// Surfaces as `Luciq.setTag(key:value:)`, `Luciq.removeTag(key:)`, etc.
/// All mutations delegate to the Contexts Hub; no local state is maintained.
public final class TagsAttributor: ContextAttributor, @unchecked Sendable {

    // MARK: SDKPlugin

    public static let pluginID = "com.sdk.attributor.tags"

    // MARK: ContextAttributor

    public let contextsHub: any ContextsHub

    // MARK: Init

    public init(contextsHub: any ContextsHub) {
        self.contextsHub = contextsHub
    }

    // MARK: SDKLifecycleAware

    public func start() {}
    public func stop() {}

    // MARK: Public Tags API

    /// Sets or replaces a single tag.
    ///
    /// Surfaced as `Luciq.setTag(key:value:)`.
    public func setTag(key: String, value: String) async {
        await contextsHub.mergeTags([key: value])
    }

    /// Merges a dictionary of tags. Existing keys are overwritten; absent keys are preserved.
    ///
    /// Surfaced as `Luciq.setTags(_:)` (merge semantics).
    public func mergeTags(_ tags: [String: String]) async {
        await contextsHub.mergeTags(tags)
    }

    /// Replaces the entire tag map with `tags`, discarding all prior tags.
    ///
    /// Surfaced as `Luciq.replaceTags(_:)`.
    public func replaceTags(_ tags: [String: String]) async {
        await contextsHub.setTags(tags)
    }

    /// Removes a single tag by key. No-op if the key does not exist.
    ///
    /// Surfaced as `Luciq.removeTag(key:)`.
    public func removeTag(key: String) async {
        await contextsHub.removeTag(key: key)
    }

    /// Removes all tags.
    ///
    /// Surfaced as `Luciq.clearTags()`.
    public func clearTags() async {
        await contextsHub.setTags([:])
    }
}
```

---

### 2.5 FeatureFlagsAttributor

Internal-only. SDK consumers do not set feature flags — flags are sourced exclusively from the backend remote-config endpoint. `FeatureFlagsAttributor` receives the parsed flag map from the network/config layer and writes it to the hub. It may optionally accept individual flag overrides for testing purposes (controlled by an internal escape hatch, not exposed publicly).

```swift
// MARK: - FeatureFlagsAttributor (internal)

/// Bridges backend-provided feature flags into the Contexts Hub.
/// NOT exposed in the public SDK surface; SDK consumers cannot set flags.
/// Called by the remote-config response handler after every successful fetch.
internal final class FeatureFlagsAttributor: ContextAttributor, @unchecked Sendable {

    // MARK: SDKPlugin

    static let pluginID = "com.sdk.attributor.featureflags"

    // MARK: ContextAttributor

    let contextsHub: any ContextsHub

    // MARK: Init

    init(contextsHub: any ContextsHub) {
        self.contextsHub = contextsHub
    }

    // MARK: SDKLifecycleAware

    func start() {}
    func stop() {}

    // MARK: Internal Write API

    /// Replaces the entire feature-flag map with the flags from the most recent
    /// remote-config fetch. Call this from the config response parser.
    func applyRemoteFlags(_ flags: [String: String]) async {
        await contextsHub.setFeatureFlags(flags)
    }

    /// Sets or updates a single flag. Intended for internal test overrides only.
    func overrideFlag(key: String, value: String) async {
        await contextsHub.setFeatureFlag(key: key, value: value)
    }
}
```

---

### 2.6 Additions Required to `ContextsHub` Protocol

`DeviceContextAttributor` needs to update device context post-init (for locale changes). The following two methods must be added to the `ContextsHub` protocol and its concrete actor implementation (defined in `contexts-aggregation.md`):

```swift
// Additions to the ContextsHub protocol (contexts-aggregation.md):

/// Replaces the full device context snapshot. Called once at SDK init by DeviceContextAttributor.
func setDeviceContext(_ context: DeviceContext) async

/// Replaces the app context snapshot. Called once at SDK init by DeviceContextAttributor.
func setAppContext(_ context: AppContext) async

/// Updates the locale field within the stored DeviceContext.
/// Called when NSLocale.currentLocaleDidChangeNotification fires.
func setDeviceLocale(_ locale: String) async
```

> **Note:** In the current `contexts-aggregation.md` spec, `DeviceContext` and `AppContext` are injected into `DefaultContextsHub` at `init` and never mutated. This spec requires promotion of those two fields to mutable actor state (or introduction of the three methods above) to support locale refresh. This is a planned extension of SDK-004 — see Open Questions (§10).

---

## 3. Dependencies

| Dependency                                    | Interface                            | Direction         | Purpose                                                                      |
| --------------------------------------------- | ------------------------------------ | ----------------- | ---------------------------------------------------------------------------- |
| `ContextsHub` (SDK-004)                       | Protocol (`contexts-aggregation.md`) | Outward (write)   | All attributors write into the hub via this protocol                         |
| `SDKPlugin` / `SDKLifecycleAware`             | Protocol (`00-shared-types`)         | Implemented       | Allows the SDK orchestrator to start/stop each attributor                    |
| `SDKConfiguration`                            | Struct (`00-shared-types`)           | Inward (injected) | Supplies `appToken` and `sdkVersion` to `DeviceContextAttributor`            |
| `DeviceContext`                               | Value type (`00-shared-types`)       | Produced          | Constructed by `DeviceContextAttributor`; written to hub                     |
| `AppContext`                                  | Value type (`00-shared-types`)       | Produced          | Constructed by `DeviceContextAttributor`; written to hub                     |
| `UserContext` fields                          | Primitives                           | Produced          | Provided by caller; written to hub by `UserContextAttributor`                |
| Tags                                          | `[String: String]`                   | Produced          | Provided by caller; written to hub by `TagsAttributor`                       |
| Feature flags                                 | `[String: String]`                   | Produced          | Received from remote-config parser; written by `FeatureFlagsAttributor`      |
| `UIDevice`                                    | UIKit (main-thread)                  | Inward (read)     | Model identifier, OS name/version                                            |
| `UIWindowScene`                               | UIKit (main-thread, iOS 16+)         | Inward (read)     | Screen dimensions and scale                                                  |
| `UIScreen.main`                               | UIKit (main-thread, iOS 13–15)       | Inward (read)     | Screen dimensions fallback on pre-iOS-16                                     |
| `ProcessInfo.processInfo`                     | Foundation (thread-safe)             | Inward (read)     | Process-level info (currently unused; reserved for future OS build metadata) |
| `Bundle.main`                                 | Foundation (thread-safe)             | Inward (read)     | `CFBundleShortVersionString`, `CFBundleVersion`, `bundleIdentifier`          |
| `NSLocale.currentLocaleDidChangeNotification` | Foundation                           | Inward (observed) | Triggers locale refresh in `DeviceContextAttributor`                         |
| `utsname` / `uname(2)`                        | Darwin / Foundation                  | Inward (read)     | Machine identifier string (e.g. "iPhone16,2")                                |

---

## 4. Data Flow

### 4.1 DeviceContextAttributor — SDK init

1. The SDK orchestrator calls `DeviceContextAttributor.start()` during SDK initialisation.
2. `start()` dispatches a `Task { @MainActor in ... }` to guarantee the main-thread requirement for `UIDevice.current` and `UIWindowScene`.
3. On the main thread: `captureDeviceContext()` reads `UIDevice.current.systemName`, `UIDevice.current.systemVersion`, `screenBounds()` (via `UIWindowScene` on iOS 16+, or `UIScreen.main` on iOS 13–15), `screenScale()`, `Locale.current.identifier`, and `resolveModelIdentifier()` (via `uname(2)`, which is thread-safe but called from main thread for simplicity).
4. Still on the main thread: `captureAppContext()` reads `Bundle.main` dictionary keys — this is thread-safe but called in the same block for code locality.
5. `await contextsHub.setDeviceContext(device)` and `await contextsHub.setAppContext(app)` write the captured values into the hub actor.
6. `registerLocaleObserver()` installs a `NotificationCenter` observer on the main queue. When `NSLocale.currentLocaleDidChangeNotification` fires, it re-captures `Locale.current.identifier` on the main thread and calls `await contextsHub.setDeviceLocale(newLocale)`.

### 4.2 UserContextAttributor — user sign-in

1. The host app calls `Luciq.setUserID("usr_abc123")`.
2. The `Luciq` facade forwards the call to `UserContextAttributor.setUserID("usr_abc123")`.
3. `UserContextAttributor` calls `await contextsHub.setUserID("usr_abc123")`.
4. The hub actor serialises the write, updates its internal `UserContext`, and persists it to Keychain (per SDK-004 §8).
5. The next `contextsHub.snapshot()` call (by the Client) will include `userID: "usr_abc123"` in `ContextSnapshot.userContext`.

### 4.3 TagsAttributor — tag added at runtime

1. The host app calls `Luciq.setTag(key: "plan", value: "enterprise")`.
2. `Luciq` forwards to `TagsAttributor.setTag(key: "plan", value: "enterprise")`.
3. `TagsAttributor` calls `await contextsHub.mergeTags(["plan": "enterprise"])`.
4. The hub actor merges the tag into its in-memory tag dictionary (existing keys overwritten; others preserved).
5. All subsequent `snapshot()` calls include `"plan": "enterprise"` in `ContextSnapshot.tags`.

### 4.4 FeatureFlagsAttributor — remote-config fetch completes

1. The remote-config client receives a successful HTTP response and parses the response body into `[String: String]`.
2. The config client calls `await featureFlagsAttributor.applyRemoteFlags(parsedFlags)`.
3. `FeatureFlagsAttributor` calls `await contextsHub.setFeatureFlags(parsedFlags)`, replacing the entire flag map.
4. The next `snapshot()` reflects the updated flags.

---

## 5. Error Handling

| Failure | Behavior | Recoverable? |
|---|---|---|
| `UIDevice.current` / `UIWindowScene` unavailable at SDK init (e.g. SDK initialised before first scene connection) | `start()` task runs on `@MainActor`; if the scene is not yet connected, `screenBounds()` falls back to `UIScreen.main.bounds`. If neither is accessible (e.g. in a test process with no UIKit), default `CGSize.zero` is used and the context is written with `screenWidth: 0`, `screenHeight: 0`. | Yes — screen fields are non-critical; no crash |
| `Bundle.main` missing `CFBundleShortVersionString` or `CFBundleVersion` (e.g. unit test bundle) | `captureAppContext()` substitutes `"0.0.0"` / `"0"` as sentinel defaults. The hub write still succeeds. | Yes — sentinel values are safe |
| `uname(2)` returns an error or empty string | `resolveModelIdentifier()` returns an empty `String`, which `DeviceContext.model` stores as `""`. The hub write still succeeds. | Yes — model string is informational |
| Locale notification fires after `stop()` | Observer is removed in `stop()`; notification handler is never called. In-flight `Task` blocks that already started before `stop()` will complete normally — the hub write is idempotent. | Yes |
| `contextsHub.set*` write fails (e.g. hub actor deinited) | The `await` will never return a throw from the current `ContextsHub` protocol (writes are fire-and-forget from the attributor's perspective). If the hub is deallocated, the actor reference becomes nil at the call site; Swift's ARC guarantees the reference remains valid as long as the attributor holds it. | Yes — attributor retains the hub via `let contextsHub` |
| Remote-config fetch fails; no flags delivered to `FeatureFlagsAttributor` | The hub retains the previous flag map (or an empty map on first launch). No write occurs; snapshot flags are stale but non-nil. | Yes — stale flags are preferable to a crash |
| SDK consumer calls `setUserID` or `setTag` before SDK `start()` | The `contextsHub` reference is valid at construction time (injected at init, before `start()`). Writes succeed. Order relative to `DeviceContextAttributor.start()` is irrelevant because the hub is an actor that serialises all writes. | Yes |

---

## 6. Threading & Concurrency

- **`DeviceContextAttributor.start()`** spawns a `Task { @MainActor in ... }`. This is the only point where UIKit APIs are accessed. The main-thread hop is explicit, documented in code comments, and not avoidable because `UIDevice.current` and `UIScreen` APIs require the main thread.
- **`DeviceContextAttributor.captureAppContext()`** reads `Bundle.main` which is documented as thread-safe in Apple's documentation. It is called inside the main-thread task for code locality, not out of threading necessity.
- **`UserContextAttributor` and `TagsAttributor`** are fully async-safe. All their public methods are `async` and delegate directly to the hub actor. Callers may invoke them from any Swift concurrency context.
- **`FeatureFlagsAttributor`** is `internal`. Its `applyRemoteFlags(_:)` method is `async` and safe to call from any concurrency context.
- **Locale observer** is registered on `OperationQueue.main` (`queue: .main` in `addObserver(forName:object:queue:using:)`). The notification handler dispatches a new `Task { @MainActor in ... }` to re-read `Locale.current` on the main thread before writing to the hub.
- **No attributor holds mutable state** beyond the `localeObserver` token in `DeviceContextAttributor` (which is only accessed from the main thread via the observer lifecycle). No locking is needed in `UserContextAttributor`, `TagsAttributor`, or `FeatureFlagsAttributor`.
- **`@unchecked Sendable`** is declared on concrete classes because `NSObjectProtocol` (the `localeObserver` token in `DeviceContextAttributor`) is not `Sendable`. The implementation guarantees safety by confining `localeObserver` mutation to the main thread.

---

## 7. Performance Constraints

| Metric | Budget |
|---|---|
| `DeviceContextAttributor.start()` total wall time (main thread + hub write) | < 10 ms; `uname(2)` is a syscall (~1 µs); `UIDevice` and `Bundle` reads are in-memory; the hub write is an actor hop |
| `UserContextAttributor.setUserID(_:)` end-to-end (caller to hub write) | < 5 ms (p99); dominated by hub actor scheduling and Keychain write (SDK-004 §7) |
| `TagsAttributor.setTag(key:value:)` end-to-end | < 2 ms (p99); no persistence; hub actor dictionary merge |
| `TagsAttributor.clearTags()` | < 2 ms (p99); single hub actor assignment |
| `FeatureFlagsAttributor.applyRemoteFlags(_:)` (up to 500 flags) | < 2 ms in-actor assignment; dominated by hub actor scheduling |
| Locale notification handler (re-capture + hub write) | < 5 ms; locale read is in-memory; hub write is an actor hop |
| Memory footprint of all four attributors combined | < 4 KB; attributors hold no data — only references to the hub and the locale observer token |

---

## 8. Platform-Specific Notes

**`UIDevice.current` main-thread requirement:**
Apple's UIKit documentation states that `UIDevice.current` must be accessed on the main thread. This is enforced in `DeviceContextAttributor` by spawning a `Task { @MainActor in ... }` in `start()`. Any refactor that moves device capture off the main thread must be accompanied by `MainActor.run { ... }` at the specific property accesses, not at the call site.

**`UIScreen.main` deprecation (iOS 16+):**
`UIScreen.main` was deprecated in iOS 16.0 (Xcode 14). The replacement is `UIWindowScene.screen`. `DeviceContextAttributor.screenBounds()` uses an `#available(iOS 16.0, *)` check: on iOS 16+ it enumerates `UIApplication.shared.connectedScenes` for the first `UIWindowScene`, preferring one in the `.foregroundActive` state. On iOS 13–15 it falls back to `UIScreen.main`. Both paths are called on the main thread.

**Dynamic Island / notch handling:**
`UIWindowScene.screen.bounds` returns the full logical screen bounds in points, inclusive of the safe area. The `DeviceContext` fields `screenWidth` and `screenHeight` store these full bounds — they are not adjusted for the safe area insets or the Dynamic Island. Consumers (e.g. the session replay module) must apply `safeAreaInsets` from the key window when layout-relevant measurements are needed.

**Machine identifier string (`uname`):**
`uname(2)` returns the raw device identifier string, e.g. `"iPhone16,2"`. This is a machine-readable identifier, not a human-readable marketing name (e.g. "iPhone 15 Pro Max"). The current spec stores the raw identifier. See Open Questions (§10) for the resolution decision on human-readable mapping.

**Locale change mid-session:**
`NSLocale.currentLocaleDidChangeNotification` fires when the user changes the system language or region in Settings while the app is running (on iOS 13+, apps are not relaunched on language change by default — they receive this notification instead). The observer in `DeviceContextAttributor` updates only the `locale` field via `contextsHub.setDeviceLocale(_:)`; all other device fields remain as captured at init.

**`Bundle.main` in test targets:**
In XCTest targets, `Bundle.main` is the test runner bundle. `CFBundleShortVersionString` is often absent, causing `captureAppContext()` to use the sentinel value `"0.0.0"`. This is expected and does not affect production behaviour.

**`ProcessInfo.processInfo`:**
Currently unused by `DeviceContextAttributor` beyond being listed in the architecture task description. Reserved for future inclusion of process environment metadata (e.g. `NSArgumentDomain`, simulator detection via `SIMULATOR_DEVICE_NAME`). Simulator detection (`ProcessInfo.processInfo.environment["SIMULATOR_DEVICE_NAME"] != nil`) should be used in tests to gate UIKit-dependent code paths.

---

## 9. Testing Contract

**Mockable boundaries:**
- `ContextsHub` protocol — inject a `MockContextsHub` to verify that each attributor calls the correct hub methods with the correct arguments, without touching persistence or in-memory hub state.
- `SDKConfiguration` — pass a test-fixture configuration with known `appToken` and `sdkVersion` values.
- `UIWindowScene` / `UIScreen` — cannot be mocked directly; use a test helper that runs attributor setup on the main thread (via `XCTestExpectation` + `DispatchQueue.main.async` or `MainActor.run`) and accept that screen dimensions in test environments will reflect the simulator screen or default to zero.

**Key test scenarios:**

| # | Scenario | Expected |
|---|---|---|
| 1 | `DeviceContextAttributor.start()` called in a test environment | `MockContextsHub.setDeviceContext(_:)` and `setAppContext(_:)` are each called exactly once; `DeviceContext.manufacturer == "Apple"`; `AppContext.appToken` matches the injected configuration value |
| 2 | `DeviceContextAttributor.start()` called when no `UIWindowScene` is available (iOS 16+ simulator with no scene connected) | Falls back to `UIScreen.main.bounds`; no crash; hub write still occurs |
| 3 | `NSLocale.currentLocaleDidChangeNotification` posted after `start()` | `MockContextsHub.setDeviceLocale(_:)` is called once with the current locale identifier |
| 4 | `NSLocale.currentLocaleDidChangeNotification` posted after `stop()` | `MockContextsHub.setDeviceLocale(_:)` is NOT called (observer removed in `stop()`) |
| 5 | `UserContextAttributor.setUserID("u1")` | `MockContextsHub.setUserID("u1")` called exactly once |
| 6 | `UserContextAttributor.clearUserContext()` | `MockContextsHub.clearUserContext()` called exactly once; no other hub methods called |
| 7 | `UserContextAttributor.mergeCustomAttributes(["k": "v"])` | `MockContextsHub.mergeCustomAttributes(["k": "v"])` called exactly once |
| 8 | `TagsAttributor.setTag(key: "env", value: "prod")` | `MockContextsHub.mergeTags(["env": "prod"])` called exactly once |
| 9 | `TagsAttributor.replaceTags(["a": "1"])` | `MockContextsHub.setTags(["a": "1"])` called exactly once |
| 10 | `TagsAttributor.clearTags()` | `MockContextsHub.setTags([:])` called exactly once |
| 11 | `TagsAttributor.removeTag(key: "env")` | `MockContextsHub.removeTag(key: "env")` called exactly once |
| 12 | `FeatureFlagsAttributor.applyRemoteFlags(["ff_a": "true"])` | `MockContextsHub.setFeatureFlags(["ff_a": "true"])` called exactly once |
| 13 | `FeatureFlagsAttributor.overrideFlag(key: "ff_b", value: "false")` | `MockContextsHub.setFeatureFlag(key: "ff_b", value: "false")` called exactly once |
| 14 | `UserContextAttributor.setUserID` called before `start()` | Call succeeds; hub write occurs; no crash; attributors do not guard on `isStarted` |
| 15 | 50 concurrent `TagsAttributor.setTag` calls via `TaskGroup` | All 50 `mergeTags` calls reach the hub mock; no data races (Swift actor serialises); all calls complete without suspension ordering failures |
| 16 | `DeviceContextAttributor` `stop()` then `start()` | Second `start()` produces a second pair of `setDeviceContext` / `setAppContext` hub writes; a new locale observer is registered; no double-observer leak (first observer removed in `stop()`) |
| 17 | `Bundle.main` missing `CFBundleShortVersionString` (test bundle) | `AppContext.appVersion == "0.0.0"`; no crash; hub write completes |

---

## 10. Open Questions

- [ ] **Human-readable device model mapping:** Should `DeviceContext.model` store the raw machine identifier (e.g. `"iPhone16,2"`) or a human-readable marketing name (e.g. `"iPhone 15 Pro Max"`)? A static lookup table ships with the SDK (maintained manually or generated from the IORegistry list). The raw identifier is compact and unambiguous; the human-readable name is more useful for dashboard display but becomes stale when new devices ship. **Decision needed before T15 implementation.**
- [ ] **`ContextsHub` protocol extension for device/app context mutation:** The current `ContextsHub` protocol (SDK-004) treats `DeviceContext` and `AppContext` as constructor-injected immutable values. Supporting locale refresh requires adding `setDeviceContext(_:)`, `setAppContext(_:)`, and `setDeviceLocale(_:)` to the protocol. This is a breaking change to SDK-004 — the teams must agree on the extension before implementation begins.
- [ ] **`UIDevice.current` in async context:** Swift 6 strict concurrency will emit a warning (or error with `-strict-concurrency=complete`) when `UIDevice.current` is accessed outside of `@MainActor`. The current `Task { @MainActor in ... }` approach handles this, but the team should audit whether UIKit imports in `DeviceContextAttributor.swift` trigger the warning in the SDK's own module, and whether a `@preconcurrency import UIKit` annotation is needed.
- [ ] **Locale change mid-session — snapshot consistency:** When a locale change fires, the hub's `DeviceContext.locale` is updated asynchronously. Events that were already serialised before the notification hub write are tagged with the old locale; events after are tagged with the new locale. Is split-locale session data acceptable, or should the locale be captured per-event rather than stored in the hub? This has implications for the `ContextSnapshot` design.
- [ ] **Feature flag bootstrap before first remote-config response:** On first launch (or when the network is unavailable), `FeatureFlagsAttributor.applyRemoteFlags(_:)` is never called. The hub's feature-flag map is empty. Events emitted before the first successful config fetch carry no feature flags. Should the last-known flag set be persisted to `UserDefaults` (similar to `UserContext`) and used as a bootstrap value? If so, the persistence contract needs to be added to SDK-004.
- [ ] **`TagsAttributor.clearTags()` uses `setTags([:])`:** This results in a full replacement of the tag map with an empty dictionary. If another caller concurrently merges tags between `clearTags()` submitting to the actor and the actor processing it, those tags are preserved (actor serialises). This is the correct semantic, but it should be explicitly documented and tested with a sequenced scenario.
- [ ] **`Luciq` facade ownership:** The spec assumes a top-level `Luciq` facade class/enum that forwards calls to `UserContextAttributor` and `TagsAttributor`. The design of this facade (singleton vs. dependency-injected, thread safety, nil-safety before SDK init) is not specified here and requires a separate spec or an addition to the SDK entry-point spec.
- [ ] **`@unchecked Sendable` on concrete attributor classes:** `NSObjectProtocol` (the `localeObserver` token) is not `Sendable`, necessitating `@unchecked Sendable`. When the SDK adopts Swift 6 strict concurrency, this should be revisited: either wrap the observer token in a `MainActor`-isolated property, or isolate `DeviceContextAttributor` to `@MainActor` entirely and remove the `@unchecked` annotation.
- [ ] **`DeviceContextAttributor` restart semantics:** If `stop()` is called and then `start()` is called again (e.g. SDK is disabled and re-enabled at runtime), a second pair of `setDeviceContext` / `setAppContext` writes occurs. The hub will simply overwrite with identical values (AppContext includes a `launchID` that is regenerated on each `captureAppContext()` call — should `launchID` be stable across stop/start cycles within the same process?).
- [ ] **Screen dimension capture timing (scene not yet connected):** If `DeviceContextAttributor.start()` is called during `application(_:willFinishLaunchingWithOptions:)`, before the first `UIWindowScene` is connected, the `connectedScenes` set may be empty on iOS 16+. The fallback to `UIScreen.main.bounds` handles this, but the team should confirm whether this fallback is acceptable or whether `start()` should be deferred until after the first scene connection (e.g. observing `UIScene.didActivateNotification` before writing device context).

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial draft from architecture docs |
