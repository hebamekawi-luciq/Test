# Component Spec: DatahubFileWriter

> **Spec ID:** SDK-003.2
> **Parent Module:** SDK-003 (Data Aggregation)
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** T1 (Logs Hub Contract), T19 (Logs Hub Implementation) — file persistence subsystem

---

## 1. Responsibility

**Does:**
- Provides the single, canonical file-backed persistence layer for `DefaultDatahub` when configured with `DatahubStoragePolicy.fileBacked`.
- Writes `LogEntry` values to a single append-only binary file (`datahub.log`) using length-prefixed JSON frames, ensuring that every entry can be unambiguously delimited during replay without requiring delimiter escaping.
- Flushes OS write buffers to disk automatically every `flushInterval` writes, and on any explicit `flush()` call, to balance write throughput against crash-recovery durability.
- Reads back all persisted entries from the file on startup via `readAll()`, allowing `DefaultDatahub` to replay entries from a prior process into its in-memory store.
- Exposes a `purge()` operation to truncate the backing file to zero bytes and reset all counters, used when `DefaultDatahub.purge()` is called.
- Implements `DatahubPersistenceWriter` — the internal protocol seam that allows tests to substitute a mock writer without touching disk.

**Does not:**
- Make any decisions about which entries are stored, filtered, or evicted. All policy decisions (capacity, ordering, filtering) belong to `DefaultDatahub`.
- Rotate or manage multiple log files. There is always exactly one file: `datahub.log`. File rotation policy is deferred (see §10).
- Encrypt log entries at the application level beyond the iOS file protection class applied at file creation.
- Export, transmit, or process entries in any way. It is a pure persistence subsystem; reading the data out is a reporting concern handled by `DefaultDatahub` and the `Client` (SDK-005).
- Accept calls from any caller other than `DefaultDatahub`. It is `internal` and not part of any public API surface.

---

## 2. Public Interface

