# Shared Types — iOS SDK v2

> **Last Updated:** 2026-03-01
> **Architecture Ref:** Cross-cutting definitions used by all modules

All types defined here are used by two or more module specs. Every module spec imports from this reference.

---

## 1. Tracing / OTel-Aligned Core Types

```swift
// MARK: - Span

/// A unit of work aligned with OTel span semantics.
/// Sessions, APM traces, and screen-load traces are all Spans.
public struct Span: Sendable, Codable {
    /// Globally unique trace identifier (128-bit, hex-encoded).
    public let traceID: TraceID
    /// Unique span identifier (64-bit, hex-encoded).
    public let spanID: SpanID
    /// Parent span identifier. Nil for root spans (e.g. the session span itself).
    public let parentSpanID: SpanID?
    /// Human-readable name, e.g. "app.launch", "network.request", "session".
    public let name: String
    /// Span kind (internal, client, server, producer, consumer).
    public let kind: SpanKind
    /// Wall-clock start time in nanoseconds since Unix epoch.
    public let startTimeNanos: UInt64
    /// Wall-clock end time in nanoseconds since Unix epoch. Nil while span is in-flight.
    public var endTimeNanos: UInt64?
    /// OTel-style key-value attributes.
    public var attributes: [String: AttributeValue]
    /// Point-in-time events attached to this span (crashes, exceptions, etc.).
    public var events: [SpanEvent]
    /// Completion status.
    public var status: SpanStatus
}

// MARK: - SpanEvent

/// A point-in-time marker within a Span. Used for crashes, ANRs, non-fatals, bug reports.
public struct SpanEvent: Sendable, Codable {
    public let name: String
    public let timeNanos: UInt64
    public var attributes: [String: AttributeValue]
}

// MARK: - TraceID / SpanID

public struct TraceID: Sendable, Codable, Hashable, CustomStringConvertible {
    public let rawValue: String // 32-char hex
    public var description: String { rawValue }
    public static func generate() -> TraceID
}

public struct SpanID: Sendable, Codable, Hashable, CustomStringConvertible {
    public let rawValue: String // 16-char hex
    public var description: String { rawValue }
    public static func generate() -> SpanID
}

// MARK: - SpanKind

public enum SpanKind: String, Sendable, Codable {
    case `internal` = "SPAN_KIND_INTERNAL"
    case client     = "SPAN_KIND_CLIENT"
    case server     = "SPAN_KIND_SERVER"
    case producer   = "SPAN_KIND_PRODUCER"
    case consumer   = "SPAN_KIND_CONSUMER"
}

// MARK: - SpanStatus

public struct SpanStatus: Sendable, Codable {
    public enum Code: String, Sendable, Codable {
        case unset = "STATUS_CODE_UNSET"
        case ok    = "STATUS_CODE_OK"
        case error = "STATUS_CODE_ERROR"
    }
    public let code: Code
    public let message: String?
}

// MARK: - AttributeValue

/// Typesafe wrapper for OTel attribute values.
public enum AttributeValue: Sendable, Codable {
    case string(String)
    case int(Int)
    case double(Double)
    case bool(Bool)
    case stringArray([String])
    case intArray([Int])
}
```

---

## 2. Log Entry (Datahub / Logs Hub)

```swift
// MARK: - LogEntry

/// A single log line produced by any collector and stored in the Datahub.
public struct LogEntry: Sendable, Codable {
    public let id: UUID
    public let timestamp: UInt64          // nanoseconds since epoch
    public let level: LogLevel
    public let tag: String                // e.g. "network", "console", "user-step"
    public let body: String
    public var attributes: [String: AttributeValue]
    /// Optional trace correlation.
    public let traceID: TraceID?
    public let spanID: SpanID?
}

// MARK: - LogLevel

public enum LogLevel: Int, Sendable, Codable, Comparable {
    case verbose = 0
    case debug   = 1
    case info    = 2
    case warn    = 3
    case error   = 4

    public static func < (lhs: LogLevel, rhs: LogLevel) -> Bool {
        lhs.rawValue < rhs.rawValue
    }
}
```

---

## 3. Telemetry Entry (Telemetry Hub)

