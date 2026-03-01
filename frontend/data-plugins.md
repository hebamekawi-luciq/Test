# Module Spec: Data Plugins

> **Spec ID:** SDK-002
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** Data Collection layer — T7 (User Tracking), T8 (Replay v2), T9 (Network Spans — log side), T10 (Console Logs), T11 (Luciq Logs), T12 (User Events), T13 (Session Profiler)

---

## 1. Responsibility

**Does:** Defines a family of log-producing plugins that each subscribe to a specific interceptor stream, transform raw intercepted events into structured `LogEntry` values, and write those entries to the `Datahub` via `await datahub.append(entry)`. Each plugin is independently enabled or disabled via a backend feature flag or a user-facing SDK configuration key.

**Does not:** Submit `SDKEvent` payloads to the Client, communicate with the Transport layer, hold any knowledge of session lifecycle or report construction, or expose telemetry spans — those concerns belong to the reporter plugin family and the APM layer respectively.

---

## 2. Public Interface

### 2.1 Shared `DataPlugin` Protocol

All data plugins conform to this protocol. It extends `SDKPlugin` (which extends `SDKLifecycleAware`) and adds the injected `Datahub` reference.

```swift
import Foundation

// MARK: - DataPlugin

/// Base protocol adopted by every log-producing plugin in the SDK.
/// Conformers subscribe to an interceptor stream during `start()`,
/// transform events to `LogEntry`, and write them to the injected `datahub`.
/// They are pure producers — they never query the Datahub or touch the Client.
public protocol DataPlugin: SDKPlugin {

    /// Unique identifier used for discovery and dependency injection.
    /// Convention: reverse-DNS style, e.g. "io.luciq.sdk.plugin.consoleLogs"
    static var pluginID: String { get }

    /// The Datahub instance this plugin writes to. Injected at construction time.
    /// Stored as `any Datahub` to allow mock substitution in tests.
    var datahub: any Datahub { get }

    /// Called by the SDK lifecycle manager to activate this plugin.
    /// Plugins should register interceptor subscriptions and begin producing entries.
    func start()

    /// Called by the SDK lifecycle manager to deactivate this plugin.
    /// Plugins must deregister all subscriptions and release held resources.
    func stop()
}
```

### 2.2 `ConsoleLogsPlugin` (T10)

Subscribes to the console log interceptor stream and emits `LogEntry` with `tag = "console"`.

```swift
// MARK: - ConsoleLogsPlugin

/// Configuration for ConsoleLogsPlugin.
public struct ConsoleLogsPluginConfiguration: Sendable {

    /// Only console log events at or above this level are forwarded to the Datahub.
    /// Defaults to `.verbose` so all output is captured.
    public var minimumLevel: LogLevel

    /// Maximum number of characters captured per log line before truncation.
    /// Defaults to 2048. Set to 0 for unlimited (caution: memory impact).
    public var maxBodyLength: Int

    public init(
        minimumLevel: LogLevel = .verbose,
        maxBodyLength: Int = 2048
    ) {
        self.minimumLevel = minimumLevel
        self.maxBodyLength = maxBodyLength
    }
}

/// Subscribes to the console log interceptor, transforms raw log lines into
/// `LogEntry` values tagged "console", and appends them to the Datahub.
///
/// Implementation note: capturing arbitrary console output on iOS is a hard problem.
/// `os_log` / `OSLog` does not expose a public subscription API; `stderr` / `stdout`
/// redirection via `dup2` is the most realistic mechanism but has significant caveats
/// (see Open Questions). This plugin's interceptor dependency is defined as a protocol
/// to allow alternative implementations (e.g. a shim-based logger).
public final class ConsoleLogsPlugin: DataPlugin {

    public static let pluginID = "io.luciq.sdk.plugin.consoleLogs"

    public let datahub: any Datahub
    private let configuration: ConsoleLogsPluginConfiguration
    private let interceptor: any ConsoleInterceptor
    private var isRunning = false

    public init(
        datahub: any Datahub,
        interceptor: any ConsoleInterceptor,
        configuration: ConsoleLogsPluginConfiguration = ConsoleLogsPluginConfiguration()
    ) {
        self.datahub = datahub
        self.interceptor = interceptor
        self.configuration = configuration
    }

    public func start() {
        guard !isRunning else { return }
        isRunning = true
        interceptor.subscribe { [weak self] rawLine, level in
            guard let self else { return }
            self.handleLine(rawLine, level: level)
        }
    }

    public func stop() {
        guard isRunning else { return }
        isRunning = false
        interceptor.unsubscribe()
    }

    // MARK: Private

    private func handleLine(_ rawLine: String, level: LogLevel) {
        guard level >= configuration.minimumLevel else { return }

        let body: String
        if configuration.maxBodyLength > 0, rawLine.count > configuration.maxBodyLength {
            body = String(rawLine.prefix(configuration.maxBodyLength)) + "… [truncated]"
        } else {
            body = rawLine
        }

        let entry = LogEntry(
            id: UUID(),
            timestamp: currentTimeNanos(),
            level: level,
            tag: "console",
            body: body,
            attributes: [:],
            traceID: nil,
            spanID: nil
        )

        Task { await datahub.append(entry) }
    }
}

// MARK: - ConsoleInterceptor (seam)

/// Abstraction over the platform mechanism used to capture console output.
/// The concrete implementation is intentionally excluded from this spec until
/// the implementation strategy is resolved (see Open Questions).
public protocol ConsoleInterceptor: AnyObject {
    typealias Handler = (String, LogLevel) -> Void
    func subscribe(handler: @escaping Handler)
    func unsubscribe()
}
```

### 2.3 `NetworkLogsPlugin` (T9 — log representation)

Subscribes to the network interceptor and emits `LogEntry` with `tag = "network"`. This is the debuggability log view of network activity — it is distinct from the APM network span produced by the network span reporter.