```swift
import Foundation

// MARK: - DatahubPersistenceWriter (internal protocol)

/// Internal seam for file-backed persistence. All conforming types must be actors
/// so that callers can safely dispatch fire-and-forget writes from any context.
///
/// Only `DefaultDatahub` should hold a reference to a `DatahubPersistenceWriter`.
internal protocol DatahubPersistenceWriter: Actor {

    /// Opens (or creates) the backing store and prepares it for writing.
    /// Must be called once before any `write(_:)` calls. Subsequent calls
    /// are undefined behavior and implementations may ignore them.
    func open()

    /// Persists a single log entry. Fire-and-forget — callers do not await a result.
    /// If the backing store is unavailable, the entry is silently skipped.
    func write(_ entry: LogEntry)

    /// Flushes OS write buffers to disk. Idempotent; safe to call at any time.
    func flush()

    /// Truncates the backing store to zero bytes and resets internal counters.
    func purge()
}

// MARK: - DatahubFileWriter (internal concrete actor)

/// Writes log entries to a single append-only binary file under `directory`.
///
/// File format:
///   Entries are stored as length-prefixed JSON frames (see §4 for the binary
///   layout diagram). Each frame consists of a 4-byte big-endian `UInt32` length
///   followed by the JSON-encoded `LogEntry` payload of that many bytes.
///
/// Flush behaviour:
///   `writeCount` is incremented on every successful `write(_:)` call. When
///   `writeCount >= flushInterval`, `flush()` is called automatically, which
///   invokes `FileHandle.synchronize()` and resets `writeCount` to 0.
///   An explicit `flush()` also resets the counter.
///
/// Actor isolation:
///   All mutable state — `fileHandle`, `writeCount`, `encoder` — is isolated to
///   this actor's executor. `FileHandle` is NOT thread-safe; actor isolation
///   guarantees serial access without additional locking.
///
/// Lifecycle owner: `DefaultDatahub` only.
internal actor DatahubFileWriter: DatahubPersistenceWriter {

    // MARK: Stored Properties

    /// The directory in which `datahub.log` is created.
    /// Provided by `DefaultDatahub` at init; typically
    /// `Library/Application Support/luciq/datahub/`.
    private let directory: URL

    /// Number of `write(_:)` calls between automatic `flush()` invocations.
    /// Configured by `DefaultDatahub`. Recommended default: 10.
    private let flushInterval: Int

    /// Number of writes since the last flush. Reset to 0 by every `flush()` call.
    private var writeCount: Int = 0

    /// Open file handle for the backing file. `nil` until `open()` succeeds, or
    /// after an unrecoverable I/O error.
    private var fileHandle: FileHandle?

    /// Reused across all `write(_:)` calls. Actor-isolated; no locking needed.
    private let encoder = JSONEncoder()

    // MARK: Initializer

    /// Creates a new writer. No file I/O is performed until `open()` is called.
    ///
    /// - Parameters:
    ///   - directory: Directory URL under which `datahub.log` will be created.
    ///                Must be within the app's sandbox. Validated at `open()`.
    ///   - flushInterval: Number of writes between automatic `synchronize()` calls.
    ///                    Must be > 0; unchecked precondition.
    init(directory: URL, flushInterval: Int)

    // MARK: DatahubPersistenceWriter

    /// Creates `datahub.log` if it does not already exist, opens a `FileHandle`
    /// for appending, and seeks to the end of the file.
    ///
    /// Full implementation — see §4 for the annotated step-by-step flow:
    ///
    /// ```swift
    /// func open() {
    ///     let fileURL = directory.appendingPathComponent("datahub.log", isDirectory: false)
    ///     if !FileManager.default.fileExists(atPath: fileURL.path) {
    ///         FileManager.default.createFile(atPath: fileURL.path, contents: nil)
    ///         // Set file protection and iCloud exclusion immediately after creation:
    ///         try? fileURL.setResourceValues({
    ///             var rv = URLResourceValues()
    ///             rv.fileProtection = .completeUntilFirstUserAuthentication
    ///             rv.isExcludedFromBackup = true
    ///             return rv
    ///         }())
    ///     }
    ///     fileHandle = try? FileHandle(forWritingTo: fileURL)
    ///     fileHandle?.seekToEndOfFile()
    /// }
    /// ```
    func open()

    /// Encodes `entry` as JSON, prepends a 4-byte big-endian length, writes both
    /// to the file, and auto-flushes when `writeCount` reaches `flushInterval`.
    ///
    /// Full implementation:
    ///
    /// ```swift
    /// func write(_ entry: LogEntry) {
    ///     guard let handle = fileHandle,
    ///           let data = try? encoder.encode(entry) else { return }
    ///
    ///     var length = UInt32(data.count).bigEndian
    ///     handle.write(Data(bytes: &length, count: 4))
    ///     handle.write(data)
    ///
    ///     writeCount += 1
    ///     if writeCount >= flushInterval {
    ///         flush()
    ///     }
    /// }
    /// ```
    func write(_ entry: LogEntry)

    /// Synchronizes OS write buffers to disk and resets `writeCount`.
    ///
    /// Full implementation:
    ///
    /// ```swift
    /// func flush() {
    ///     try? fileHandle?.synchronize()
    ///     writeCount = 0
    /// }
    /// ```
    func flush()

    /// Truncates the backing file to 0 bytes and resets `writeCount`.
    /// The file handle remains open; subsequent writes will append from offset 0.
    ///
    /// Full implementation:
    ///
    /// ```swift
    /// func purge() {
    ///     try? fileHandle?.truncate(atOffset: 0)
    ///     writeCount = 0
    /// }
    /// ```
    func purge()

    // MARK: Read-back helper

    /// Reads and decodes all valid frames from `datahub.log`.
    ///
    /// Called by `DefaultDatahub.start()` to replay entries persisted in a prior
    /// process session into the in-memory store. This is the only read-path in
    /// the writer; writes and reads do not interleave at runtime (reads happen
    /// during `start()`, before any `write(_:)` calls are dispatched).
    ///
    /// Full implementation:
    ///
    /// ```swift
    /// func readAll() throws -> [LogEntry] {
    ///     let fileURL = directory.appendingPathComponent("datahub.log", isDirectory: false)
    ///     guard let data = FileManager.default.contents(atPath: fileURL.path) else { return [] }
    ///
    ///     var entries: [LogEntry] = []
    ///     var offset = data.startIndex
    ///     let decoder = JSONDecoder()
    ///
    ///     while offset < data.endIndex {
    ///         guard offset + 4 <= data.endIndex else { break }
    ///         let lengthBytes = data[offset..<offset+4]
    ///         let length = Int(UInt32(bigEndian: lengthBytes.withUnsafeBytes {
    ///             $0.load(as: UInt32.self)
    ///         }))
    ///         offset += 4
    ///         guard offset + length <= data.endIndex else { break }  // truncated frame
    ///         let entryData = data[offset..<offset+length]
    ///         if let entry = try? decoder.decode(LogEntry.self, from: entryData) {
    ///             entries.append(entry)
    ///         }
    ///         offset += length
    ///     }
    ///     return entries
    /// }
    /// ```
    ///
    /// - Returns: All successfully decoded `LogEntry` values, in file order
    ///   (oldest first). Truncated frames and frames that fail JSON decoding are
    ///   skipped silently; reading continues from the next frame boundary.
    /// - Throws: Currently never throws (errors are swallowed per-frame).
    ///   The `throws` annotation is retained so the signature can evolve
    ///   to propagate fatal I/O errors without breaking callers.
    func readAll() throws -> [LogEntry]
}
```

---

## 3. Dependencies

| Dependency | Interface | Direction | Purpose |
|---|---|---|---|
| `LogEntry` (00-shared-types) | `struct LogEntry: Codable` | Consumed | Unit of data serialized to and deserialized from the backing file |
| `DatahubPersistenceWriter` (SDK-003) | `internal protocol` | Implemented | Defines the four operations that `DefaultDatahub` calls; also the mockable seam for tests |
| `DefaultDatahub` (SDK-003) | `public actor DefaultDatahub` | Inbound (sole caller) | Constructs this actor, calls `open()` / `readAll()` at startup, `write(_:)` per `append`, `flush()` at stop, `purge()` on reset |
| `Foundation.FileManager` | System framework | Consumed | File existence check (`fileExists(atPath:)`), file creation (`createFile(atPath:contents:attributes:)`), full-file read (`contents(atPath:)`) in `readAll()` |
| `Foundation.FileHandle` | System framework | Consumed | Append-mode file I/O: `write(_:)`, `seekToEndOfFile()`, `synchronize()`, `truncate(atOffset:)` |
| `Foundation.JSONEncoder` | System framework | Consumed | Encodes `LogEntry` to `Data` on every `write(_:)` call |
| `Foundation.JSONDecoder` | System framework | Consumed | Decodes `LogEntry` from `Data` in `readAll()`; instantiated locally per call |
| `Foundation.URL` / `URLResourceValues` | System framework | Consumed | Constructs `datahub.log` URL; sets `.fileProtectionKey` and `.isExcludedFromBackupKey` after file creation |

---

## 4. Data Flow

### Binary file format — length-prefixed JSON frames

The backing file is a sequence of frames laid out end-to-end. There is no file header, no padding, and no separator bytes between frames. The framing scheme allows the reader to seek through the file without requiring delimiter escaping inside the JSON payload.

```
Offset 0
│
│  ┌─────────────────────────────────────────────────────────────────────────┐
│  │ Frame 0                                                                 │
│  │  ┌──────────────────────┐  ┌──────────────────────────────────────────┐│
│  │  │  Length prefix       │  │  JSON payload                            ││
│  │  │  4 bytes, big-endian │  │  N₀ bytes (UTF-8 JSON of LogEntry)       ││
│  │  │  UInt32: N₀          │  │  { "id": "...", "timestamp": ..., ... }  ││
│  │  └──────────────────────┘  └──────────────────────────────────────────┘│
│  └─────────────────────────────────────────────────────────────────────────┘
│
│  ┌─────────────────────────────────────────────────────────────────────────┐
│  │ Frame 1                                                                 │
│  │  ┌──────────────────────┐  ┌──────────────────────────────────────────┐│
│  │  │  Length prefix       │  │  JSON payload                            ││
│  │  │  4 bytes, big-endian │  │  N₁ bytes                                ││
│  │  │  UInt32: N₁          │  │  { "id": "...", "timestamp": ..., ... }  ││
│  │  └──────────────────────┘  └──────────────────────────────────────────┘│
│  └─────────────────────────────────────────────────────────────────────────┘
│
│  ... (additional frames appended on each write) ...
│
EOF
```

**Byte-level detail for a single frame:**

```
Byte index:  0    1    2    3    4  ...  4+N-1
             ├────┴────┴────┴────┤  ├──────────────────────┤
             │ UInt32 big-endian │  │ JSON-encoded LogEntry │
             │ value = N         │  │ (N bytes)             │
             └───────────────────┘  └───────────────────────┘
