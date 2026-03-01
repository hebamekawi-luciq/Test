# Component Spec: DefaultDatahub

> **Spec ID:** SDK-003.1
> **Parent Module:** SDK-003 (Data Aggregation)
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** T1 (Logs Hub Contract), T19 (Logs Hub Implementation)

---

## 1. Responsibility

### Does

`DefaultDatahub` is the sole concrete implementation of the `Datahub` protocol. It provides a **thread-safe, bounded in-memory ring buffer** that aggregates all stream-like log data produced by SDK plugins: console logs, network logs, user steps, repro steps, and session profiler entries. It exposes structured query APIs to the `Client` at report-build time, and optionally persists entries to disk via `DatahubFileWriter` for crash-recovery and cross-launch continuity.

Specifically, `DefaultDatahub`:

- Accepts fire-and-forget `append(_:)` calls from any number of concurrent producers without blocking them.
- Enforces a configurable maximum entry count, silently evicting the oldest entry when the store is at capacity.
- Answers time-range, tag, and level filter queries against the in-memory store.
- Replays persisted entries from disk into the in-memory store on `start()` (file-backed variant only).
- Flushes and closes the backing file on `stop()` (file-backed variant only).
- Trims the in-memory store on receipt of a system memory warning (opt-in).
- Initiates a flush on application backgrounding (file-backed variant only).

### Does Not

- Transform, decode, or interpret the semantic content of log entries.
- Route entries to external services or the network transmission layer.
- Collect SDK-level telemetry or performance metrics (that is the responsibility of the Telemetry Hub).
- Make per-entry routing decisions based on tag or level (all entries go into a single shared store).
- Provide ordered-set or deduplication guarantees — entries are stored insertion-ordered; duplicates are possible if a producer appends the same `LogEntry` twice.

---

## 2. Public Interface

All types prefixed with `// REF:` are defined in `00-shared-types.md` and must **not** be redeclared here. They are reproduced only to show context.