```swift
// MARK: - NetworkLogsPlugin

/// Controls which network request/response data is included in log entries.
public struct NetworkLogsPluginConfiguration: Sendable {

    /// Header fields whose values are replaced with `"[REDACTED]"` before logging.
    /// Comparison is case-insensitive. Defaults to common sensitive headers.
    public var redactedHeaderFields: Set<String>

    /// When true, a snippet of the request body is captured (up to `maxBodySnippetBytes`).
    /// Off by default — body content is privacy-sensitive.
    public var captureRequestBody: Bool

    /// When true, a snippet of the response body is captured (up to `maxBodySnippetBytes`).
    /// Off by default.
    public var captureResponseBody: Bool

    /// Maximum bytes of request/response body captured. Excess is truncated.
    /// Only relevant when the corresponding capture flag is enabled.
    public var maxBodySnippetBytes: Int

    /// Only network events whose response status code is at or above this threshold
    /// are emitted as `warn` or `error` level. Successful requests use `.info`.
    public var errorStatusCodeThreshold: Int

    public init(
        redactedHeaderFields: Set<String> = [
            "authorization",
            "cookie",
            "set-cookie",
            "x-api-key",
            "x-auth-token",
            "proxy-authorization"
        ],
        captureRequestBody: Bool = false,
        captureResponseBody: Bool = false,
        maxBodySnippetBytes: Int = 1024,
        errorStatusCodeThreshold: Int = 400
    ) {
        self.redactedHeaderFields = Set(redactedHeaderFields.map { $0.lowercased() })
        self.captureRequestBody = captureRequestBody
        self.captureResponseBody = captureResponseBody
        self.maxBodySnippetBytes = maxBodySnippetBytes
        self.errorStatusCodeThreshold = errorStatusCodeThreshold
    }
}

/// Subscribes to the network interceptor, transforms raw network events into
/// `LogEntry` values tagged "network", and appends them to the Datahub.
/// This is the log-layer view of network activity (for debuggability in reports),
/// not the APM span representation.
public final class NetworkLogsPlugin: DataPlugin {

    public static let pluginID = "io.luciq.sdk.plugin.networkLogs"

    public let datahub: any Datahub
    private let configuration: NetworkLogsPluginConfiguration
    private let interceptor: any NetworkInterceptor
    private var isRunning = false

    public init(
        datahub: any Datahub,
        interceptor: any NetworkInterceptor,
        configuration: NetworkLogsPluginConfiguration = NetworkLogsPluginConfiguration()
    ) {
        self.datahub = datahub
        self.interceptor = interceptor
        self.configuration = configuration
    }

    public func start() {
        guard !isRunning else { return }
        isRunning = true
        interceptor.subscribe { [weak self] event in
            guard let self else { return }
            self.handleNetworkEvent(event)
        }
    }

    public func stop() {
        guard isRunning else { return }
        isRunning = false
        interceptor.unsubscribe()
    }

    // MARK: Private

    private func handleNetworkEvent(_ event: NetworkInterceptorEvent) {
        let statusCode = event.responseStatusCode ?? 0
        let level: LogLevel = statusCode >= configuration.errorStatusCodeThreshold ? .error
                            : statusCode >= 300 ? .warn
                            : .info

        var body = "\(event.method) \(event.url)"
        if let statusCode = event.responseStatusCode {
            body += " → \(statusCode)"
        }
        if let duration = event.durationMillis {
            body += " (\(duration) ms)"
        }

        var attributes: [String: AttributeValue] = [
            "net.method": .string(event.method),
            "net.url": .string(event.url),
        ]

        if let statusCode = event.responseStatusCode {
            attributes["net.status_code"] = .int(statusCode)
        }
        if let duration = event.durationMillis {
            attributes["net.duration_ms"] = .double(duration)
        }

        // Redact and attach request headers
        for (key, value) in event.requestHeaders {
            let lowerKey = key.lowercased()
            let safeValue = configuration.redactedHeaderFields.contains(lowerKey)
                ? "[REDACTED]"
                : value
            attributes["net.req.header.\(lowerKey)"] = .string(safeValue)
        }

        // Optionally capture body snippets
        if configuration.captureRequestBody, let reqBody = event.requestBodySnippet {
            let snippet = reqBody.count > configuration.maxBodySnippetBytes
                ? String(reqBody.prefix(configuration.maxBodySnippetBytes)) + "…"
                : reqBody
            attributes["net.req.body_snippet"] = .string(snippet)
        }
        if configuration.captureResponseBody, let resBody = event.responseBodySnippet {
            let snippet = resBody.count > configuration.maxBodySnippetBytes
                ? String(resBody.prefix(configuration.maxBodySnippetBytes)) + "…"
                : resBody
            attributes["net.res.body_snippet"] = .string(snippet)
        }

        let entry = LogEntry(
            id: UUID(),
            timestamp: event.startTimeNanos,
            level: level,
            tag: "network",
            body: body,
            attributes: attributes,
            traceID: event.traceID,
            spanID: event.spanID
        )

        Task { await datahub.append(entry) }
    }
}

// MARK: - NetworkInterceptor (seam)

/// Raw network event produced by the network interceptor layer.
public struct NetworkInterceptorEvent: Sendable {
    public let url: String
    public let method: String                        // "GET", "POST", etc.
    public let startTimeNanos: UInt64
    public let durationMillis: Double?               // nil if request is still in-flight
    public let requestHeaders: [String: String]
    public let responseStatusCode: Int?              // nil if no response received
    public let requestBodySnippet: String?           // pre-truncated by interceptor layer
    public let responseBodySnippet: String?          // pre-truncated by interceptor layer
    public let traceID: TraceID?                     // set if APM is also active
    public let spanID: SpanID?
}

/// Abstraction over the URL loading interception mechanism (URLProtocol subclass or
/// URLSession delegate swizzle). The concrete implementation is owned by the
/// network interceptor module, not this plugin.
public protocol NetworkInterceptor: AnyObject {
    typealias Handler = (NetworkInterceptorEvent) -> Void
    func subscribe(handler: @escaping Handler)
    func unsubscribe()
}
```

### 2.4 `UserStepsPlugin` (T7, T12)

Subscribes to touch and app lifecycle interceptors, detects user interactions and navigation events, and emits `LogEntry` with `tag = "user-step"`.