```

- `N` is `UInt32(data.count).bigEndian` where `data` is the output of `JSONEncoder.encode(entry)`.
- `N` may range from a few hundred bytes to several kilobytes depending on the number of attributes and their values.
- The JSON encoding includes all `LogEntry` fields as defined in `00-shared-types.md`: `id`, `timestamp`, `level`, `tag`, `body`, `attributes`, `traceID`, `spanID`.

---

### Write flow

```
DefaultDatahub.append(_:)          (actor-isolated to DefaultDatahub)
  │
  │  store.append(entry)           // in-memory store updated immediately
  │
  └─ Task {                        // unstructured, fire-and-forget
       await persistenceWriter?.write(entry)
     }
       │
       ▼
DatahubFileWriter.write(_:)        (actor-isolated to DatahubFileWriter)
  │
  ├─ fileHandle == nil?
  │     YES → return               // open() failed; silently skip
  │
  ├─ encoder.encode(entry) throws?
  │     YES → return               // entry skipped; in-memory store unaffected
  │
  │     NO  → data: Data
  │
  ├─ var length = UInt32(data.count).bigEndian
  ├─ handle.write(Data(bytes: &length, count: 4))   // 4-byte length prefix
  ├─ handle.write(data)                             // JSON payload
  │
  ├─ writeCount += 1
  │
  └─ writeCount >= flushInterval?
        YES → flush()
              │
              ├─ fileHandle?.synchronize()          // OS buffer → disk
              └─ writeCount = 0
        NO  → return                                // buffered; flush deferred