```swift
// MARK: - TelemetryEntry

/// A single telemetry observation produced by collectors (network spans, screen loads, etc.)
/// and stored in the Telemetry Hub for aggregation before forwarding to the Client.
public struct TelemetryEntry: Sendable, Codable {
    public let id: UUID
    public let timestamp: UInt64          // nanoseconds since epoch
    public let type: TelemetryType
    public let span: Span
}

// MARK: - TelemetryType

public enum TelemetryType: String, Sendable, Codable {
    case networkSpan    = "network_span"
    case uiTrace        = "ui_trace"
    case appLaunch      = "app_launch"
    case customSpan     = "custom_span"
    case screenLoad     = "screen_load"
}
```

---

## 4. Session

```swift
// MARK: - SessionMetadata

/// Lightweight session descriptor. Stored in `metadata.json` within the session directory.
public struct SessionMetadata: Sendable, Codable {
    public let sessionID: SpanID
    public let traceID: TraceID
    public let startTimeNanos: UInt64
    public var endTimeNanos: UInt64?
    public let previousSessionID: SpanID?
    public let isGhost: Bool              // true = pre-build ghost session
    public var endReason: SessionEndReason?
}

// MARK: - SessionEndReason

public enum SessionEndReason: String, Sendable, Codable {
    case foreground      = "foreground_return"  // new session on foreground
    case sdkTeardown     = "sdk_teardown"
    case processKilled   = "process_killed"
    case userDisabled    = "user_disabled"
}
```

---

## 5. Context

```swift
// MARK: - ContextSnapshot

/// A point-in-time snapshot of all aggregated context attributes.
public struct ContextSnapshot: Sendable {
    public let deviceContext: DeviceContext
    public let appContext: AppContext
    public let userContext: UserContext
    public let featureFlags: [String: String]
    public let tags: [String: String]
    public let capturedAt: UInt64         // nanoseconds since epoch
}

// MARK: - DeviceContext

public struct DeviceContext: Sendable, Codable {
    public let manufacturer: String       // "Apple"
    public let model: String              // "iPhone16,2"
    public let osName: String             // "iOS"
    public let osVersion: String          // "18.3.1"
    public let screenWidth: Int
    public let screenHeight: Int
    public let screenScale: Float
    public let locale: String             // "en-US"
}

// MARK: - AppContext

public struct AppContext: Sendable, Codable {
    public let bundleID: String
    public let appVersion: String         // CFBundleShortVersionString
    public let buildNumber: String        // CFBundleVersion
    public let sdkVersion: String
    public let appToken: String
    public let launchID: String           // per-process UUID
}

// MARK: - UserContext

public struct UserContext: Sendable, Codable {
    public let userID: String?
    public let email: String?
    public let name: String?
    public let customAttributes: [String: String]
}
```

---

## 6. Events (Reporter Payloads)

```swift
// MARK: - SDKEvent

/// Top-level type submitted to the Client by all reporter plugins.
public enum SDKEvent: Sendable {
    case crash(CrashEvent)
    case nonFatal(NonFatalEvent)
    case bugReport(BugReportEvent)
    case anr(ANREvent)
    case fatalHang(FatalHangEvent)
    case termination(TerminationEvent)
}

// MARK: - CrashEvent

public struct CrashEvent: Sendable, Codable {
    public let id: UUID
    public let timestamp: UInt64
    public let type: CrashType
    public let signal: String?            // e.g. "SIGSEGV"
    public let exceptionName: String?
    public let exceptionReason: String?
    public let stackTrace: [StackFrame]
    public var attributes: [String: AttributeValue]
    /// The session this crash belongs to; may be nil for terminal crashes
    /// (resolved on next launch during SDK init).
    public let sessionID: SpanID?
}

// MARK: - CrashType

public enum CrashType: String, Sendable, Codable {
    case jvm       = "jvm_crash"       // ObjC/Swift unhandled exception
    case signal    = "signal_crash"    // POSIX signal / mach exception
    case ndk       = "ndk_crash"
    case oom       = "oom"
}

// MARK: - NonFatalEvent

public struct NonFatalEvent: Sendable, Codable {
    public let id: UUID
    public let timestamp: UInt64
    public let error: CodableError
    public let groupingString: String?
    public let userAttributes: [String: String]
    public var attributes: [String: AttributeValue]
    public let sessionID: SpanID
}

// MARK: - BugReportEvent

public struct BugReportEvent: Sendable, Codable {
    public let id: UUID
    public let timestamp: UInt64
    public let userComment: String?
    public let attachments: [AttachmentRef]
    public var attributes: [String: AttributeValue]
    public let sessionID: SpanID
}

// MARK: - ANREvent

public struct ANREvent: Sendable, Codable {
    public let id: UUID
    public let timestamp: UInt64
    public let duration: TimeInterval     // seconds the main thread was blocked
    public let stackTrace: [StackFrame]
    public var attributes: [String: AttributeValue]
    public let sessionID: SpanID
}

// MARK: - FatalHangEvent

public struct FatalHangEvent: Sendable, Codable {
    public let id: UUID
    public let timestamp: UInt64
    public let duration: TimeInterval
    public let stackTrace: [StackFrame]
    public var attributes: [String: AttributeValue]
    public let sessionID: SpanID
}

// MARK: - TerminationEvent

public struct TerminationEvent: Sendable, Codable {
    public let id: UUID
    public let timestamp: UInt64
    public let reason: TerminationReason
    public var attributes: [String: AttributeValue]
    public let sessionID: SpanID?
}

// MARK: - TerminationReason

public enum TerminationReason: String, Sendable, Codable {
    case userForce   = "user_force_kill"
    case oom         = "out_of_memory"
    case watchdog    = "watchdog_termination"
    case background  = "background_termination"
}
```