```swift
// MARK: - UserStepsPlugin

public struct UserStepsPluginConfiguration: Sendable {

    /// Resolves the current visible screen name for log entries.
    /// The default resolver inspects `UIApplication.shared.keyWindow?.rootViewController`
    /// and walks the hierarchy. For SwiftUI apps this is unreliable — see Open Questions.
    public var screenNameResolver: ScreenNameResolver

    /// When true, swipe gestures are recorded in addition to taps.
    public var captureSwipes: Bool

    public init(
        screenNameResolver: ScreenNameResolver = DefaultScreenNameResolver(),
        captureSwipes: Bool = true
    ) {
        self.screenNameResolver = screenNameResolver
        self.captureSwipes = captureSwipes
    }
}

/// Strategy for resolving a human-readable screen name at the time of an interaction.
public protocol ScreenNameResolver: Sendable {
    func currentScreenName() -> String?
}

/// Default implementation: walks the UIViewController hierarchy to find the top-most
/// presented controller and returns its class name. SwiftUI hosting controllers
/// return a generic name; see Open Questions for limitations.
public final class DefaultScreenNameResolver: ScreenNameResolver {
    public init() {}

    public func currentScreenName() -> String? {
        guard let rootViewController = UIApplication.shared
            .connectedScenes
            .compactMap({ $0 as? UIWindowScene })
            .flatMap({ $0.windows })
            .first(where: { $0.isKeyWindow })?
            .rootViewController
        else { return nil }

        return topmostViewController(from: rootViewController).map {
            String(describing: type(of: $0))
        }
    }

    private func topmostViewController(from vc: UIViewController) -> UIViewController? {
        if let presented = vc.presentedViewController {
            return topmostViewController(from: presented)
        }
        if let nav = vc as? UINavigationController {
            return nav.topViewController.flatMap { topmostViewController(from: $0) } ?? nav
        }
        if let tab = vc as? UITabBarController {
            return tab.selectedViewController.flatMap { topmostViewController(from: $0) } ?? tab
        }
        return vc
    }
}

/// Records user interaction events (taps, swipes, navigation changes) as
/// `LogEntry` values tagged "user-step" and appends them to the Datahub.
public final class UserStepsPlugin: DataPlugin {

    public static let pluginID = "io.luciq.sdk.plugin.userSteps"

    public let datahub: any Datahub
    private let configuration: UserStepsPluginConfiguration
    private let touchInterceptor: any TouchInterceptor
    private let lifecycleInterceptor: any AppLifecycleInterceptor
    private var isRunning = false

    public init(
        datahub: any Datahub,
        touchInterceptor: any TouchInterceptor,
        lifecycleInterceptor: any AppLifecycleInterceptor,
        configuration: UserStepsPluginConfiguration = UserStepsPluginConfiguration()
    ) {
        self.datahub = datahub
        self.touchInterceptor = touchInterceptor
        self.lifecycleInterceptor = lifecycleInterceptor
        self.configuration = configuration
    }

    public func start() {
        guard !isRunning else { return }
        isRunning = true
        touchInterceptor.subscribe { [weak self] event in
            self?.handleTouchEvent(event)
        }
        lifecycleInterceptor.subscribe { [weak self] event in
            self?.handleLifecycleEvent(event)
        }
    }

    public func stop() {
        guard isRunning else { return }
        isRunning = false
        touchInterceptor.unsubscribe()
        lifecycleInterceptor.unsubscribe()
    }

    // MARK: Private

    private func handleTouchEvent(_ event: TouchInterceptorEvent) {
        guard event.kind == .tap || (event.kind == .swipe && configuration.captureSwipes) else {
            return
        }

        var body = "\(event.kind.rawValue)"
        if let target = event.targetDescription {
            body += " on \(target)"
        }

        var attributes: [String: AttributeValue] = [
            "ui.interaction": .string(event.kind.rawValue),
            "ui.x": .double(Double(event.locationX)),
            "ui.y": .double(Double(event.locationY)),
        ]
        if let screen = configuration.screenNameResolver.currentScreenName() {
            attributes["ui.screen"] = .string(screen)
        }
        if let target = event.targetDescription {
            attributes["ui.target"] = .string(target)
        }

        emitEntry(level: .info, body: body, attributes: attributes, timestamp: event.timestamp)
    }

    private func handleLifecycleEvent(_ event: AppLifecycleEvent) {
        var attributes: [String: AttributeValue] = [
            "lifecycle.event": .string(event.kind.rawValue)
        ]
        if let screen = configuration.screenNameResolver.currentScreenName() {
            attributes["ui.screen"] = .string(screen)
        }
        emitEntry(
            level: .info,
            body: "App lifecycle: \(event.kind.rawValue)",
            attributes: attributes,
            timestamp: event.timestamp
        )
    }

    private func emitEntry(
        level: LogLevel,
        body: String,
        attributes: [String: AttributeValue],
        timestamp: UInt64
    ) {
        let entry = LogEntry(
            id: UUID(),
            timestamp: timestamp,
            level: level,
            tag: "user-step",
            body: body,
            attributes: attributes,
            traceID: nil,
            spanID: nil
        )
        Task { await datahub.append(entry) }
    }
}

// MARK: - Touch / Lifecycle Interceptor Seams

public enum TouchEventKind: String, Sendable {
    case tap   = "tap"
    case swipe = "swipe"
}

public struct TouchInterceptorEvent: Sendable {
    public let kind: TouchEventKind
    public let locationX: Float
    public let locationY: Float
    public let targetDescription: String?   // e.g. "UIButton: 'Submit'"
    public let timestamp: UInt64
}

public enum AppLifecycleEventKind: String, Sendable {
    case foreground         = "foreground"
    case background         = "background"
    case screenAppeared     = "screen_appeared"
    case screenDisappeared  = "screen_disappeared"
}

public struct AppLifecycleEvent: Sendable {
    public let kind: AppLifecycleEventKind
    public let timestamp: UInt64
}

public protocol TouchInterceptor: AnyObject {
    typealias Handler = (TouchInterceptorEvent) -> Void
    func subscribe(handler: @escaping Handler)
    func unsubscribe()
}

public protocol AppLifecycleInterceptor: AnyObject {
    typealias Handler = (AppLifecycleEvent) -> Void
    func subscribe(handler: @escaping Handler)
    func unsubscribe()
}
```

### 2.5 `ReproStepsPlugin` (T8)

Extends the user-step model with screenshot thumbnails. Emits `LogEntry` with `tag = "repro-step"` and an `AttachmentRef` pointing to the captured screenshot. Intended for session replay / bug report repro flows.