```

---

### Startup replay flow (`readAll()`)

```
DefaultDatahub.start()             (actor-isolated to DefaultDatahub)
  │
  ├─ Task { await persistenceWriter?.open() }       // creates/opens datahub.log
  │
  └─ Task {
       let prior = try? await fileWriter.readAll()  // reads entire file into memory
       for entry in prior ?? [] {
           // replay into in-memory store, respecting maxEntryCount
           if store.count >= config.maxEntryCount { store.removeFirst() }
           store.append(entry)
       }
     }

DatahubFileWriter.readAll()        (actor-isolated to DatahubFileWriter)
  │
  ├─ FileManager.default.contents(atPath: fileURL.path)
  │     nil → return []            // file absent or unreadable
  │
  │     OK  → data: Data
  │
  └─ Parse loop:
       offset = data.startIndex
       while offset < data.endIndex:
         │
         ├─ offset + 4 > data.endIndex?
         │     YES → break         // fewer than 4 bytes remain; truncated length
         │
         ├─ read 4 bytes → UInt32(bigEndian:) → length: Int
         │  offset += 4
         │
         ├─ offset + length > data.endIndex?
         │     YES → break         // payload truncated; stop here, return partial results
         │
         ├─ entryData = data[offset ..< offset + length]
         ├─ decoder.decode(LogEntry.self, from: entryData)
         │     failure → skip frame; continue   // malformed JSON; advance offset
         │     success → entries.append(entry)
         │
         └─ offset += length
       return entries              // oldest-first order (file order)
```

---

### Purge flow

```
DefaultDatahub.purge()             (actor-isolated to DefaultDatahub)
  │
  ├─ store.removeAll(keepingCapacity: true)  // clear in-memory store
  │
  └─ Task {
       await persistenceWriter?.purge()
     }
       │
       ▼
DatahubFileWriter.purge()          (actor-isolated to DatahubFileWriter)
  │
  ├─ fileHandle?.truncate(atOffset: 0)       // reset file to 0 bytes
  │     failure → log error at .error level; file in undefined state (see §5)
  │
  └─ writeCount = 0
```

---

### Stop / flush flow

```
DefaultDatahub.stop()              (actor-isolated to DefaultDatahub)
  │
  └─ Task {
       await persistenceWriter?.flush()
     }
       │
       ▼
DatahubFileWriter.flush()          (actor-isolated to DatahubFileWriter)
  │
  ├─ fileHandle?.synchronize()     // flush OS page cache to disk
  │     failure → log warn; data may remain in OS buffer
  │
  └─ writeCount = 0