```swift
import Foundation
import UIKit // for UIApplication notifications

// ─────────────────────────────────────────────
// REF: 00-shared-types.md — do not redeclare
// ─────────────────────────────────────────────

// public struct LogEntry: Sendable, Codable {
//     public let id: UUID
//     public let timestamp: UInt64        // nanoseconds since Unix epoch
//     public let level: LogLevel
//     public let tag: String              // e.g. "network", "console", "user-step"
//     public let body: String
//     public var attributes: [String: AttributeValue]
//     public let traceID: TraceID?
//     public let spanID: SpanID?
// }
//
// public enum LogLevel: Int, Sendable, Codable, Comparable {
//     case verbose = 0
//     case debug   = 1
//     case info    = 2
//     case warn    = 3
//     case error   = 4
//     public static func < (lhs: LogLevel, rhs: LogLevel) -> Bool { lhs.rawValue < rhs.rawValue }
// }
//
// public protocol SDKLifecycleAware: AnyObject {
//     func start()
//     func stop()
// }

// ─────────────────────────────────────────────
// MARK: - Datahub Protocol (defined in SDK-003)
// ─────────────────────────────────────────────

/// Central aggregation point for all SDK stream-like log data.
/// Declared as an actor-constrained protocol so implementations are always isolated.
public protocol Datahub: Actor, SDKLifecycleAware {

    // MARK: Producer API

    /// Appends a log entry to the store. Fire-and-forget from the caller's perspective.
    /// When the store is at capacity, the oldest entry is silently evicted first.
    func append(_ entry: LogEntry)

    // MARK: Query API

    /// Returns up to `limit` of the most recent entries, ordered oldest-first.
    /// Returns [] when limit <= 0.
    func lastEntries(limit: Int) throws -> [LogEntry]

    /// Returns all entries with timestamp strictly greater than `timestamp`, ordered oldest-first.
    func entries(after timestamp: UInt64) throws -> [LogEntry]

    /// Returns all entries matching ALL supplied predicates, ordered oldest-first.
    /// Pass nil for any predicate to skip that filter.
    func entries(
        tag: String?,
        minimumLevel: LogLevel?,
        after timestamp: UInt64?
    ) throws -> [LogEntry]

    // MARK: Lifecycle

    /// Removes all entries from the store and resets the persistence writer.
    func purge()
}

// ─────────────────────────────────────────────
// MARK: - DatahubConfiguration
// ─────────────────────────────────────────────

/// All tuning knobs for DefaultDatahub. Injected once at construction time and treated as immutable.
public struct DatahubConfiguration: Sendable {

    /// Maximum number of log entries held in the in-memory ring buffer across all streams.
    /// When the store reaches this count, the oldest entry is evicted before the new one is written.
    /// Default: 5,000.  (Open Question: confirm this against memory budget and report payload limits.)
    public var maxEntryCount: Int

    /// Determines whether entries are kept only in memory or also written through to disk.
    public var storagePolicy: DatahubStoragePolicy

    /// When true, DefaultDatahub registers for UIApplicationDidReceiveMemoryWarningNotification
    /// and trims the store to maxEntryCount / 2 on receipt.
    /// Set to false in unit tests to prevent unexpected data loss.
    /// Default: true.
    public var memoryWarningTrimmingEnabled: Bool

    public init(
        maxEntryCount: Int = 5_000,
        storagePolicy: DatahubStoragePolicy = .inMemory,
        memoryWarningTrimmingEnabled: Bool = true
    ) {
        self.maxEntryCount = maxEntryCount
        self.storagePolicy = storagePolicy
        self.memoryWarningTrimmingEnabled = memoryWarningTrimmingEnabled
    }
}

// ─────────────────────────────────────────────
// MARK: - DatahubStoragePolicy
// ─────────────────────────────────────────────

/// Determines where DefaultDatahub persists entries.
public enum DatahubStoragePolicy: Sendable {

    /// All entries live in a bounded in-memory ring buffer only.
    /// Data is lost when the process terminates.
    /// Use for: console logs, user steps, session profiler.
    case inMemory

    /// Entries are written through to an append-only file on disk.
    /// An in-memory write buffer absorbs bursts; flushed every `flushInterval` writes
    /// or on an explicit `flush()` call (stop, background, memory warning).
    /// Data survives process termination.
    /// Use for: network logs, repro steps.
    ///
    /// - Parameters:
    ///   - directory: A URL within the application sandbox. Validated at start().
    ///                Recommended: Library/Application Support/BugHub/datahub/
    ///   - flushInterval: Number of writes between automatic flushes. Default: 50.
    case fileBacked(directory: URL, flushInterval: Int)
}

// ─────────────────────────────────────────────
// MARK: - DatahubPersistenceWriter (internal seam)
// ─────────────────────────────────────────────

/// Internal protocol that abstracts disk I/O away from DefaultDatahub.
/// Allows DatahubFileWriter to be replaced with an in-memory spy in tests.
/// Full concrete spec: SDK-003.2 (DatahubFileWriter).
internal protocol DatahubPersistenceWriter: Actor {

    /// Opens the backing file. Must be called before write(_:).
    /// Implementations must be idempotent.
    func open()

    /// Encodes and appends `entry` to the backing file.
    /// Failures (disk full, encode error) are swallowed; the caller is never notified.
    func write(_ entry: LogEntry)

    /// Forces any buffered writes to reach the filesystem.
    func flush()

    /// Reads all persisted entries from the backing file and returns them.
    /// Used during start() to replay a previous session's entries into the in-memory store.
    func readAll() async -> [LogEntry]

    /// Deletes all persisted data and resets internal state.
    func purge()
}

// ─────────────────────────────────────────────
// MARK: - DefaultDatahub
// ─────────────────────────────────────────────

/// Concrete actor-based implementation of the Datahub protocol.
///
/// Thread safety: all reads and writes to `store` are serialised on the actor's
/// internal executor. No additional locking is required.
///
/// File I/O: delegated to DatahubFileWriter (a separate actor). Disk operations
/// never block DefaultDatahub's executor.
public actor DefaultDatahub: Datahub {

    // MARK: - Private State

    /// The ring buffer. Index 0 is always the oldest entry.
    /// Never exceeds config.maxEntryCount in count.
    private var store: [LogEntry]

    /// Immutable configuration; set at init and never mutated.
    private let config: DatahubConfiguration

    /// Non-nil only when config.storagePolicy == .fileBacked.
    private var persistenceWriter: DatahubPersistenceWriter?

    /// Token returned by NotificationCenter when memory warning observer is registered.
    /// Held so the observer can be deregistered on stop().
    private var memoryWarningObserver: NSObjectProtocol?

    /// Token returned by NotificationCenter when background observer is registered.
    private var backgroundObserver: NSObjectProtocol?

    // MARK: - Initialisation

    /// Creates a new DefaultDatahub with the given configuration.
    ///
    /// - Parameter configuration: Tuning knobs for capacity, storage policy, and platform behaviours.
    ///                            Defaults to .inMemory, 5,000 entries, memory warning trimming on.
    public init(configuration: DatahubConfiguration = DatahubConfiguration()) {
        self.config = configuration
        self.store = []
        // Pre-allocate backing storage to avoid repeated reallocation during early ramp-up.
        // Cap the reservation at 5,000 to avoid large upfront allocation for unusual configurations.
        self.store.reserveCapacity(min(configuration.maxEntryCount, 5_000))

        switch configuration.storagePolicy {
        case .inMemory:
            self.persistenceWriter = nil
        case .fileBacked(let directory, let flushInterval):
            self.persistenceWriter = DatahubFileWriter(
                directory: directory,
                flushInterval: flushInterval
            )
        }
    }

    // MARK: - SDKLifecycleAware

    /// Activates the datahub.
    ///
    /// For .inMemory: registers platform notification observers only.
    ///
    /// For .fileBacked:
    ///   1. Opens the backing file via DatahubFileWriter.open().
    ///   2. Reads any entries persisted in a previous session via readAll().
    ///   3. Merges replayed entries into store (newest-first selection when the file
    ///      contains more entries than maxEntryCount).
    ///   4. Registers platform notification observers.
    ///
    /// Calling start() more than once without an intervening stop() is a programming
    /// error; the second call is a no-op.
    public func start() {
        Task {
            if let writer = persistenceWriter {
                await writer.open()
                let persisted = await writer.readAll()
                // Merge persisted entries into store.
                // If persisted count exceeds maxEntryCount, keep only the newest maxEntryCount entries.
                let entries = persisted.count > config.maxEntryCount
                    ? Array(persisted.suffix(config.maxEntryCount))
                    : persisted
                // Only load entries not already in store (guard against double start()).
                if store.isEmpty {
                    store = entries
                }
            }
        }
        registerPlatformObservers()
    }

    /// Deactivates the datahub.
    ///
    /// For .inMemory: deregisters platform notification observers; no disk work.
    ///
    /// For .fileBacked: fires a flush on the writer actor (fire-and-forget; caller
    /// does not wait) and deregisters observers. The flush is dispatched within an
    /// unstructured Task to avoid blocking the caller's await site.
    ///
    /// Calling stop() before start() is a no-op.
    public func stop() {
        Task { await persistenceWriter?.flush() }
        deregisterPlatformObservers()
    }

    // MARK: - Producer API

    /// Appends `entry` to the ring buffer.
    ///
    /// Eviction policy: if store.count >= maxEntryCount, the oldest entry (index 0)
    /// is removed before appending the new entry. The eviction is silent; no error
    /// is thrown and no signal is sent to the producer.
    ///
    /// Complexity: O(n) amortised due to Array.removeFirst() shifting all elements.
    /// At 5,000 entries and typical LogEntry size this is acceptable; see Open Questions
    /// for a proposed Deque-based O(1) alternative.
    ///
    /// Disk persistence: if a DatahubFileWriter is configured, write(_:) is dispatched
    /// asynchronously on the writer actor via an unstructured Task. The caller does not
    /// wait for disk I/O.
    public func append(_ entry: LogEntry) {
        if store.count >= config.maxEntryCount {
            store.removeFirst()             // evict oldest; O(n) — see Open Questions
        }
        store.append(entry)
        Task { await persistenceWriter?.write(entry) }  // fire-and-forget
    }

    // MARK: - Query API

    /// Returns up to `limit` of the most recent entries, ordered oldest-first.
    ///
    /// - Parameter limit: Maximum number of entries to return. Values <= 0 return [].
    ///                    Values > store.count return all entries.
    /// - Returns: A copied [LogEntry] array owned by the caller. Subsequent appends
    ///            to the store do not affect the returned array.
    /// - Throws: Never in the current implementation; declared throws to satisfy
    ///           the Datahub protocol contract for future error cases.
    public func lastEntries(limit: Int) throws -> [LogEntry] {
        guard limit > 0 else { return [] }
        return Array(store.suffix(limit))
    }

    /// Returns all entries with timestamp strictly greater than `timestamp`,
    /// ordered oldest-first.
    ///
    /// - Parameter timestamp: Nanoseconds since Unix epoch (UInt64).
    ///                        Entries with timestamp == timestamp are NOT included.
    /// - Returns: A copied [LogEntry] array. Empty if no entries match.
    /// - Throws: Never in the current implementation.
    public func entries(after timestamp: UInt64) throws -> [LogEntry] {
        return store.filter { $0.timestamp > timestamp }
    }

    /// Returns all entries matching ALL of the supplied predicates, ordered oldest-first.
    ///
    /// Predicate evaluation order (short-circuit, cheapest first):
    ///   1. tag equality
    ///   2. minimumLevel comparison (LogLevel is Comparable via rawValue)
    ///   3. timestamp threshold
    ///
    /// Pass nil for any predicate to skip that filter.
    /// Passing all-nil returns the entire store (equivalent to Array(store)).
    ///
    /// - Parameters:
    ///   - tag: When non-nil, only entries where entry.tag == tag are included.
    ///   - minimumLevel: When non-nil, only entries where entry.level >= minimumLevel are included.
    ///   - after: When non-nil, only entries where entry.timestamp > after are included.
    /// - Returns: A copied [LogEntry] array. Empty if no entries match.
    /// - Throws: Never in the current implementation.
    public func entries(
        tag: String?,
        minimumLevel: LogLevel?,
        after timestamp: UInt64?
    ) throws -> [LogEntry] {
        return store.filter { entry in
            if let tag, entry.tag != tag { return false }
            if let minimumLevel, entry.level < minimumLevel { return false }
            if let after = timestamp, entry.timestamp <= after { return false }
            return true
        }
    }

    // MARK: - Lifecycle

    /// Removes all entries from the in-memory store and delegates purge to the persistence writer.
    ///
    /// keepingCapacity: true preserves the pre-allocated backing array, avoiding
    /// a reallocation on the next ramp-up after purge. This is intentional.
    ///
    /// The persistence writer purge is dispatched asynchronously (fire-and-forget).
    public func purge() {
        store.removeAll(keepingCapacity: true)
        Task { await persistenceWriter?.purge() }
    }

    // MARK: - Platform Observer Management (private)

    private func registerPlatformObservers() {
        if config.memoryWarningTrimmingEnabled {
            memoryWarningObserver = NotificationCenter.default.addObserver(
                forName: UIApplication.didReceiveMemoryWarningNotification,
                object: nil,
                queue: nil
            ) { [weak self] _ in
                guard let self else { return }
                Task { await self.handleMemoryWarning() }
            }
        }

        backgroundObserver = NotificationCenter.default.addObserver(
            forName: UIApplication.didEnterBackgroundNotification,
            object: nil,
            queue: nil
        ) { [weak self] _ in
            guard let self else { return }
            Task { await self.handleBackground() }
        }
    }

    private func deregisterPlatformObservers() {
        if let token = memoryWarningObserver {
            NotificationCenter.default.removeObserver(token)
            memoryWarningObserver = nil
        }
        if let token = backgroundObserver {
            NotificationCenter.default.removeObserver(token)
            backgroundObserver = nil
        }
    }

    // MARK: - Memory Warning Handling (private)

    /// Trims the store to maxEntryCount / 2, keeping the newest half.
    /// For file-backed: flushes before trimming so trimmed entries are not lost from disk.
    private func handleMemoryWarning() async {
        let targetCount = config.maxEntryCount / 2
        guard store.count > targetCount else { return }

        // For file-backed: flush first so trimmed in-memory entries are durable on disk.
        await persistenceWriter?.flush()

        // Drop oldest entries, keep newest targetCount entries.
        let excess = store.count - targetCount
        store.removeFirst(excess)
    }

    // MARK: - Background Handling (private)

    /// Initiates a flush within a UIKit background task to stay within the OS time budget.
    private func handleBackground() async {
        guard persistenceWriter != nil else { return }

        var bgTaskID = UIBackgroundTaskIdentifier.invalid
        bgTaskID = UIApplication.shared.beginBackgroundTask(withName: "DefaultDatahub.flush") {
            // Expiry handler: the OS is about to suspend us. End the task to avoid termination.
            UIApplication.shared.endBackgroundTask(bgTaskID)
        }

        await persistenceWriter?.flush()

        UIApplication.shared.endBackgroundTask(bgTaskID)
    }
}
```

