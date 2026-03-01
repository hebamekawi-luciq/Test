# Module Spec: Datahub (Data Aggregation)

> **Spec ID:** SDK-003
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** T1 (Logs Hub Contract), T19 (Logs Hub Implementation)

---

## 1. Responsibility

**Does:** Provides a unified, thread-safe, bounded store for all stream-like log data produced by SDK plugins. Accepts fire-and-forget writes from producers and exposes structured query APIs to the Client at report-build time. Optionally persists entries to disk via a pluggable file writer.

**Does not:** Transform, parse, or interpret the content of log entries; route data to external services; emit telemetry metrics (that is the responsibility of the separate Telemetry Hub); apply back-pressure to producers.

---

## 2. Component Index

| Spec ID | Component | File | Status |
|---|---|---|---|
| SDK-003.1 | DefaultDatahub actor + DatahubConfiguration + DatahubStoragePolicy | [data-aggregation/default-datahub.md](data-aggregation/default-datahub.md) | Draft |
| SDK-003.2 | DatahubPersistenceWriter protocol + DatahubFileWriter actor | [data-aggregation/datahub-file-writer.md](data-aggregation/datahub-file-writer.md) | Draft |

---

## 3. Public Interface (Protocol Level)

```swift
/// Central aggregation point for all SDK stream-like log data.
/// Designed as an actor to guarantee serial, thread-safe access to the underlying store.
public protocol Datahub: Actor, SDKLifecycleAware {

    /// Appends a log entry to the store. Fire-and-forget; the caller does not await a result.
    /// Oldest entries are silently dropped when the store is at capacity.
    func append(_ entry: LogEntry)

    /// Returns up to `limit` of the most recent entries, ordered oldest-first.
    func lastEntries(limit: Int) throws -> [LogEntry]

    /// Returns all entries with a timestamp strictly greater than `timestamp`, ordered oldest-first.
    func entries(after timestamp: UInt64) throws -> [LogEntry]

    /// Returns all entries matching ALL of the supplied predicates, ordered oldest-first.
    /// Pass `nil` for any predicate to skip that filter.
    func entries(
        tag: String?,
        minimumLevel: LogLevel?,
        after timestamp: UInt64?
    ) throws -> [LogEntry]

    /// Removes all entries from the store and resets internal state.
    func purge()
}

/// Tuning knobs injected at construction time.
public struct DatahubConfiguration: Sendable {

    /// Maximum number of entries retained across all streams.
    /// When the store reaches this count, the oldest entry is evicted before the new one is written.
    public var maxEntryCount: Int

    /// Selects the backing storage strategy.
    public var storagePolicy: DatahubStoragePolicy

    public init(
        maxEntryCount: Int = 5_000,
        storagePolicy: DatahubStoragePolicy = .inMemory
    )
}

/// Defines where the Datahub persists entries.
public enum DatahubStoragePolicy: Sendable {

    /// All entries live in a bounded in-memory ring buffer. Data is lost on process termination.
    case inMemory

    /// Entries are written through to an append-only file on disk after every `flushInterval` writes.
    /// A bounded in-memory write buffer is maintained to absorb bursts.
    case fileBacked(directory: URL, flushInterval: Int)
}
```

---

## 4. Module Dependencies

| Role | Dependency | Direction | Purpose |
|---|---|---|---|
| Producer | `ConsoleLogsPlugin` | Inbound | Appends console log entries |
| Producer | `NetworkLogsPlugin` | Inbound | Appends network request/response entries |
| Producer | `UserStepsPlugin` | Inbound | Appends user interaction step entries |
| Producer | `ReproStepsPlugin` | Inbound | Appends repro step entries |
| Producer | `SessionProfilerPlugin` | Inbound | Appends session profiler timing entries |
| Consumer | `Client` (report builder) | Inbound (query) | Queries entries at report-build time |

Shared-type dependencies (`LogEntry`, `LogLevel`, `SDKLifecycleAware`) are defined in `00-shared-types`.

---

## 5. Key Data Flows

### Write path

1. A producer plugin captures an event and constructs a `LogEntry` with an appropriate `tag` and `level`.
2. The plugin calls `append(_:)` on the `Datahub` actor — the call is dispatched to the actor's serial executor.
3. The store is checked against `maxEntryCount`; if at capacity, the oldest entry is evicted.
4. The new entry is appended to the in-memory store.
5. If `storagePolicy` is `.fileBacked`, the entry is dispatched asynchronously to the persistence writer. The producer does not wait for disk I/O.

### Read path (report time)

1. The `Client` begins building a report payload and needs to enrich it with recent log data.
2. The Client calls one of the query methods (`lastEntries`, `entries(after:)`, or `entries(tag:minimumLevel:after:)`) on the `Datahub` actor.
3. The actor filters the in-memory store on its serial executor, applying all non-nil predicates.
4. A copied `[LogEntry]` array is returned to the Client, which owns the copy and processes it off-actor.

---

## 6. Design Decisions

- **Actor isolation:** `Datahub` conforms to `Actor` so all store mutations and reads are automatically serialised without manual locking.
- **Bounded ring buffer:** A fixed `maxEntryCount` ceiling prevents unbounded memory growth; oldest-first eviction keeps the most recent (highest-signal) data.
- **Fire-and-forget file I/O:** Disk writes are dispatched asynchronously to a separate `DatahubPersistenceWriter` actor so file I/O never stalls the producer's `append` call.
- **Append-only producer API:** Producers have no access to read or remove entries, enforcing a clean separation between write and query concerns.
- **`inMemory` as default:** Avoids any file-system side effects in the common case; opt-in to `.fileBacked` only for crash-recovery-sensitive streams.

---

## 7. Open Questions

- [ ] **Max capacity default:** Is 5,000 entries the right default for `maxEntryCount` given typical report payload limits and memory budgets across device tiers?
- [ ] **Per-stream namespacing:** Should the store be partitioned by `tag` (a separate ring buffer per stream) so a high-volume stream (network) cannot crowd out a low-volume stream (repro steps)?
- [ ] **Snapshot consistency:** When the Client queries at report time, entries may still be arriving. Should `Datahub` expose a `snapshot() -> [LogEntry]` method that returns a stable point-in-time copy?
- [ ] **Back-pressure signal:** Should `append` return a `Bool` indicating whether eviction occurred, or expose an `isFull: Bool` property, so producers can optionally throttle themselves?
- [ ] **Ring buffer data structure:** Is a plain `Array` with `removeFirst()` (O(n)) acceptable, or should the implementation require a `Deque` or fixed-index ring buffer to keep eviction O(1)?

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial draft from architecture docs |
| 2026-03-01 | Claude (draft) | Rewritten as high-level module overview; implementation detail moved to SDK-003.1 and SDK-003.2 |