```

---

## 5. Error Handling

| Failure | Behavior | Recoverable? |
|---|---|---|
| Directory does not exist at `open()` | `FileManager.createFile` fails silently; `FileHandle(forWritingTo:)` throws; `fileHandle` remains `nil`. Log a diagnostic at `.warn` level. Subsequent `write(_:)` calls are silently skipped. | Partial — no persistence; in-memory store is unaffected |
| `directory` URL is outside the app sandbox | Log a diagnostic at `.error` level. `open()` proceeds; the OS will likely reject the file handle open. `fileHandle` remains `nil`. | Partial — same degraded behavior as above |
| `FileHandle(forWritingTo:)` throws (e.g., permissions) | `fileHandle` remains `nil`. Log at `.warn`. | Partial — no persistence |
| `JSONEncoder.encode(_:)` fails in `write(_:)` | Entry is silently skipped; `writeCount` is not incremented; no error propagated to `DefaultDatahub`. The in-memory store already holds the entry. | Partial — that entry is missing from disk only |
| `FileHandle.write(_:)` fails (disk full; available from iOS 13.4+) | Catch the error; log at `.warn`. The `fileHandle` remains open so future writes may succeed if disk space is freed. Do NOT nil out `fileHandle`. | Partial — that frame is lost or partially written; subsequent frames may succeed |
| `FileHandle.synchronize()` fails in `flush()` | Log at `.warn`. Data written since the last successful flush may remain only in the OS page cache (still durable across clean process exits; may be lost on crash). `writeCount` is reset to 0 regardless. | Partial |
| `FileHandle.truncate(atOffset:)` fails in `purge()` | Log at `.error`. The file is in an undefined state: it may contain stale entries. `writeCount` is reset to 0. On next startup, `readAll()` will attempt to replay the stale entries. | Partial — stale data survives until a successful purge |
| `readAll()` encounters a truncated length header (< 4 bytes remaining) | Stop the parse loop immediately; return entries decoded so far. Log at `.debug` (expected after unclean process exit). | Yes — partial replay is safe; `DefaultDatahub` continues normally |
| `readAll()` encounters a truncated payload (`offset + length > data.endIndex`) | Stop the parse loop; return entries decoded so far. The truncated frame and all subsequent bytes are ignored. | Yes — same rationale as above |
| `readAll()` — `JSONDecoder.decode` fails on a frame | Skip that frame; advance `offset` by the declared `length`; continue with the next frame. Log at `.debug`. | Yes — one entry is lost; remaining entries are replayed |
| `readAll()` — file absent or unreadable (`FileManager.contents` returns `nil`) | Return `[]`. No error is thrown. `DefaultDatahub.start()` treats this as a fresh start with no prior entries. | Yes — expected on first launch |

---

## 6. Threading & Concurrency

### Actor isolation

`DatahubFileWriter` is declared `internal actor`. Swift's actor model guarantees that all stored properties — `fileHandle`, `writeCount`, `encoder` — are accessed exclusively on the actor's serial executor. There is no need for locks, dispatch queues, or any other explicit synchronization primitive.

`FileHandle` is NOT thread-safe per Apple's documentation. Actor isolation is the sole mechanism that serializes all `FileHandle` operations. This is correct and sufficient; no additional guards are required.

`JSONEncoder` retains internal mutable state. Actor isolation also covers the shared `encoder` instance, making it safe to reuse across `write(_:)` calls without creating a new encoder on each call.

`JSONDecoder` is instantiated locally inside `readAll()` on each call. This is intentional: `readAll()` is called at most once per process lifetime (during `DefaultDatahub.start()`), so there is no value in retaining a decoder as stored state.

### Dispatch patterns from DefaultDatahub

| Caller context | Dispatch method | Awaited? |
|---|---|---|
| `DefaultDatahub.start()` — `open()` | `Task { await persistenceWriter?.open() }` | No (fire-and-forget from DefaultDatahub's perspective; but `open()` must complete before the first `write()` call. Consider structured `await` here — see §10.) |
| `DefaultDatahub.start()` — `readAll()` | `Task { let _ = try? await fileWriter.readAll() }` | No (same caveat — see §10) |
| `DefaultDatahub.append(_:)` — `write(_:)` | `Task { await persistenceWriter?.write(entry) }` | No — intentional fire-and-forget to keep `append` cheap |
| `DefaultDatahub.stop()` — `flush()` | `Task { await persistenceWriter?.flush() }` | No (fire-and-forget from DefaultDatahub's perspective) |
| `DefaultDatahub.purge()` — `purge()` | `Task { await persistenceWriter?.purge() }` | No |

Because `DefaultDatahub.append` dispatches writes as unstructured `Task`s, there is an inherent ordering relaxation: a `write` task created for entry N may execute after `flush` or `purge` tasks created later if the Swift cooperative thread pool reorders unstructured tasks. This is acceptable — the in-memory store (which is the authoritative view at query time) is always consistent. The on-disk file is a best-effort crash-recovery buffer, not a strict append log.

### Task lifecycle and cancellation

The unstructured `Task`s dispatched by `DefaultDatahub` are not stored anywhere and cannot be cancelled by `DefaultDatahub`. On actor deallocation, in-flight tasks that have not yet started are abandoned. This is acceptable because each task performs a single, bounded I/O operation.

`DatahubFileWriter` itself does not create any tasks internally. All work runs synchronously on the actor's executor in response to callers.

---

## 7. Performance Constraints

| Metric | Budget | Notes |
|---|---|---|
| `write(_:)` latency — flush not triggered, entry < 2 KB | < 2 ms | Dominated by `JSONEncoder.encode` + two `FileHandle.write` syscalls. Measured on the actor's executor; does not block `DefaultDatahub`. |
| `write(_:)` latency — flush triggered (every `flushInterval` writes) | < 5 ms | Adds `FileHandle.synchronize()` to the above. SSD latency on modern iPhones is typically < 1 ms for fsync on small writes. |
| `flush()` (`FileHandle.synchronize()` alone) | < 5 ms | Measured on an iPhone with a local SSD. Network-attached or encrypted volumes may be slower. |
| `readAll()` — 100 entries, ~50 KB file | < 20 ms | Dominated by `FileManager.contents` (one `read(2)` syscall for the whole file) + 100 `JSONDecoder.decode` calls. |
| `purge()` (`FileHandle.truncate(atOffset: 0)`) | < 5 ms | Single `ftruncate(2)` syscall. |
| File size growth rate at 500 entries/sec, ~512 B avg entry | ~250 KB/sec | Recommend enforcing a 10 MB cap on `datahub.log`. At this rate the cap is reached in ~40 seconds. See §10 for the file rotation open question. |
| Memory footprint of `DatahubFileWriter` at rest | < 10 KB | `FileHandle` + `JSONEncoder` internal state. No in-memory entry buffer. |
| Memory spike during `readAll()` (100 entries, 50 KB file) | ~50 KB (file data) + ~50 KB (decoded array) = ~100 KB peak | `FileManager.contents` loads the entire file into a single `Data` value. For files > 1 MB, a streaming read should be considered (see §10). |

`DatahubFileWriter` imposes no backpressure on `DefaultDatahub`. If entries arrive faster than the actor processes them, they queue as pending `Task`s in the Swift cooperative pool. This is intentional — `DefaultDatahub.append` must remain non-blocking for producers.

---

## 8. Platform-Specific Notes

### FileHandle API availability

`FileHandle` has evolved across iOS versions. The following table documents which APIs are used and their availability:

| API | Minimum iOS | Notes |
|---|---|---|
| `FileHandle(forWritingTo:) throws` | iOS 13+ | The throwing variant is preferred; the earlier `init(forWritingAtPath:)` returns `nil` on failure without surfacing the error. |
| `FileHandle.write(_ data: Data)` | iOS 2+ (non-throwing) | The non-throwing variant is available from iOS 2; the throwing variant (`write(contentsOf:)`) is iOS 13.4+. Use the throwing variant (`handle.write(contentsOf: data)`) and catch errors if targeting iOS 13.4+. The non-throwing `FileHandle.write(_:)` crashes on write failure on all iOS versions prior to the throwing API being available. For iOS 16+ (SDK v2 minimum), always use the throwing variant. |
| `FileHandle.synchronize() throws` | iOS 13.4+ | The non-throwing variant is deprecated as of iOS 13. Always use `try fileHandle.synchronize()`. Available within SDK v2's iOS 16 minimum. |
| `FileHandle.truncate(atOffset:) throws` | iOS 13+ | Use the throwing variant. Available within iOS 16 minimum. |
| `FileHandle.seekToEndOfFile()` | iOS 2+ | Non-throwing; returns `@discardableResult UInt64` on iOS 13+. |

**Implementation note:** Given SDK v2's minimum deployment target of iOS 16, all throwing variants of the above APIs are available unconditionally. No `#available` guards are needed for iOS version differences within this component. Use `try?` / `try` throughout with appropriate error logging.