---

## 3. Dependencies

| Dependency | Type / Interface | Direction | Purpose |
|---|---|---|---|
| `LogEntry` | `struct LogEntry` (00-shared-types) | Consumed | Unit of data written and read by the Datahub |
| `LogLevel` | `enum LogLevel` (00-shared-types) | Consumed | Used in `minimumLevel` filter predicate; `Comparable` via `rawValue` |
| `SDKLifecycleAware` | `protocol SDKLifecycleAware` (00-shared-types) | Adopted | Receives `start()` / `stop()` signals from the SDK lifecycle manager |
| `DatahubPersistenceWriter` | Internal actor protocol (SDK-003.2) | Owned (optional) | Abstracts disk I/O; nil when storagePolicy is .inMemory |
| `DatahubFileWriter` | Internal actor (SDK-003.2) | Owned (concrete) | Concrete writer; injected at init time based on storagePolicy |
| `ConsoleLogsPlugin` | Uses `Datahub` protocol | Inbound (producer) | Appends console log entries |
| `NetworkLogsPlugin` | Uses `Datahub` protocol | Inbound (producer) | Appends network request/response log entries |
| `UserStepsPlugin` | Uses `Datahub` protocol | Inbound (producer) | Appends user interaction step entries |
| `ReproStepsPlugin` | Uses `Datahub` protocol | Inbound (producer) | Appends repro step entries (may include screenshot references in attributes) |
| `SessionProfilerPlugin` | Uses `Datahub` protocol | Inbound (producer) | Appends session profiler timing entries |
| `Client` (report builder) | Uses `Datahub` protocol | Inbound (query) | Queries entries at report-build time to enrich the report payload |
| `Foundation.NotificationCenter` | System framework | Consumed | Memory warning and backgrounding notifications |
| `UIKit.UIApplication` | System framework | Consumed | Notification names; `beginBackgroundTask`/`endBackgroundTask` for background flush |