---

## 7. Supporting Types

```swift
// MARK: - StackFrame

public struct StackFrame: Sendable, Codable {
    public let index: Int
    public let symbol: String?
    public let library: String?
    public let address: UInt64
    public let offset: UInt64
}

// MARK: - CodableError

/// Serializable representation of an Error for non-fatal events.
public struct CodableError: Sendable, Codable {
    public let domain: String
    public let code: Int
    public let localizedDescription: String
    public let userInfo: [String: String]
}

// MARK: - AttachmentRef

/// Reference to a file-based attachment (screenshot, replay clip, etc.).
public struct AttachmentRef: Sendable, Codable {
    public let id: UUID
    public let mimeType: String
    public let filePath: URL
    public let sizeBytes: Int
}
```

---

## 8. SDK Configuration

```swift
// MARK: - SDKConfiguration

/// Immutable configuration provided at SDK startup.
public struct SDKConfiguration: Sendable {
    public let appToken: String
    /// Minimum iOS deployment target for this SDK is iOS 13.0.
    public let isEnabled: Bool
    public let logLevel: LogLevel
    public let reportingEnabled: ReportingOptions
    public let networkLoggingEnabled: Bool
    public let sessionReplayEnabled: Bool
    public let apmEnabled: Bool
    public let endpoint: URL
}

// MARK: - ReportingOptions

public struct ReportingOptions: OptionSet, Sendable {
    public let rawValue: Int
    public static let crashes       = ReportingOptions(rawValue: 1 << 0)
    public static let nonFatals     = ReportingOptions(rawValue: 1 << 1)
    public static let anrs          = ReportingOptions(rawValue: 1 << 2)
    public static let bugReports    = ReportingOptions(rawValue: 1 << 3)
    public static let terminations  = ReportingOptions(rawValue: 1 << 4)
    public static let all: ReportingOptions = [.crashes, .nonFatals, .anrs, .bugReports, .terminations]
}
```

---

## 9. SDK Lifecycle Protocol

```swift
// MARK: - SDKLifecycleAware

/// Implemented by every Plugin and Service that must respond to SDK state changes.
public protocol SDKLifecycleAware: AnyObject {
    /// Called once during SDK activation. Perform setup, register observers.
    func start()
    /// Called during SDK deactivation or teardown. Release resources, deregister observers.
    func stop()
}

// MARK: - SDKPlugin

/// A lifecycle-aware, feature-specific extension point.
public protocol SDKPlugin: SDKLifecycleAware {
    /// Unique identifier used for discovery and DI.
    static var pluginID: String { get }
}
```

---

## 10. Transport & Queue Types

```swift
// MARK: - TransmittablePayload

/// Abstract type for everything the Transport can send.
public protocol TransmittablePayload: Sendable {
    var payloadID: UUID { get }
    var priority: TransmissionPriority { get }
    var createdAt: UInt64 { get }      // nanoseconds
    /// Serialised bytes ready for the wire.
    func encode() throws -> Data
}

// MARK: - TransmissionPriority

public enum TransmissionPriority: Int, Sendable, Comparable {
    case low    = 0
    case normal = 1
    case high   = 2

    public static func < (lhs: TransmissionPriority, rhs: TransmissionPriority) -> Bool {
        lhs.rawValue < rhs.rawValue
    }
}

// MARK: - TransmissionResult

public enum TransmissionResult: Sendable {
    case success
    case retryable(underlyingError: Error)
    case permanentFailure(underlyingError: Error)
}
```