### File protection

After creating `datahub.log`, set `URLResourceValues.fileProtection = .completeUntilFirstUserAuthentication` via `URL.setResourceValues(_:)`:

```swift
var rv = URLResourceValues()
rv.fileProtection = .completeUntilFirstUserAuthentication
rv.isExcludedFromBackup = true
try? fileURL.setResourceValues(rv)
```

Rationale for `.completeUntilFirstUserAuthentication`:
- The file is encrypted at rest after a device reboot, before the user first unlocks.
- After first unlock (the common case for crash-recovery replay scenarios), the file is accessible even while the device is locked and the app is in the background.
- Do NOT use `.complete` — that would make the file inaccessible while the device is locked, breaking the background flush scenario described in SDK-003 §8.

### iCloud backup exclusion

`datahub.log` is transient crash-recovery data. Set `URLResourceValues.isExcludedFromBackup = true` (shown above) so the file is not included in iCloud or iTunes backups. This is consistent with Apple's guidelines for cache and derived data.

### Sandbox validation

At `open()`, validate that `directory` is within the app's sandbox before proceeding:

```swift
func open() {
    let homePath = NSHomeDirectory()
    guard directory.path.hasPrefix(homePath) else {
        // Log: "[DatahubFileWriter] directory \(directory.path) is outside app sandbox. Persistence disabled."
        return
    }
    // ... proceed with file creation
}
```

Typical valid value: `<app container>/Library/Application Support/luciq/datahub/`. The directory must be created by `DefaultDatahub` before passing it to `DatahubFileWriter.init`. `DatahubFileWriter` does NOT create intermediate directories.

### Background flush

On `UIApplicationDidEnterBackgroundNotification`, `DefaultDatahub` is responsible for calling `flush()` within its background task time budget (see SDK-003 §8). `DatahubFileWriter.flush()` must complete within 2 seconds to fit within a typical background task window. Given the < 5 ms budget for `FileHandle.synchronize()`, this is well within margin.

### Backgrounding and file accessibility

Because the file protection class is `.completeUntilFirstUserAuthentication`, the file is accessible while the app is in the background on a device that has been unlocked at least once since the last reboot. The background flush will succeed in this case. On a freshly rebooted, never-unlocked device, the flush may fail; this is an accepted edge case (crash recovery on the very first post-reboot launch before first unlock).

---

## 9. Testing Contract

### Mockable boundaries