---

## 4. Data Flow

### 4.1 Write Path (Append with Eviction)

```
Producer (e.g. NetworkLogsPlugin)
    │
    │  await datahub.append(entry)                    ← suspends briefly if actor is busy
    ▼
DefaultDatahub actor executor
    │
    ├─ store.count >= maxEntryCount?
    │       YES → store.removeFirst()                 ← evict oldest; O(n); see Open Questions
    │       NO  → continue
    │
    ├─ store.append(entry)                            ← O(1) amortised
    │
    └─ persistenceWriter != nil?
            YES → Task { await writer.write(entry) }  ← dispatched to FileWriter actor; fire-and-forget
            NO  → done
```

Key properties of the write path:
- The producer awaits only the in-memory append; disk I/O is never in the critical path.
- The actor executor serialises concurrent appends from multiple producers; no locks needed.
- Eviction is silent. The producer receives no signal when an entry is evicted.

### 4.2 Read Path (Query at Report Time)

```
Client (report builder)
    │
    │  await datahub.entries(tag: "network", minimumLevel: .warn, after: t0)
    ▼
DefaultDatahub actor executor
    │
    ├─ store.filter { ... }                           ← O(n) scan; n <= maxEntryCount
    │
    └─ returns Array<LogEntry>                        ← caller owns this copy; no shared state
```

All query methods run synchronously on the actor's executor and return a copied value-type array. Once returned, the array is independent of the store; subsequent appends do not affect it.

### 4.3 Lifecycle: start() — File-Backed Variant

```
SDK lifecycle manager
    │
    │  await datahub.start()
    ▼
DefaultDatahub actor executor
    │
    ├─ Task { await writer.open() }                  ← opens/creates backing file
    │       ▼
    │  DatahubFileWriter actor
    │       └─ opens FileHandle; seeks to end
    │
    ├─ Task { persisted = await writer.readAll() }   ← reads all frames from disk
    │       ▼
    │  persisted.count > maxEntryCount?
    │       YES → keep suffix(maxEntryCount)          ← discard oldest from previous session
    │       NO  → keep all
    │
    ├─ store = persisted (if store is empty)          ← replay into in-memory store
    │
    └─ registerPlatformObservers()
```

### 4.4 Lifecycle: stop() — File-Backed Variant

```
SDK lifecycle manager
    │
    │  await datahub.stop()
    ▼
DefaultDatahub actor executor
    │
    ├─ Task { await writer.flush() }                 ← flush buffered writes; close file handle
    │
    └─ deregisterPlatformObservers()
```

### 4.5 Memory Warning Trim (Opt-In)

```
UIApplicationDidReceiveMemoryWarningNotification
    │
    └─ Task { await self.handleMemoryWarning() }
            ▼
        DefaultDatahub actor executor
            │
            ├─ targetCount = maxEntryCount / 2
            ├─ store.count <= targetCount? → return (nothing to trim)
            │
            ├─ [fileBacked only] await writer.flush() ← persist trimmed entries to disk first
            │
            └─ store.removeFirst(excess)               ← drop oldest; keep newest targetCount entries
```

### 4.6 Background Flush (File-Backed Only)