```swift
// MARK: - ReproStepsPlugin

public struct ReproStepsPluginConfiguration: Sendable {

    /// How often a screenshot thumbnail is captured, in seconds.
    /// Between screenshots, interaction events are still recorded (without an image).
    /// Defaults to 2.0 seconds. Set to 0 to capture on every interaction (expensive).
    public var screenshotIntervalSeconds: TimeInterval

    /// JPEG compression quality for screenshot thumbnails. Range 0.0–1.0.
    /// Defaults to 0.4 (aggressive compression; thumbnails are for debugging, not display).
    public var screenshotJPEGQuality: CGFloat

    /// Maximum thumbnail dimension (longest edge) in points before downscaling.
    /// Defaults to 360 pt (well below full-screen resolution).
    public var screenshotMaxDimension: CGFloat

    /// Where thumbnail files are written.
    /// Defaults to a per-session subdirectory of the SDK's Application Support directory.
    public var screenshotStorageDirectory: URL?

    /// When true, swipe events are included in addition to taps.
    public var captureSwipes: Bool

    /// Screen name resolver — same role as in UserStepsPlugin.
    public var screenNameResolver: ScreenNameResolver

    public init(
        screenshotIntervalSeconds: TimeInterval = 2.0,
        screenshotJPEGQuality: CGFloat = 0.4,
        screenshotMaxDimension: CGFloat = 360,
        screenshotStorageDirectory: URL? = nil,
        captureSwipes: Bool = true,
        screenNameResolver: ScreenNameResolver = DefaultScreenNameResolver()
    ) {
        self.screenshotIntervalSeconds = screenshotIntervalSeconds
        self.screenshotJPEGQuality = screenshotJPEGQuality
        self.screenshotMaxDimension = screenshotMaxDimension
        self.screenshotStorageDirectory = screenshotStorageDirectory
        self.captureSwipes = captureSwipes
        self.screenNameResolver = screenNameResolver
    }
}

/// Records user interaction repro steps with periodic screenshot thumbnails.
/// Emits `LogEntry` values tagged "repro-step". When a screenshot is available,
/// an `AttachmentRef` is stored in `entry.attributes["repro.attachment_id"]`
/// pointing to the file on disk.
///
/// Important: This plugin writes JPEG files to disk. Storage management
/// (quota enforcement, cleanup on session end) is the responsibility of
/// the SDK orchestration layer, not this plugin.
public final class ReproStepsPlugin: DataPlugin {

    public static let pluginID = "io.luciq.sdk.plugin.reproSteps"

    public let datahub: any Datahub
    private let configuration: ReproStepsPluginConfiguration
    private let touchInterceptor: any TouchInterceptor
    private let lifecycleInterceptor: any AppLifecycleInterceptor
    private let screenshotter: any Screenshotter
    private var isRunning = false
    private var lastScreenshotTime: TimeInterval = 0

    public init(
        datahub: any Datahub,
        touchInterceptor: any TouchInterceptor,
        lifecycleInterceptor: any AppLifecycleInterceptor,
        screenshotter: any Screenshotter,
        configuration: ReproStepsPluginConfiguration = ReproStepsPluginConfiguration()
    ) {
        self.datahub = datahub
        self.touchInterceptor = touchInterceptor
        self.lifecycleInterceptor = lifecycleInterceptor
        self.screenshotter = screenshotter
        self.configuration = configuration
    }

    public func start() {
        guard !isRunning else { return }
        isRunning = true
        touchInterceptor.subscribe { [weak self] event in
            self?.handleTouchEvent(event)
        }
        lifecycleInterceptor.subscribe { [weak self] event in
            self?.handleLifecycleEvent(event)
        }
    }

    public func stop() {
        guard isRunning else { return }
        isRunning = false
        touchInterceptor.unsubscribe()
        lifecycleInterceptor.unsubscribe()
    }

    // MARK: Private

    private func handleTouchEvent(_ event: TouchInterceptorEvent) {
        guard event.kind == .tap || (event.kind == .swipe && configuration.captureSwipes) else {
            return
        }

        var body = "\(event.kind.rawValue)"
        if let target = event.targetDescription { body += " on \(target)" }

        var attributes: [String: AttributeValue] = [
            "ui.interaction": .string(event.kind.rawValue),
            "ui.x": .double(Double(event.locationX)),
            "ui.y": .double(Double(event.locationY)),
        ]
        if let screen = configuration.screenNameResolver.currentScreenName() {
            attributes["ui.screen"] = .string(screen)
        }

        captureScreenshotIfDue(into: &attributes, timestamp: event.timestamp)
        emitEntry(body: body, attributes: attributes, timestamp: event.timestamp)
    }

    private func handleLifecycleEvent(_ event: AppLifecycleEvent) {
        var attributes: [String: AttributeValue] = [
            "lifecycle.event": .string(event.kind.rawValue)
        ]
        if let screen = configuration.screenNameResolver.currentScreenName() {
            attributes["ui.screen"] = .string(screen)
        }
        // Always capture a screenshot on screen transitions.
        captureScreenshotNow(into: &attributes, timestamp: event.timestamp)
        emitEntry(
            body: "App lifecycle: \(event.kind.rawValue)",
            attributes: attributes,
            timestamp: event.timestamp
        )
    }

    private func captureScreenshotIfDue(
        into attributes: inout [String: AttributeValue],
        timestamp: UInt64
    ) {
        let now = Double(timestamp) / 1_000_000_000
        let elapsed = now - lastScreenshotTime
        guard configuration.screenshotIntervalSeconds == 0
           || elapsed >= configuration.screenshotIntervalSeconds else { return }
        captureScreenshotNow(into: &attributes, timestamp: timestamp)
    }

    private func captureScreenshotNow(
        into attributes: inout [String: AttributeValue],
        timestamp: UInt64
    ) {
        let now = Double(timestamp) / 1_000_000_000
        lastScreenshotTime = now

        if let ref = screenshotter.captureScreenshot(
            quality: configuration.screenshotJPEGQuality,
            maxDimension: configuration.screenshotMaxDimension,
            storageDirectory: configuration.screenshotStorageDirectory
        ) {
            attributes["repro.attachment_id"] = .string(ref.id.uuidString)
            attributes["repro.attachment_path"] = .string(ref.filePath.path)
            attributes["repro.attachment_size_bytes"] = .int(ref.sizeBytes)
        }
    }

    private func emitEntry(
        body: String,
        attributes: [String: AttributeValue],
        timestamp: UInt64
    ) {
        let entry = LogEntry(
            id: UUID(),
            timestamp: timestamp,
            level: .info,
            tag: "repro-step",
            body: body,
            attributes: attributes,
            traceID: nil,
            spanID: nil
        )
        Task { await datahub.append(entry) }
    }
}

// MARK: - Screenshotter (seam)

/// Captures a screenshot thumbnail synchronously on the calling thread.
/// The concrete implementation uses UIGraphicsImageRenderer and writes
/// the result to disk. Returns nil if capture fails.
///
/// IMPORTANT: Must be called on the main thread. The plugin is responsible
/// for dispatching to the main thread before calling this.
public protocol Screenshotter: AnyObject {
    func captureScreenshot(
        quality: CGFloat,
        maxDimension: CGFloat,
        storageDirectory: URL?
    ) -> AttachmentRef?
}
```

### 2.6 `SessionProfilerPlugin` (T13)

Periodically samples CPU and memory usage and emits `LogEntry` with `tag = "profiler"`.

```swift
// MARK: - SessionProfilerPlugin

public struct SessionProfilerPluginConfiguration: Sendable {

    /// How frequently the profiler samples CPU and memory usage, in seconds.
    /// Defaults to 5.0 seconds. Minimum enforced value: 1.0 second.
    public var samplingIntervalSeconds: TimeInterval

    /// When true, per-thread CPU usage is included in each sample.
    /// Collecting per-thread data is more expensive; defaults to false.
    public var capturePerThreadCPU: Bool

    public init(
        samplingIntervalSeconds: TimeInterval = 5.0,
        capturePerThreadCPU: Bool = false
    ) {
        self.samplingIntervalSeconds = max(1.0, samplingIntervalSeconds)
        self.capturePerThreadCPU = capturePerThreadCPU
    }
}

/// Periodically samples CPU and memory metrics from the profiler stream and
/// emits `LogEntry` values tagged "profiler" to the Datahub.
/// The sampling timer runs on a dedicated background serial queue to avoid
/// impacting the main thread.
public final class SessionProfilerPlugin: DataPlugin {

    public static let pluginID = "io.luciq.sdk.plugin.sessionProfiler"

    public let datahub: any Datahub
    private let configuration: SessionProfilerPluginConfiguration
    private let profilerSource: any ProfilerSource
    private var timer: DispatchSourceTimer?
    private let queue = DispatchQueue(
        label: "io.luciq.sdk.plugin.sessionProfiler",
        qos: .utility
    )

    public init(
        datahub: any Datahub,
        profilerSource: any ProfilerSource,
        configuration: SessionProfilerPluginConfiguration = SessionProfilerPluginConfiguration()
    ) {
        self.datahub = datahub
        self.profilerSource = profilerSource
        self.configuration = configuration
    }

    public func start() {
        guard timer == nil else { return }

        let interval = configuration.samplingIntervalSeconds
        let t = DispatchSource.makeTimerSource(queue: queue)
        t.schedule(deadline: .now() + interval, repeating: interval, leeway: .milliseconds(200))
        t.setEventHandler { [weak self] in self?.sample() }
        t.resume()
        timer = t
    }

    public func stop() {
        timer?.cancel()
        timer = nil
    }

    // MARK: Private

    private func sample() {
        let snapshot = profilerSource.currentSnapshot(
            includePerThreadCPU: configuration.capturePerThreadCPU
        )

        var body = String(
            format: "CPU: %.1f%% | Memory: %.1f MB",
            snapshot.cpuUsagePercent,
            Double(snapshot.memoryUsageBytes) / 1_048_576
        )
        if let thermalState = snapshot.thermalStateDescription {
            body += " | Thermal: \(thermalState)"
        }

        var attributes: [String: AttributeValue] = [
            "profiler.cpu_percent": .double(snapshot.cpuUsagePercent),
            "profiler.memory_bytes": .int(snapshot.memoryUsageBytes),
        ]
        if let fps = snapshot.mainThreadFPS {
            attributes["profiler.fps"] = .double(fps)
        }
        if let thermalState = snapshot.thermalStateDescription {
            attributes["profiler.thermal_state"] = .string(thermalState)
        }
        if configuration.capturePerThreadCPU {
            for (index, usage) in snapshot.perThreadCPUUsage.enumerated() {
                attributes["profiler.thread.\(index).cpu_percent"] = .double(usage)
            }
        }

        let level: LogLevel = snapshot.cpuUsagePercent > 90 ? .warn : .info

        let entry = LogEntry(
            id: UUID(),
            timestamp: snapshot.timestamp,
            level: level,
            tag: "profiler",
            body: body,
            attributes: attributes,
            traceID: nil,
            spanID: nil
        )
        Task { await datahub.append(entry) }
    }
}

// MARK: - ProfilerSource (seam)

/// A point-in-time profiler sample.
public struct ProfilerSnapshot: Sendable {
    public let timestamp: UInt64
    public let cpuUsagePercent: Double        // 0.0–100.0, across all cores
    public let memoryUsageBytes: Int          // resident memory of this process
    public let mainThreadFPS: Double?         // frames per second on the main runloop
    public let thermalStateDescription: String? // "nominal", "fair", "serious", "critical"
    public let perThreadCPUUsage: [Double]    // empty unless capturePerThreadCPU == true
}

/// Abstraction over the system calls used to read process metrics.
/// The concrete implementation uses `mach_task_self` / `proc_pid_rusage`.
public protocol ProfilerSource: AnyObject {
    func currentSnapshot(includePerThreadCPU: Bool) -> ProfilerSnapshot
}
```