| Boundary | How to substitute in tests |
|---|---|
| `DatahubPersistenceWriter` protocol | Replace `DatahubFileWriter` with a `MockPersistenceWriter: DatahubPersistenceWriter, Actor` in any `DefaultDatahub` unit test that should not touch disk. The mock can record calls and expose them for assertion. |
| `directory: URL` in `DatahubFileWriter.init` | Pass `FileManager.default.temporaryDirectory.appendingPathComponent(UUID().uuidString)` so each test gets an isolated directory. Delete it in `tearDown`. |
| `flushInterval: Int` in `DatahubFileWriter.init` | Pass `1` to force a flush after every write, eliminating the need to call `flush()` explicitly in write-round-trip tests. |
| `FileHandle` (internal) | Not directly injectable via the public API. All FileHandle interactions are verified indirectly by reading the file after `await flush()`. |

### MockPersistenceWriter sketch

```swift
actor MockPersistenceWriter: DatahubPersistenceWriter {
    private(set) var openCallCount = 0
    private(set) var writtenEntries: [LogEntry] = []
    private(set) var flushCallCount = 0
    private(set) var purgeCallCount = 0

    func open()              { openCallCount += 1 }
    func write(_ e: LogEntry){ writtenEntries.append(e) }
    func flush()             { flushCallCount += 1 }
    func purge()             { writtenEntries.removeAll(); purgeCallCount += 1 }
}
```

### Test scenarios

| # | Scenario | Component under test | Expected outcome |
|---|---|---|---|
| 1 | `open()` on a directory that exists and is writable | `DatahubFileWriter` | `datahub.log` is created; `fileHandle` is non-nil; file is seeked to end (size = 0 on first open) |
| 2 | `open()` on a directory that does not exist | `DatahubFileWriter` | `fileHandle` remains nil; diagnostic log emitted; no crash |
| 3 | `open()` when `datahub.log` already exists with content | `DatahubFileWriter` | `fileHandle` opens successfully; `seekToEndOfFile()` positions at existing EOF; subsequent writes append (do not overwrite) |
| 4 | `write(_:)` a single valid `LogEntry` followed by `flush()` | `DatahubFileWriter` | File contains exactly one valid frame: 4-byte big-endian length prefix + JSON-encoded entry; round-trips through `readAll()` to produce the original entry |
| 5 | `write(_:)` exactly `flushInterval` entries, no explicit `flush()` | `DatahubFileWriter` | `synchronize()` is called exactly once (auto-flush triggered); `writeCount` resets to 0; all entries are recoverable via `readAll()` |
| 6 | `write(_:)` fewer than `flushInterval` entries, no explicit `flush()` | `DatahubFileWriter` | `synchronize()` is NOT called; `writeCount` equals the number of writes; entries are in OS buffer (recoverable after explicit `flush()`) |
| 7 | `readAll()` on a file with N well-formed frames | `DatahubFileWriter` | Returns exactly N `LogEntry` values in file order (oldest first); each field matches the original |
| 8 | `readAll()` on a file with a truncated final frame (simulated by writing 4-byte header with no payload) | `DatahubFileWriter` | Returns all entries before the truncated frame; does not crash; does not return a partial/corrupt entry |
| 9 | `readAll()` on a file with a frame whose JSON payload is deliberately corrupted | `DatahubFileWriter` | Skips the corrupted frame; returns all valid entries before and after it |
| 10 | `readAll()` on a file with a frame whose declared length exceeds remaining bytes | `DatahubFileWriter` | Stops reading at that frame (truncated payload guard); returns entries decoded so far |
| 11 | `readAll()` on an absent file (`datahub.log` does not exist) | `DatahubFileWriter` | Returns `[]`; no error thrown; no crash |
| 12 | `purge()` called after writing N entries | `DatahubFileWriter` | File is truncated to 0 bytes; `readAll()` returns `[]`; subsequent writes start from offset 0 and round-trip correctly |
| 13 | `flush()` called when `fileHandle` is nil (open failed) | `DatahubFileWriter` | No crash; `writeCount` resets to 0; no I/O attempted |
| 14 | `write(_:)` called when `fileHandle` is nil | `DatahubFileWriter` | Entry is silently skipped; `writeCount` is not incremented; no crash |
| 15 | Frame with `length == 0` in `readAll()` | `DatahubFileWriter` | Decoder attempts `decode` on empty `Data`, fails, skips the frame (zero-length payload is malformed); `offset` advances by 0 payload bytes — ensure `offset += length` still advances, preventing an infinite loop |
| 16 | `DefaultDatahub` with `MockPersistenceWriter`: `append` triggers `write` on writer | `DefaultDatahub` + `MockPersistenceWriter` | After `Task` drains, `mockWriter.writtenEntries` contains the appended entry |
| 17 | `DefaultDatahub.purge()` triggers `purge()` on writer | `DefaultDatahub` + `MockPersistenceWriter` | After `Task` drains, `mockWriter.purgeCallCount == 1` and `mockWriter.writtenEntries` is empty |
| 18 | `DefaultDatahub.stop()` triggers `flush()` on writer | `DefaultDatahub` + `MockPersistenceWriter` | After `Task` drains, `mockWriter.flushCallCount == 1` |
| 19 | Write 100 entries, call `purge()`, write 50 more, call `readAll()` | `DatahubFileWriter` | `readAll()` returns exactly 50 entries (the post-purge writes); no stale pre-purge data |
| 20 | Concurrent `write(_:)` calls dispatched as separate `Task`s | `DatahubFileWriter` | All entries are written (no interleaving / torn frames); `readAll()` decodes all entries (order may vary due to task scheduling); no crash |