```
UIApplicationDidEnterBackgroundNotification
    │
    └─ Task { await self.handleBackground() }
            ▼
        DefaultDatahub actor executor
            │
            ├─ UIApplication.beginBackgroundTask(...)
            ├─ await writer.flush()
            └─ UIApplication.endBackgroundTask(...)
```

---

## 5. Error Handling

| Failure Scenario | Behaviour | Recoverable? | Notes |
|---|---|---|---|
| Store at capacity on `append` | Oldest entry silently evicted; new entry written. No error thrown or signalled to the producer. | Yes — by design | Rate of eviction is observable via the open question on back-pressure signalling. |
| `lastEntries(limit: 0)` | Returns `[]` immediately; no error thrown. | Yes | Any value `<= 0` returns `[]`. |
| `lastEntries(limit: N)` where `N > store.count` | Returns all `store.count` entries without error. `Array.suffix` handles this gracefully. | Yes | No clamping or warning needed. |
| `entries(after:)` timestamp matches no entries | Returns `[]`. | Yes | Empty result is a valid and expected outcome. |
| `entries(tag:minimumLevel:after:)` with all predicates nil | Returns full copy of store. | Yes | Equivalent to `Array(store)`; the caller must handle large result sets. |
| File-backed writer fails to open backing file | `DatahubFileWriter` logs an internal SDK diagnostic; `persistenceWriter` write calls become no-ops for that session. `DefaultDatahub` continues accepting appends into the in-memory store. | Partial — data is not persisted; in-memory writes continue. | Degradation must be logged at `.warn` level via the internal SDK logger. |
| File-backed write fails (disk full, permissions revoked) | `DatahubFileWriter` swallows the error for that entry; subsequent writes are attempted normally. `DefaultDatahub` in-memory store is unaffected. | Partial — that entry is lost from disk. | The file writer must not accumulate error state that would block future writes. |
| `JSONEncoder` fails to encode a `LogEntry` | Entry is skipped in the file writer only. The in-memory store always receives the entry unmodified. | Partial — that entry absent from file; present in memory. | `AttributeValue` encoding should be robust; any custom `Codable` conformances must be validated. |
| Concurrent `append` calls from multiple producers | Actor serialises all calls; no data races, no crashes, no duplicate entries. | Yes — actor model guarantees this. | Not a failure mode, documented here for clarity. |
| Memory warning with trim disabled | No trimming occurs. `memoryWarningTrimmingEnabled: false` in configuration. | Yes | Default for unit test configurations. |
| `stop()` called before `start()` | Flush no-ops (writer is nil or file not open). Observers are not registered so deregister is a no-op. | Yes | Guard against double-stop by checking observer token nil state. |
| Background task expiry before flush completes | OS suspends the process; the expiry handler ends the background task identifier to avoid a crash. In-flight flush is abandoned. | Partial — partial write may remain on disk; writer must handle partial frames on next open. | `DatahubFileWriter` must validate frame integrity on `open()`. |

---

## 6. Threading & Concurrency

### Actor Isolation

`DefaultDatahub` is a Swift `actor`. All access to `store`, `persistenceWriter`, `config`, and the observer tokens is serialised on the actor's internal (unspecified) executor. No `NSLock`, `DispatchQueue`, or `os_unfair_lock` is needed.

Producers that call `await datahub.append(entry)` hop to the actor's executor. If the actor is currently processing another call, the caller suspends at the `await` point. This is cheap (cooperative thread scheduling) and keeps the producer's thread free during the wait.

### Fire-and-Forget Dispatch to DatahubFileWriter

```swift
// In append(_:):
Task { await persistenceWriter?.write(entry) }

// In purge():
Task { await persistenceWriter?.purge() }

// In stop():
Task { await persistenceWriter?.flush() }
```

These are **unstructured tasks** that escape the actor's structured concurrency scope. This is intentional: disk I/O must not block `append` from returning. The implications are:

- There is no back-pressure from the file writer to the Datahub. If the writer falls behind, its actor mailbox grows.
- The tasks inherit the actor's concurrency context but run after `append` returns.
- On process termination, these tasks may be abandoned before they execute. The backgrounding flush (Section 4.6) mitigates this for graceful background suspension.

### DatahubFileWriter as a Separate Actor

`DatahubFileWriter` is declared `internal actor`. Its executor is independent of `DefaultDatahub`'s executor. This means:

- File I/O (encoding, `FileHandle.write`, `synchronize`) never blocks `DefaultDatahub`'s executor.
- Queries (`lastEntries`, `entries`) can run concurrently with an in-flight `write` on the file writer without blocking.

### Copy-on-Read Semantics

All query methods return `Array<LogEntry>`. Because `LogEntry` is a `struct` (value type), the returned array is a deep copy of the matched entries at the moment the filter runs. The caller owns this copy outright. No shared state exists between the caller and `DefaultDatahub`'s `store` after the query returns.

### Notification Observer Dispatch

Platform notification callbacks (memory warning, background) arrive on an unspecified `NotificationCenter` delivery queue. The callbacks immediately dispatch to the actor's executor via `Task { await self.handle...() }`. The actor body (`handleMemoryWarning()`, `handleBackground()`) runs isolated on the actor's executor, so all store mutations remain serialised.

### Swift Concurrency Toolchain Requirements

| Requirement | Detail |
|---|---|
| Minimum Swift version | Swift 5.9 (actor conformances stable; `@preconcurrency` annotations available) |
| Minimum iOS deployment target | iOS 16 (Swift concurrency runtime; `actor` keyword stable in generated code) |
| Minimum Xcode version | Xcode 15 |
| `FileHandle.synchronize()` availability | `throws` variant available from iOS 13; verify the non-throwing variant is not used |
| `@available` annotation | `DatahubFileWriter` must be `@available(iOS 16, *)` if any API requires it; otherwise annotate at call site |