### 2.7 `LuciqLogsPlugin` (T11)

The only data plugin with a public-facing user API. Exposes `Luciq.log(level:message:attributes:)` for SDK consumers and routes those messages into the Datahub as `LogEntry` with `tag = "luciq"`.

```swift
// MARK: - LuciqLogsPlugin

public struct LuciqLogsPluginConfiguration: Sendable {

    /// Minimum level of user-submitted log messages forwarded to the Datahub.
    /// Defaults to `.verbose` (all messages forwarded).
    public var minimumLevel: LogLevel

    /// Maximum number of characters allowed in the message body before truncation.
    public var maxBodyLength: Int

    public init(
        minimumLevel: LogLevel = .verbose,
        maxBodyLength: Int = 4096
    ) {
        self.minimumLevel = minimumLevel
        self.maxBodyLength = maxBodyLength
    }
}

/// Routes user-submitted log messages into the Datahub as `LogEntry` values
/// tagged "luciq". This is the only data plugin that exposes a public API
/// intended for SDK consumers (app developers).
///
/// Usage (from the SDK's public surface):
///   `Luciq.log(level: .warn, message: "Payment failed", attributes: ["order_id": "abc"])`
///
/// The static `Luciq` namespace forwards calls to the active `LuciqLogsPlugin` instance
/// via the SDK's plugin registry. If the plugin is stopped or not registered, log calls
/// are silently dropped.
public final class LuciqLogsPlugin: DataPlugin {

    public static let pluginID = "io.luciq.sdk.plugin.luciqLogs"

    public let datahub: any Datahub
    private let configuration: LuciqLogsPluginConfiguration
    private var isRunning = false

    public init(
        datahub: any Datahub,
        configuration: LuciqLogsPluginConfiguration = LuciqLogsPluginConfiguration()
    ) {
        self.datahub = datahub
        self.configuration = configuration
    }

    public func start() {
        isRunning = true
    }

    public func stop() {
        isRunning = false
    }

    // MARK: Consumer-Facing Log API (called by the Luciq namespace)

    /// Submit a log message. Intended to be called via the `Luciq.log` static API.
    /// This method is safe to call from any thread.
    ///
    /// - Parameters:
    ///   - level: Severity of the log message.
    ///   - message: Human-readable message body.
    ///   - attributes: Optional key-value metadata. Values must be String, Int, Double, or Bool.
    public func log(
        level: LogLevel,
        message: String,
        attributes: [String: AttributeValue] = [:]
    ) {
        guard isRunning, level >= configuration.minimumLevel else { return }

        let body: String
        if configuration.maxBodyLength > 0, message.count > configuration.maxBodyLength {
            body = String(message.prefix(configuration.maxBodyLength)) + "… [truncated]"
        } else {
            body = message
        }

        let entry = LogEntry(
            id: UUID(),
            timestamp: currentTimeNanos(),
            level: level,
            tag: "luciq",
            body: body,
            attributes: attributes,
            traceID: nil,
            spanID: nil
        )
        Task { await datahub.append(entry) }
    }
}

// MARK: - Luciq Public Namespace

/// The public entry point for user-initiated log calls.
/// This type is part of the SDK's external API surface.
///
/// Example usage:
/// ```swift
/// Luciq.log(level: .info, message: "User tapped checkout")
/// Luciq.log(level: .error, message: "Payment failed", attributes: ["code": .int(402)])
/// ```
public enum Luciq {

    /// Logs a message via the active `LuciqLogsPlugin`.
    /// If the SDK is not started, or the plugin is disabled, this call is silently dropped.
    ///
    /// - Parameters:
    ///   - level: Severity of the log message. Defaults to `.info`.
    ///   - message: Human-readable message body.
    ///   - attributes: Optional structured metadata attached to the log entry.
    public static func log(
        level: LogLevel = .info,
        message: String,
        attributes: [String: AttributeValue] = [:]
    ) {
        // The SDK plugin registry is responsible for routing this call to the active
        // LuciqLogsPlugin instance. The indirection keeps Luciq.log free of a direct
        // import of the internal SDK registry type.
        LuciqLogRouter.shared.log(level: level, message: message, attributes: attributes)
    }
}

// MARK: - LuciqLogRouter (internal bridging type)

/// Internal singleton that bridges the static `Luciq.log` API to the active plugin instance.
/// Registered by the SDK orchestrator when `LuciqLogsPlugin` is started.
internal final class LuciqLogRouter: @unchecked Sendable {

    static let shared = LuciqLogRouter()
    private var plugin: LuciqLogsPlugin?
    private let lock = NSLock()

    private init() {}

    func register(_ plugin: LuciqLogsPlugin) {
        lock.withLock { self.plugin = plugin }
    }

    func deregister() {
        lock.withLock { self.plugin = nil }
    }

    func log(level: LogLevel, message: String, attributes: [String: AttributeValue]) {
        lock.withLock { plugin }?.log(level: level, message: message, attributes: attributes)
    }
}
```

### 2.8 Shared Helper

```swift
// MARK: - currentTimeNanos (module-private helper)