---

## 10. Open Questions

- [ ] **`readAll()` placement:** Should `readAll()` be part of the `DatahubPersistenceWriter` protocol, or should it be a method only on the concrete `DatahubFileWriter` (called via a cast or a separate `DatahubPersistenceReader` protocol)? Adding it to the protocol forces any mock to implement it; keeping it off the protocol requires `DefaultDatahub` to know the concrete type, which breaks the abstraction for testing. A separate `DatahubPersistenceReader` protocol that `DatahubFileWriter` also conforms to is a clean solution.

- [ ] **Ordered startup: `open()` and `readAll()` sequencing:** The current `DefaultDatahub.start()` dispatches `open()` and `readAll()` as separate fire-and-forget `Task`s. If `readAll()` executes before `open()` on the writer actor, `datahub.log` may not yet exist and `readAll()` returns `[]`, losing the previous session's entries. A structured approach (`await persistenceWriter.open()` then `await fileWriter.readAll()`) is safer. Should `start()` be refactored to use structured concurrency here?

- [ ] **File format versioning:** Should `datahub.log` begin with a 1-byte (or multi-byte) format version header? Without a version byte, migrating from JSON frames to a binary format (e.g., protobuf, MessagePack) in a future SDK version would require breaking the `readAll()` parser. Adding a version byte now is a low-cost forward compatibility investment.

- [ ] **File format — JSON vs. binary:** Length-prefixed JSON frames are human-readable and debuggable but verbose (~2–3× larger than a compact binary encoding). At 500 entries/sec × ~512 bytes each, the file grows at ~250 KB/sec. Should a more compact binary encoding (e.g., `PropertyListEncoder` with binary format, MessagePack, or protobuf) be used? This trades readability for size and `encode`/`decode` speed.

- [ ] **File rotation / size cap:** There is currently no upper bound on `datahub.log`. Should `DatahubFileWriter` enforce a configurable `maxFileSizeBytes` limit? Options: (a) stop writing when the limit is reached, (b) rotate to `datahub.log.1` and start fresh, (c) delete the oldest N frames to make room. If rotation is implemented, who deletes stale rotated files, and what is the retention policy?

- [ ] **Streaming read for large files:** `readAll()` uses `FileManager.contents(atPath:)` which loads the entire file into memory in one call. For large files (> 1 MB), this is a significant memory spike. Should `readAll()` use a streaming `FileHandle`-based read to parse frames one at a time, keeping peak memory proportional to the largest single entry rather than the entire file?

- [ ] **Age-based filtering in `readAll()`:** Should `readAll()` accept a `newerThan: UInt64` timestamp parameter and skip entries older than that threshold? This would prevent replaying arbitrarily old entries (e.g., from a session days ago) into the in-memory store. Alternatively, `DefaultDatahub.start()` could filter by age after receiving the full array from `readAll()`.

- [ ] **In-memory write buffering:** Currently each `write(_:)` call performs two `FileHandle.write` syscalls (length prefix + payload). At high write rates (> 500/sec), this is ~1,000 syscalls/sec. Should `DatahubFileWriter` accumulate multiple frames in a `Data` buffer and flush the buffer as a single write every N entries or every M milliseconds? This would reduce syscall overhead but add latency before data reaches the OS page cache.

- [ ] **`directory` creation responsibility:** The current design assumes `DefaultDatahub` creates the directory before passing it to `DatahubFileWriter`. Should `DatahubFileWriter.open()` create the directory itself (using `FileManager.createDirectory(at:withIntermediateDirectories:attributes:)`) if it does not exist, rather than silently degrading to no-op?

- [ ] **`writeCount` reset after `purge()`:** After `purge()` truncates the file, `writeCount` is reset to 0, so the next `flushInterval` writes will be buffered before the first post-purge flush. Should `purge()` also call `flush()` (synchronize) before truncating to ensure a clean state? Or should it call `flush()` after truncating to ensure the truncation is committed to disk?

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial draft — SDK-003.2 component spec for `DatahubPersistenceWriter` and `DatahubFileWriter` |