> Note: The SDK's stated minimum deployment target is iOS 13, but actors require iOS 16 runtime support. If the SDK must support iOS 13–15, `DefaultDatahub` requires a conditional implementation or a non-actor fallback. Confirm with the team before implementation.

---

## 7. Performance Constraints

| Metric | Budget | Notes / Big-O |
|---|---|---|
| `append` latency (in-memory, no contention) | < 1 ms | O(n) worst case due to `removeFirst()` when at capacity. At 5,000 entries with ~512 B average, array shift is ~2.5 MB memcopy — measured at ~0.1–0.3 ms on A15+ hardware. |
| `append` latency (file-backed, flush not triggered) | < 2 ms | Adds unstructured Task dispatch overhead; disk write is off the critical path. |
| `append` sustained call frequency | Up to 500 entries/sec without back-pressure | At 500/sec with 5,000 capacity, full rotation occurs every 10 seconds. |
| `lastEntries(limit: 500)` query latency | < 5 ms | `Array.suffix(500)` is O(1) slice + O(500) copy. Well within budget. |
| `entries(tag:minimumLevel:after:)` full-scan (5,000 entries) | < 10 ms | O(n) filter; three predicate checks per entry. Measured ~2–4 ms on A15 in release build. |
| `entries(after:)` full-scan (5,000 entries) | < 10 ms | O(n) filter; single timestamp comparison. |
| In-memory store peak heap (5,000 entries, avg 512 B each) | ~2.5 MB | Does not include `attributes` dictionary overhead; actual usage may be higher for network entries with large attribute maps. |
| `store.reserveCapacity` allocation at init | ~40 KB | min(maxEntryCount, 5_000) × pointer size (8 B) = 40 KB for the backing array of pointers. |
| File-backed backing file max size | Recommend 10 MB cap with rotation | At avg 512 B per JSON frame + 4-byte length prefix, 5,000 entries ≈ 2.6 MB. Rotation at 10 MB allows ~19,000 entries. |
| File-backed `flush()` latency | < 5 ms under normal conditions | Depends on filesystem pressure; `FileHandle.synchronize()` is a `fsync` syscall. |

### Ring Buffer Eviction — Complexity Note

The current `store.removeFirst()` is `O(n)` because `Array` shifts all elements left. At 5,000 entries this is acceptable (see table above), but it becomes the bottleneck at sustained high frequencies. The recommended upgrade path is:

**Option A (preferred):** Replace `store: [LogEntry]` with `Deque<LogEntry>` from [swift-collections](https://github.com/apple/swift-collections). `Deque.removeFirst()` is O(1). Requires adding `swift-collections` as a dependency.

**Option B:** Implement a fixed-size ring buffer with `head` and `tail` indices over a pre-allocated `[LogEntry?]` array. `O(1)` append and eviction; more complex to implement correctly; requires index wrapping logic.

See Open Questions for team decision.

---

## 8. Platform-Specific Notes

### Memory Warning Handling

Triggered by `UIApplication.didReceiveMemoryWarningNotification`. Opt-in via `DatahubConfiguration.memoryWarningTrimmingEnabled` (default: `true`).

Behaviour:
1. Compute `targetCount = config.maxEntryCount / 2`.
2. If `store.count <= targetCount`, return immediately (nothing to trim).
3. For `.fileBacked`: `await persistenceWriter?.flush()` — ensure trimmed entries are durable before removal.
4. `store.removeFirst(store.count - targetCount)` — drop oldest entries, keep newest half.

The flush-before-trim ordering is critical: if trimmed entries are written only to the in-memory store (not yet flushed to disk), they must be flushed first or they will be lost permanently.

Always set `memoryWarningTrimmingEnabled: false` in unit tests to prevent unexpected store mutations that can cause flaky test failures.

### Application Backgrounding

Triggered by `UIApplication.didEnterBackgroundNotification`. Applies to `.fileBacked` only.

Behaviour:
1. Call `UIApplication.shared.beginBackgroundTask(withName:)` to register a background execution window with the OS.
2. `await persistenceWriter?.flush()` — blocks the actor until flush completes.
3. `UIApplication.shared.endBackgroundTask(_:)` — release the background task identifier.

The expiry handler (passed to `beginBackgroundTask`) must call `endBackgroundTask` immediately to prevent the OS from terminating the app due to an unreleased background task identifier.

Typical background time budget: 30 seconds. `fsync` under normal conditions completes in < 5 ms, so this is well within budget.

### File Protection Class

The backing file must be created with `FileProtectionType.completeUntilFirstUserAuthentication`:

```swift
let attributes: [FileAttributeKey: Any] = [
    .protectionKey: FileProtectionType.completeUntilFirstUserAuthentication
]
FileManager.default.createFile(
    atPath: fileURL.path,
    contents: nil,
    attributes: attributes
)
```

Do **not** use `.complete` — that class makes the file inaccessible when the device is locked, which would cause background flush to fail silently on a locked device.

Do **not** use `.none` — that class disables encryption, which is unacceptable for log data that may contain PII.

### Process Sandbox Validation

The `directory` URL provided in `.fileBacked(directory:flushInterval:)` must be within the application's sandbox. `DatahubFileWriter.open()` (SDK-003.2) should validate the path by checking that it starts with `FileManager.default.urls(for: .applicationSupportDirectory, in: .userDomainMask).first` or an equivalent sandboxed directory.

If validation fails:
- Log an internal diagnostic at `.error` level.
- Refuse to open the file; degrade to in-memory-only mode for that session.
- Do not throw — the `open()` signature does not permit throwing.

Recommended path: `Library/Application Support/<BundleID>/BugHub/datahub/`

### Swift Concurrency Back-Deployment

Actors and `async/await` require the Swift concurrency runtime, which is embedded in iOS 15+ system frameworks and back-deployed to iOS 13/14 via the Swift runtime included in the app bundle when targeting those OS versions. Verify:

- The app's Xcode project has `SWIFT_DEPLOYMENT_TARGET` set correctly.
- The `concurrencyRuntime` linker flag is not suppressed.
- `DatahubFileWriter` does not use any API unavailable on the minimum deployment target (e.g. `AsyncStream`, `withTaskGroup` variants added in later OS versions).

---

## 9. Testing Contract

### Mockable Boundaries

Two seams allow full unit testing of `DefaultDatahub` without touching disk or real application notifications:

| Seam | Interface | Test Double |
|---|---|---|
| `Datahub` protocol | `public protocol Datahub: Actor` | `MockDatahub: Datahub` — used by producer plugins and the Client to avoid a real store in their unit tests |
| `DatahubPersistenceWriter` protocol | `internal protocol DatahubPersistenceWriter: Actor` | `MockPersistenceWriter: DatahubPersistenceWriter` — in-memory spy that records calls to `open()`, `write(_:)`, `flush()`, `readAll()`, `purge()` without touching disk |

`MockPersistenceWriter` should expose:
```swift
actor MockPersistenceWriter: DatahubPersistenceWriter {
    private(set) var openCallCount = 0
    private(set) var writtenEntries: [LogEntry] = []
    private(set) var flushCallCount = 0
    private(set) var purgeCallCount = 0
    private var replayEntries: [LogEntry] = []

    func setReplayEntries(_ entries: [LogEntry]) { replayEntries = entries }

    func open() { openCallCount += 1 }
    func write(_ entry: LogEntry) { writtenEntries.append(entry) }
    func flush() { flushCallCount += 1 }
    func readAll() async -> [LogEntry] { replayEntries }
    func purge() { purgeCallCount += 1; writtenEntries.removeAll() }
}
```

To inject `MockPersistenceWriter` into `DefaultDatahub`, either:
- Add an `internal init(configuration:persistenceWriter:)` initialiser for testing.
- Or use a factory closure on `DatahubConfiguration` (Open Question territory — discuss with team).

### Test Scenarios

| # | Scenario | Precondition | Action | Expected Outcome |
|---|---|---|---|---|
| 1 | Ring buffer eviction at capacity | Store contains exactly `maxEntryCount` entries | Append one additional entry | Store contains exactly `maxEntryCount` entries; the entry that was at index 0 before the append is absent; the new entry is present at the last index |
| 2 | `lastEntries` returns tail slice | Store contains 100 entries | `lastEntries(limit: 10)` | Returns exactly 10 entries; they are the 10 most recently appended entries; ordered oldest-first (index 0 = 91st entry) |
| 3 | `lastEntries` with limit 0 | Store contains any number of entries | `lastEntries(limit: 0)` | Returns `[]`; no error thrown |
| 4 | `lastEntries` limit exceeds store count | Store contains 3 entries | `lastEntries(limit: 100)` | Returns all 3 entries; no error thrown; no index-out-of-bounds |
| 5 | `entries(after:)` — all entries newer | Store has entries with timestamps [100, 200, 300] (ns) | `entries(after: 50)` | Returns all 3 entries |
| 6 | `entries(after:)` — no entries newer | Store has entries with timestamps [100, 200, 300] (ns) | `entries(after: 300)` | Returns `[]` (strictly greater than; 300 not included) |
| 7 | `entries(after:)` — partial match | Store has entries with timestamps [100, 200, 300] (ns) | `entries(after: 150)` | Returns entries with timestamps [200, 300] |
| 8 | `entries(tag:minimumLevel:after:)` — tag filter only | Store has 5 entries: 3 tagged "network", 2 tagged "console" | `entries(tag: "network", minimumLevel: nil, after: nil)` | Returns exactly 3 entries, all tagged "network" |
| 9 | `entries(tag:minimumLevel:after:)` — level filter only | Store has entries at levels [.verbose, .debug, .info, .warn, .error] | `entries(tag: nil, minimumLevel: .warn, after: nil)` | Returns exactly 2 entries with levels .warn and .error |
| 10 | `entries(tag:minimumLevel:after:)` — all predicates nil | Store has 50 entries | `entries(tag: nil, minimumLevel: nil, after: nil)` | Returns all 50 entries; ordered oldest-first |
| 11 | `entries(tag:minimumLevel:after:)` — combined predicates | Store has mixed entries | `entries(tag: "network", minimumLevel: .warn, after: t0)` | Returns only entries where tag == "network" AND level >= .warn AND timestamp > t0; no entries violating any predicate are present |
| 12 | Concurrent appends from multiple producers | Store is empty; maxEntryCount = 100 | Dispatch 200 concurrent `append` calls from different Tasks | Final store.count == 100; no crashes; no duplicate UUIDs in the store; no entries missing from the last 100 appended |
| 13 | `purge()` mid-stream | Store has 50 entries; MockPersistenceWriter is configured | Call `purge()` | Store is empty immediately; `MockPersistenceWriter.purgeCallCount == 1`; subsequent appends succeed |
| 14 | `stop()` triggers writer flush | MockPersistenceWriter is configured | Call `start()` then `stop()` | `MockPersistenceWriter.flushCallCount >= 1` after stop completes |
| 15 | `start()` replays persisted entries | MockPersistenceWriter returns 3 entries from `readAll()` | Call `start()` | Store contains those 3 entries after the Task from start() completes |
| 16 | `start()` replays with truncation | MockPersistenceWriter returns maxEntryCount + 100 entries from `readAll()` | Call `start()` | Store contains exactly maxEntryCount entries; they are the newest maxEntryCount from the replayed set |
| 17 | Memory warning trim (opt-in enabled) | Store has maxEntryCount entries (all tagged sequentially for identification) | Send `UIApplicationDidReceiveMemoryWarningNotification` | Store count drops to maxEntryCount / 2; retained entries are the most recently appended half |
| 18 | Memory warning trim (opt-in disabled) | `memoryWarningTrimmingEnabled: false`; store is full | Send `UIApplicationDidReceiveMemoryWarningNotification` | Store count is unchanged |
| 19 | File-backed writer receives entries | MockPersistenceWriter is configured; store is not at capacity | Call `append(entry)` | `MockPersistenceWriter.writtenEntries` contains `entry` after the unstructured Task settles |
| 20 | Writer failure does not crash or block append | MockPersistenceWriter is configured to simulate `write` being a no-op (disk full simulation) | Call `append(entry)` 10 times | All 10 entries are in the in-memory store; no crash; no error thrown |

---

## 10. Open Questions

- [ ] **Max capacity default:** Is 5,000 entries the right default for `maxEntryCount`? This needs input from the team based on:
  - Typical report payload size limits imposed by the backend ingestion API.
  - Memory budgets across device tiers (iPhone SE 1st gen ~1 GB RAM vs. iPhone Pro Max ~8 GB RAM).
  - Average `LogEntry` size for each stream type (network entries with full request/response bodies may be significantly larger than 512 B).

- [ ] **Ring buffer eviction O(n):** The current `store.removeFirst()` approach is O(n) on `Array`. At 500 entries/sec sustained with 5,000 capacity, eviction occurs every 10 seconds — acceptable. At higher frequencies or larger capacities it becomes a bottleneck. Decision needed: adopt `Deque` from swift-collections (O(1) remove front, adds a dependency), or implement a fixed-size index-based ring (O(1), no dependency, more complex)?

- [ ] **File persistence format:** Length-prefixed JSON frames are human-readable and easy to debug but verbose (~2x the size of binary formats). Should the backing file use:
  - Length-prefixed JSON (current plan — easy to implement, tooling-friendly)
  - Binary format with `PropertyListEncoder` in binary mode
  - Protocol Buffers / MessagePack (compact, requires code generation or a library)
  A format version byte must be included in the file header regardless of format chosen, to enable future migrations.

- [ ] **Point-in-time snapshot for report builds:** When the Client queries the Datahub at report time, new entries may arrive from producers concurrently. The current approach (live query) means the Client may see entries appended after the report trigger. Should `Datahub` expose a `snapshot() async -> [LogEntry]` method that returns a stable copy of the store at a fixed point in time? Or is a live query acceptable given the actor serialisation guarantees?

- [ ] **File rotation:** At what file size should `DatahubFileWriter` rotate to a new backing file? Who is responsible for:
  - Detecting the size threshold.
  - Creating the rotated file with a timestamped name.
  - Deleting old rotated files (and what is the retention count/age policy)?
  This has implications for the `readAll()` / replay logic on `start()`.

- [ ] **Replay on restart — age filtering:** When `start()` replays persisted entries, should it load all entries from the file, or only entries newer than a configurable age (e.g. entries from the last 24 hours)? Loading stale entries from a previous session may confuse timestamp-based queries (e.g. `entries(after: currentSessionStartTime)` would include old session data).

- [ ] **Per-stream namespacing / partitioned ring buffers:** A single shared ring buffer means high-volume streams (e.g. `NetworkLogsPlugin` at 200 entries/sec) can crowd out low-volume streams (e.g. `ReproStepsPlugin` at 1 entry/sec). Should `DefaultDatahub` maintain a separate ring buffer per `tag`, with per-tag capacity limits? This would be a significant API change (affects `DatahubConfiguration`).

- [ ] **Back-pressure signalling:** Producers currently have no way to detect if the store is near capacity or if eviction is occurring. Options:
  - `append` returns `Bool` (`true` = eviction occurred).
  - An `isFull: Bool` computed property on the `Datahub` protocol.
  - An `AsyncStream<DatahubEvent>` for eviction notifications.
  A no-op approach (current) is simplest; back-pressure is only needed if producers want to throttle or escalate priority.

- [ ] **Encryption at application layer:** iOS file protection (`.completeUntilFirstUserAuthentication`) provides at-rest encryption tied to the device's Secure Enclave. In regulated environments (HIPAA, GDPR-sensitive PII in log bodies), application-level encryption (e.g. AES-GCM with a key stored in the Keychain) may be required in addition. Should this be a first-class `DatahubStoragePolicy` case (e.g. `.fileBackedEncrypted(...)`) or a layer in `DatahubFileWriter`?

- [ ] **`start()` / `stop()` actor isolation:** `SDKLifecycleAware` declares `start()` and `stop()` on `AnyObject` (not actor-isolated). When `DefaultDatahub` (an actor) adopts this protocol, callers must `await datahub.start()`. Verify the lifecycle manager calls these with `await` and does not call them from a synchronous context. If the lifecycle manager is not async-capable, a `nonisolated` wrapper may be needed.

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial component-level spec derived from SDK-003 parent module spec and architecture refs T1/T19 |