/// Returns the current wall-clock time in nanoseconds since Unix epoch.
/// Used by plugins that construct LogEntry timestamps without an external source.
func currentTimeNanos() -> UInt64 {
    var timespec = timespec()
    clock_gettime(CLOCK_REALTIME, &timespec)
    return UInt64(timespec.tv_sec) * 1_000_000_000 + UInt64(timespec.tv_nsec)
}
```

---

## 3. Dependencies

| Dependency | Interface | Direction | Purpose |
|---|---|---|---|
| `Datahub` (SDK-003 / data-aggregation) | `protocol Datahub` | Outbound (write) | All plugins call `datahub.append(entry)` to produce log data |
| `LogEntry` (00-shared-types) | `struct LogEntry` | Produced | The unit of output every plugin creates |
| `LogLevel` (00-shared-types) | `enum LogLevel` | Consumed | Used for level filtering and entry construction |
| `AttributeValue` (00-shared-types) | `enum AttributeValue` | Consumed | Typed metadata attached to each entry |
| `TraceID` / `SpanID` (00-shared-types) | `struct TraceID`, `struct SpanID` | Consumed | Optional trace correlation forwarded from interceptor events |
| `AttachmentRef` (00-shared-types) | `struct AttachmentRef` | Produced | Returned by `Screenshotter`; stored as metadata on repro-step entries |
| `SDKPlugin` / `SDKLifecycleAware` (00-shared-types) | `protocol SDKPlugin` | Adopted | Receive `start()` / `stop()` from the SDK orchestration layer |
| `ConsoleInterceptor` | `protocol ConsoleInterceptor` | Inbound | Raw console log lines fed to `ConsoleLogsPlugin` |
| `NetworkInterceptor` | `protocol NetworkInterceptor` | Inbound | Raw network events fed to `NetworkLogsPlugin` |
| `TouchInterceptor` | `protocol TouchInterceptor` | Inbound | Raw touch events fed to `UserStepsPlugin` and `ReproStepsPlugin` |
| `AppLifecycleInterceptor` | `protocol AppLifecycleInterceptor` | Inbound | App foreground/background/screen events fed to `UserStepsPlugin` and `ReproStepsPlugin` |
| `Screenshotter` | `protocol Screenshotter` | Inbound | JPEG thumbnail capture used by `ReproStepsPlugin` |
| `ProfilerSource` | `protocol ProfilerSource` | Inbound | CPU/memory snapshots fed to `SessionProfilerPlugin` |
| `UIKit` | System framework | Consumed | `DefaultScreenNameResolver` traverses the UIViewController hierarchy |
| `Foundation` | System framework | Consumed | `UUID`, `URL`, `DispatchSourceTimer`, `NSLock`, file I/O |

---

## 4. Data Flow

### Step-by-step: `LuciqLogsPlugin` — user calls `Luciq.log`

1. App developer calls `Luciq.log(level: .error, message: "Payment gateway timeout", attributes: ["gateway": .string("stripe")])` from any thread.
2. `Luciq.log` delegates to `LuciqLogRouter.shared.log(...)`. The router acquires its `NSLock`, retrieves the active `LuciqLogsPlugin` reference, and releases the lock.
3. `LuciqLogsPlugin.log` checks `isRunning` (true) and the minimum level filter (`.error >= .verbose` — passes).
4. The message length is within `maxBodyLength` — no truncation needed.
5. A `LogEntry` is constructed with `id = UUID()`, `timestamp = currentTimeNanos()`, `level = .error`, `tag = "luciq"`, `body = "Payment gateway timeout"`, `attributes = ["gateway": .string("stripe")]`.
6. `Task { await datahub.append(entry) }` is dispatched. The unstructured Task hops to the `DefaultDatahub` actor's executor.
7. `DefaultDatahub.append` checks capacity, appends the entry to its ring buffer, and optionally forwards to the file writer actor.
8. At report time, the Client calls `await datahub.entries(tag: "luciq", minimumLevel: nil, after: sessionStartTimestamp)` and includes the returned entries in the bug report payload.

### Step-by-step: `NetworkLogsPlugin` — a failed API request

1. The `NetworkInterceptor` (URLProtocol subclass) intercepts a completed `URLSessionDataTask` and constructs a `NetworkInterceptorEvent` with `responseStatusCode = 503`, `durationMillis = 2340.0`, `url = "https://api.example.com/checkout"`, `method = "POST"`.
2. The interceptor calls the registered handler in `NetworkLogsPlugin`.
3. `handleNetworkEvent` determines `level = .error` (503 >= 400 threshold).
4. `body = "POST https://api.example.com/checkout → 503 (2340.0 ms)"`.
5. Request headers are iterated; `"authorization"` is in the redacted set, so its value becomes `"[REDACTED]"`. Other headers pass through.
6. `captureRequestBody` is false (default) — no body snippet is included.
7. A `LogEntry` is created with `tag = "network"`, `level = .error`, the constructed body, and all attributes.
8. `Task { await datahub.append(entry) }` is dispatched.

---

## 5. Error Handling

| Failure | Behavior | Recoverable? |
|---|---|---|
| `ConsoleInterceptor` fails to install (e.g. `dup2` returns an error) | Plugin logs an internal SDK diagnostic via the SDK's own logger; `start()` completes without a subscription; subsequent console output is not captured | Partial — plugin is inert but does not crash |
| `NetworkInterceptor` handler called after `stop()` | `isRunning` check is absent in the interceptor callback path; the `NetworkLogsPlugin` checks `isRunning` at the start of `handleNetworkEvent` and drops the event | Yes |
| `Screenshotter.captureScreenshot` returns nil (e.g. screen is locked, off-screen render fails) | The `repro.attachment_id` attribute is not written; the `LogEntry` is still emitted without a screenshot reference | Yes — entry is recorded without an image |
| `Screenshotter` called off main thread | Undefined UIKit behaviour. The concrete `Screenshotter` implementation must enforce main-thread dispatch internally. If this contract is violated, the behaviour is undefined. | No — protocol contract must be honoured |
| `ProfilerSource.currentSnapshot` returns anomalous values (negative memory, NaN CPU) | Logged as-is; no sanitisation is applied at the plugin layer. Downstream consumers should treat these as unreliable samples. | Partial |
| `DispatchSourceTimer` in `SessionProfilerPlugin` fires during `stop()` | `timer?.cancel()` is called before setting `timer = nil`; any in-flight handler call completes and `Task { await datahub.append }` is dispatched — the entry may arrive after `stop()` but before the Datahub is purged. Considered acceptable. | Yes |
| `LuciqLogsPlugin.log` called before `start()` or after `stop()` | `isRunning` guard returns early; call is silently dropped | Yes — by design |
| `datahub.append` actor hop is slow due to contention | Plugins do not await the result; the unstructured Task detaches and the calling thread is unblocked. High contention will cause Task queue buildup, not caller blocking. | Partial — observe Task queue depth under load |

---

## 6. Threading & Concurrency

**Plugin lifecycle (`start` / `stop`):** The SDK orchestrator calls `start()` and `stop()` from the main actor. Plugins must handle concurrent interception callbacks arriving on background threads during and after `stop()`. The `isRunning` boolean flag used throughout this spec is not thread-safe on its own; the concrete implementations should protect it with a `DispatchQueue` barrier write or by confining plugin state to an actor. This is flagged as an open question.

**ConsoleLogsPlugin:** The interceptor callback may be invoked on any thread (depending on how `stderr`/`stdout` redirection is implemented). The handler enqueues a `Task` — thread-safe.

**NetworkLogsPlugin:** The interceptor callback is invoked on the URLSession delegate queue (a serial background queue by default). The handler enqueues a `Task` — thread-safe.

**UserStepsPlugin / ReproStepsPlugin:** Touch interceptor callbacks arrive on the main thread (UIKit events). App lifecycle notifications arrive on the main thread. Both are safe to process inline before enqueuing the `Task`.

**ReproStepsPlugin screenshot capture:** `Screenshotter.captureScreenshot` must be called on the main thread. Because touch and lifecycle callbacks arrive on the main thread, this is naturally satisfied. If the plugin is ever extended to capture screenshots on a timer, that timer must dispatch to the main thread before calling `captureScreenshot`.

**SessionProfilerPlugin:** The `DispatchSourceTimer` fires on a dedicated `.utility` QoS serial queue (`io.luciq.sdk.plugin.sessionProfiler`). All state mutations within `sample()` are confined to this queue. The `Task { await datahub.append }` hops to the Datahub actor executor.

**LuciqLogsPlugin / LuciqLogRouter:** `Luciq.log` is callable from any thread. `LuciqLogRouter` protects its plugin reference with `NSLock`. `LuciqLogsPlugin.log` reads `isRunning` without a lock (potential race on `stop()`); concrete implementation should address this (see Open Questions).

**Datahub actor isolation:** All `await datahub.append(entry)` calls resolve on the `DefaultDatahub` actor's executor. Plugins never await the append result, so they are unblocked immediately after Task creation.

---

## 7. Performance Constraints

| Metric | Budget |
|---|---|
| Per-entry overhead in `ConsoleLogsPlugin.handleLine` (string truncation + LogEntry alloc + Task creation) | < 0.5 ms on main thread |
| Per-entry overhead in `NetworkLogsPlugin.handleNetworkEvent` (header iteration + attribute construction) | < 1 ms per event |
| `UserStepsPlugin` / `ReproStepsPlugin` touch handler latency (main thread) | < 0.5 ms (must not delay touch processing) |
| `ReproStepsPlugin` screenshot capture (UIGraphicsImageRenderer at 360 pt max, 0.4 JPEG quality) | < 30 ms on main thread; capture must not stutter the UI |
| `ReproStepsPlugin` screenshot file write (disk I/O) | Offloaded to background thread by `Screenshotter`; not on main thread |
| `SessionProfilerPlugin` sample() execution (mach calls + LogEntry alloc) | < 5 ms on `.utility` queue |
| `LuciqLogsPlugin.log` call (non-async, hot path) | < 0.1 ms from caller's thread |
| Screenshot JPEG file size at default settings (360 pt max, 0.4 quality) | Target < 50 KB per thumbnail |
| Total screenshot storage per session (at 2s interval, 30-minute session) | ~900 thumbnails × 50 KB = ~45 MB; quota enforcement is required at the orchestration layer |
| `ConsoleLogsPlugin` sustained throughput | Up to 200 lines/sec without dropping entries |
| `NetworkLogsPlugin` sustained throughput | Up to 100 concurrent requests/sec |

---

## 8. Platform-Specific Notes

**Console log interception (`ConsoleLogsPlugin`):**
There is no public Apple API for subscribing to `os_log` / `OSLog` output. The most viable mechanism is `dup2`-based redirection of `STDERR_FILENO` to a pipe, with a background thread reading from the pipe. This approach has significant caveats: it captures all `stderr` output (including system libraries), it may interfere with debugger output, and it requires careful pipe management to avoid deadlocks. Swift `print()` calls go to stdout; NSLog goes to stderr and ASL/unified logging simultaneously. The approach does not capture structured `OSLog` metadata (subsystem, category). See Open Questions.

**SwiftUI screen name resolution:**
`DefaultScreenNameResolver` traverses the UIViewController hierarchy. SwiftUI views are hosted inside `UIHostingController`, which has a generic class name (`UIHostingController<MyRootView>` in debug builds, but potentially mangled in release builds). SwiftUI does not expose a public API to query the currently displayed view's type name from outside the view tree. Apps should provide a custom `ScreenNameResolver` that reads from their navigation model. See Open Questions.

**Background execution for `SessionProfilerPlugin`:**
`DispatchSourceTimer` timers do not fire when the app is in the background by default. `SessionProfilerPlugin` should suspend its timer on `UIApplicationDidEnterBackgroundNotification` and resume on `UIApplicationWillEnterForegroundNotification` to avoid spurious samples and unnecessary background CPU wakeups.

**Memory warnings:**
`ConsoleLogsPlugin` and `NetworkLogsPlugin` do not hold significant memory themselves — the Datahub is responsible for ring buffer management under memory pressure. `ReproStepsPlugin` holds no screenshot data in-memory (all files are on disk); however, large numbers of queued `Tasks` awaiting `datahub.append` could accumulate during a memory-pressure event if the Datahub actor is slow to drain.

**Process suspension during screenshot capture:**
If the app is transitioning to the background while `ReproStepsPlugin` is capturing a screenshot, the `UIGraphicsImageRenderer` call may fail silently or return a blank image. The `Screenshotter` protocol implementation should check `UIApplication.shared.applicationState` and return `nil` if a capture is unsafe.

**App Extensions:**
Data plugins that use `UIApplication.shared` (screen name resolver, background state checks) will not compile in App Extension targets. Extensions should substitute `nil`-returning stubs for `ScreenNameResolver` and `Screenshotter`.

---

## 9. Testing Contract

**Mockable boundaries:**
- `any Datahub` — replace with `MockDatahub` to capture `append` calls in unit tests
- `ConsoleInterceptor` — replace with `FakeConsoleInterceptor` to drive log lines manually
- `NetworkInterceptor` — replace with `FakeNetworkInterceptor` to inject `NetworkInterceptorEvent` values
- `TouchInterceptor` — replace with `FakeTouchInterceptor` to inject touch events
- `AppLifecycleInterceptor` — replace with `FakeLifecycleInterceptor` to inject lifecycle events
- `Screenshotter` — replace with `FakeScreenshotter` that returns a pre-canned `AttachmentRef` or `nil`
- `ProfilerSource` — replace with `FakeProfilerSource` returning controlled `ProfilerSnapshot` values
- `ScreenNameResolver` — replace with a closure-based stub returning a fixed string
- `LuciqLogRouter` — reset `shared` between tests (requires internal visibility or test hook)

**Key test scenarios:**

| # | Scenario | Expected |
|---|---|---|
| 1 | `ConsoleLogsPlugin`: interceptor fires a line below `minimumLevel` | `MockDatahub.append` is never called |
| 2 | `ConsoleLogsPlugin`: line exceeds `maxBodyLength` | Entry body ends with `"… [truncated]"` and does not exceed `maxBodyLength + 14` characters |
| 3 | `ConsoleLogsPlugin`: `stop()` called, interceptor fires | Interceptor subscription is removed; no entries are appended |
| 4 | `NetworkLogsPlugin`: event with status 503, `authorization` header present | Entry level is `.error`; `net.req.header.authorization` attribute value is `"[REDACTED]"` |
| 5 | `NetworkLogsPlugin`: event with status 200, body capture disabled | No `net.req.body_snippet` or `net.res.body_snippet` attribute in the entry |
| 6 | `NetworkLogsPlugin`: body capture enabled, body exceeds `maxBodySnippetBytes` | Body snippet attribute ends with `"…"` and byte count is at most `maxBodySnippetBytes + 1` |
| 7 | `UserStepsPlugin`: tap event on screen "CheckoutViewController" | Entry tag is `"user-step"`, `ui.interaction = "tap"`, `ui.screen = "CheckoutViewController"` |
| 8 | `UserStepsPlugin`: swipe event with `captureSwipes = false` | `MockDatahub.append` is never called |
| 9 | `UserStepsPlugin`: lifecycle event (foreground) | Entry body contains `"foreground"`, `lifecycle.event` attribute is present |
| 10 | `ReproStepsPlugin`: tap within screenshot interval | `FakeScreenshotter.captureScreenshot` is not called; entry has no `repro.attachment_id` |
| 11 | `ReproStepsPlugin`: tap after screenshot interval elapsed | `FakeScreenshotter.captureScreenshot` is called exactly once; entry has `repro.attachment_id` |
| 12 | `ReproStepsPlugin`: screen transition (lifecycle event) | Screenshot is always captured regardless of interval; entry has `repro.attachment_id` |
| 13 | `ReproStepsPlugin`: `FakeScreenshotter` returns `nil` | Entry is still appended; no `repro.attachment_id` attribute is present; no crash |
| 14 | `SessionProfilerPlugin`: timer fires, CPU > 90% | Entry level is `.warn` |
| 15 | `SessionProfilerPlugin`: timer fires, CPU <= 90% | Entry level is `.info` |
| 16 | `SessionProfilerPlugin`: `stop()` called before timer fires | Timer is cancelled; `MockDatahub.append` is not called after `stop()` |
| 17 | `SessionProfilerPlugin`: `capturePerThreadCPU = true` | Attributes contain `profiler.thread.0.cpu_percent` etc. matching the snapshot |
| 18 | `LuciqLogsPlugin`: `Luciq.log` called before `start()` | No entry is appended; no crash |
| 19 | `LuciqLogsPlugin`: `Luciq.log` with level below `minimumLevel` | No entry is appended |
| 20 | `LuciqLogsPlugin`: message body exactly at `maxBodyLength` | Entry body is unmodified (no truncation suffix) |
| 21 | `LuciqLogsPlugin`: message body exceeds `maxBodyLength` | Entry body is truncated and ends with `"… [truncated]"` |
| 22 | `LuciqLogsPlugin`: `Luciq.log` called concurrently from 10 threads | All entries are appended exactly once; no crash; `MockDatahub.append` call count equals 10 |
| 23 | All plugins: `start()` called twice | Second `start()` is a no-op; exactly one interceptor subscription exists |

---

## 10. Open Questions

- [ ] **Console interception strategy:** `os_log` does not expose a capture API. The `dup2`/pipe approach is the most realistic option but interferes with the debugger, can deadlock if the pipe buffer fills, and captures system library output in addition to app output. Has the team evaluated alternative approaches (e.g. swizzling `NSLog`, shipping a `print`-replacement macro, or simply not supporting system console capture and only supporting `Luciq.log`)? This is a fundamental design decision that must be resolved before T10 implementation begins.
- [ ] **SwiftUI screen name detection:** `UIHostingController` class names are not meaningful screen identifiers. In SwiftUI apps (the majority of new projects), `DefaultScreenNameResolver` will return unhelpful names like `"UIHostingController"`. Options include: (a) requiring apps to call a `Luciq.setCurrentScreen("Checkout")` API, (b) providing a SwiftUI `ViewModifier` that registers screen names, (c) parsing the type parameter from the `UIHostingController` generic name via reflection (fragile). Which approach is acceptable UX for SDK consumers?
- [ ] **ReproStepsPlugin screenshot storage:** Should screenshots be stored in-memory (faster, bounded by RAM, lost on crash) or on disk (survives crash, slower, requires storage management)? The current spec assumes disk storage. Who enforces the storage quota and performs cleanup — the plugin itself, the SDK orchestrator, or the Datahub's file-backed persistence layer?
- [ ] **`isRunning` thread safety:** All plugins use a plain `Bool` for `isRunning`. This is not thread-safe without a memory barrier. Options: wrap plugin state in an actor, use `os_unfair_lock`, or use `@MainActor` isolation for lifecycle methods. The chosen approach must be consistent across all plugins.
- [ ] **`ReproStepsPlugin` main thread constraint for screenshot capture:** The `Screenshotter` protocol requires the main thread, but the plugin receives callbacks there naturally. If we ever add a timer-based screenshot path, we need explicit main-thread dispatch. Should `Screenshotter.captureScreenshot` be marked `@MainActor` to enforce this at compile time?
- [ ] **`UserStepsPlugin` event deduplication:** Touch events from the interceptor may fire multiple times for the same logical gesture (e.g. `touchesBegan` + `touchesEnded`). Should the plugin deduplicate to one entry per gesture, or log raw events and let consumers interpret them?
- [ ] **Network body capture privacy:** Even with `captureRequestBody` and `captureResponseBody` defaulting to false, if enabled, POST body content (passwords, payment data) could be logged. Should there be a mandatory URL-pattern allowlist for body capture, rather than a global toggle?
- [ ] **`SessionProfilerPlugin` background suspension:** Should the plugin automatically suspend its timer on background transitions, or is that the SDK orchestrator's responsibility? The current spec notes this should happen but does not prescribe who registers the `UIApplicationDidEnterBackgroundNotification` observer.
- [ ] **Plugin enable/disable at runtime:** The architecture specifies BE flag or user API control per plugin. How does a runtime flag change propagate? Does the SDK orchestrator call `stop()` on a running plugin? Can a plugin be re-`start()`ed after being `stop()`ped, or is that a one-shot lifecycle?
- [ ] **`LuciqLogRouter` testability:** The `LuciqLogRouter.shared` singleton makes unit testing `LuciqLogsPlugin` in isolation difficult. Should it support a `withRouter(_:)` test override, or should the test target use `@testable import` to access `internal` registration methods?
- [ ] **Trace correlation for user steps and profiler entries:** `UserStepsPlugin`, `ReproStepsPlugin`, and `SessionProfilerPlugin` currently produce `LogEntry` values with `traceID = nil` and `spanID = nil`. Should these plugins accept an optional `SessionContext` to correlate entries with the active session span? Or is correlation done at query time by the Client based on timestamps?

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial draft from architecture docs |
