# Component Spec: WAL Store

> **Spec ID:** SDK-006.4
> **Parent Module:** SDK-006 (Transmission)
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** T6 (Transport Contract), T23 (Transport Implementation) — WAL subsystem

---

## 1. Responsibility

**Does:** Provides durable, crash-safe persistence of `TransmittablePayload` items across process launches. The Transport writes every payload to the WAL *before* any transmission attempt, and removes it from the WAL only after the backend confirms receipt. On the next process launch, the Transport calls `pendingPayloads()` to recover any items that were not confirmed before termination, re-enqueuing them for at-least-once delivery.

`FileWALStore` is the canonical implementation: it stores payloads as newline-delimited JSON (NDJSON) in a single append-only file under `Library/Application Support/luciq/transport/wal.jsonl`. It uses a lazy compaction strategy — tombstoned IDs are accumulated in memory and the file is rewritten when `pendingPayloads()` is called or when removal pressure exceeds a threshold.

**Does not:** Know anything about networking, retry logic, queuing order, or payload semantics. It treats all payloads as opaque bytes produced by `encode()`. It does not schedule its own timers, wake background tasks, or communicate with the server. Transmission policy is entirely the responsibility of `NetworkTransport` and `TransmissionActor`.

---

## 2. Public Interface

```swift
import Foundation

// MARK: - WALStore protocol

/// Provides durable persistence of TransmittablePayload items across process launches.
/// The Transport writes a payload to the WAL before any transmission attempt
/// and removes it from the WAL only on confirmed delivery.
///
/// All methods are synchronous from the call site. Implementations that perform
/// file I/O (e.g. FileWALStore) dispatch internally to a serial queue and bridge
/// back via withCheckedThrowingContinuation.
public protocol WALStore: Sendable {

    /// Append a payload to the WAL. Called before any transmission attempt.
    /// Throws TransportError.walWriteFailed if persistence fails.
    func append(_ payload: any TransmittablePayload) throws

    /// Mark a payload as delivered and remove it from the WAL.
    /// If the payloadID is not present in the WAL, this is a no-op (idempotent).
    func remove(payloadID: UUID) throws

    /// Return all payloads persisted from a previous launch (or the current launch)
    /// that have not yet been confirmed delivered. Called once at Transport initialisation.
    ///
    /// Results are sorted by priority descending, then createdAt ascending within
    /// a priority tier (oldest high-priority item first).
    func pendingPayloads() throws -> [any TransmittablePayload]

    /// Permanently delete the entire WAL and clear all in-memory state.
    /// Used on SDK disable or full reset. File is truncated to zero bytes.
    func purge() throws
}


// MARK: - FileWALStore

/// Default file-backed WAL implementation.
/// Stores payloads as newline-delimited JSON (NDJSON) in the application's
/// Application Support directory at:
///     Library/Application Support/luciq/transport/wal.jsonl
///
/// Thread safety: @unchecked Sendable. All mutable state and file I/O are
/// confined to an internal serial DispatchQueue. External callers bridge to
/// the synchronous throws interface via withCheckedThrowingContinuation.
public final class FileWALStore: WALStore, @unchecked Sendable {

    // MARK: Init

    /// Designated initialiser.
    /// - Parameter fileURL: The URL of the NDJSON WAL file. The parent directory
    ///   must already exist, or be created before the first call to append(_:).
    ///   FileWALStore.makeDefaultURL() returns the recommended location.
    public init(fileURL: URL)

    // MARK: Convenience factory

    /// Returns the recommended WAL file URL in Application Support.
    /// Creates intermediate directories if needed.
    /// Applies FileProtectionType.completeUntilFirstUserAuthentication and
    /// excludes the file from iCloud backup.
    public static func makeDefaultURL() throws -> URL

    // MARK: Type registry

    /// Register a concrete payload type so it can be reconstructed during
    /// pendingPayloads(). Must be called for every TransmittablePayload type
    /// that passes through the Transport before the first call to pendingPayloads().
    ///
    /// Safe to call multiple times with the same type (idempotent).
    /// Not thread-safe during registration — call from Transport.init only.
    public static func register<T: WALDecodable>(_ type: T.Type)

    // MARK: WALStore conformance

    public func append(_ payload: any TransmittablePayload) throws
    public func remove(payloadID: UUID) throws
    public func pendingPayloads() throws -> [any TransmittablePayload]
    public func purge() throws
}


// MARK: - WALDecodable (internal type registry protocol)

/// Adopted by concrete TransmittablePayload types that need to survive
/// process restarts via the WAL. The type discriminator written to the WAL
/// envelope JSON is walTypeIdentifier.
///
/// Registration happens at Transport init time via FileWALStore.register(_:).
internal protocol WALDecodable {

    /// Short, stable string written into the WAL envelope's "type" field.
    /// Must be unique across all registered types.
    /// Do not change this string after the first production release —
    /// existing WAL files on user devices contain this literal.
    static var walTypeIdentifier: String { get }

    /// Reconstruct a TransmittablePayload from the raw bytes stored in the
    /// WAL envelope's "data" field (the base64-decoded bytes from encode()).
    static func decode(from data: Data) throws -> any TransmittablePayload
}


// MARK: - WALEnvelope (internal on-disk JSON format)

/// The JSON object written as one line of the NDJSON WAL file.
/// Callers never interact with this type directly; it is an implementation
/// detail of FileWALStore.
internal struct WALEnvelope: Codable {

    /// Stable UUID of the payload. Used as the removal key.
    let payloadID: UUID

    /// Raw integer value of TransmissionPriority (.low = 0, .normal = 1, .high = 2).
    let priority: Int

    /// Nanoseconds since Unix epoch, copied from TransmittablePayload.createdAt.
    let createdAt: UInt64

    /// The walTypeIdentifier string of the concrete payload type.
    /// Used to look up the correct WALDecodable decoder at recovery time.
    let type: String

    /// Base64-encoded bytes returned by TransmittablePayload.encode().
    let data: String
}
```

### WAL Envelope — On-Disk JSON Format

Each payload is stored as exactly one JSON object followed by a newline (`\n`) delimiter. The file is valid NDJSON: each line is independently parseable.

```json
{
  "payloadID": "3FA85F64-5717-4562-B3FC-2C963F66AFA6",
  "priority": 2,
  "createdAt": 1740835200000000000,
  "type": "EnrichedEventPayload",
  "data": "<base64-encoded bytes from payload.encode()>"
}
```

Field reference:

| Field | JSON type | Notes |
|---|---|---|
| `payloadID` | string (UUID) | RFC 4122 upper-case with dashes |
| `priority` | integer | `TransmissionPriority.rawValue` — 0 = low, 1 = normal, 2 = high |
| `createdAt` | integer (uint64) | Nanoseconds since Unix epoch; matches `TransmittablePayload.createdAt` |
| `type` | string | Matches `WALDecodable.walTypeIdentifier` of the concrete type |
| `data` | string (base64) | `Foundation.Data.base64EncodedString()` of `payload.encode()` |

Constraints:
- One envelope object per line. No multi-line JSON, no trailing commas.
- The file uses UTF-8 encoding with Unix line endings (`\n`). Windows line endings (`\r\n`) must be tolerated on read and normalised to `\n` on compaction.
- Lines that cannot be parsed as valid JSON, or whose `payloadID` field is missing, are skipped with a warning during `pendingPayloads()` recovery. They are silently dropped on the next compaction pass.
- Empty lines (e.g., produced by a file that was appended to then truncated mid-write) are silently skipped.

### Type Registry — Concrete Payload Registration

The WAL cannot reconstruct `any TransmittablePayload` without knowing the concrete type behind each envelope's `type` discriminator. `FileWALStore` maintains a module-level type registry:

```swift
// Internal storage — module-private, not thread-safe after init phase.
private var walDecoderRegistry: [String: any WALDecodable.Type] = [:]

// Registration at Transport init time (before any pendingPayloads() call):
FileWALStore.register(EnrichedEventPayload.self)
FileWALStore.register(SpanPayload.self)
FileWALStore.register(ReplayChunkPayload.self)
```

`EnrichedEventPayload`, `SpanPayload`, and `ReplayChunkPayload` each conform to `WALDecodable`:

```swift
extension EnrichedEventPayload: WALDecodable {
    static var walTypeIdentifier: String { "EnrichedEventPayload" }

    static func decode(from data: Data) throws -> any TransmittablePayload {
        // Decode from the same wire format used by encode().
        // Example: JSONDecoder().decode(EnrichedEventPayload.self, from: data)
        return try JSONDecoder().decode(EnrichedEventPayload.self, from: data)
    }
}
```

Rules:
- `walTypeIdentifier` values must be globally unique across all registered types.
- Once a `walTypeIdentifier` value is written to a production WAL file, it must never change. Changing it will cause recovery failures for users with existing WAL files containing the old identifier. Treat it as a stable wire format string, not an internal symbol name.
- If `pendingPayloads()` encounters a `type` value not present in the registry, the line is skipped with a `.warn` log. This is non-fatal and handles forward-compatibility (an older SDK version reading a WAL written by a newer version).
- Registration is not thread-safe. All `FileWALStore.register(_:)` calls must complete before the first `append(_:)` or `pendingPayloads()` call. The correct place is inside `NetworkTransport.init(...)`.

---

## 3. Dependencies

| Dependency | Interface | Direction | Purpose |
|---|---|---|---|
| `TransmittablePayload` (`00-shared-types`) | Protocol | Inbound | Source of `payloadID`, `priority`, `createdAt`, and `encode()` |
| `TransmissionPriority` (`00-shared-types`) | Enum | Inbound | Raw integer value written to WAL envelope; used for sort order on recovery |
| `TransportError` (SDK-006) | Enum case `.walWriteFailed(underlying:)` | Outbound | Thrown by `append(_:)` on persistence failure |
| `Foundation.FileManager` | System framework | Internal | Directory creation, file existence checks, attribute setting |
| `Foundation.FileHandle` | System framework | Internal | Append writes, seek, synchronize, truncate |
| `Foundation.JSONEncoder` / `JSONDecoder` | System framework | Internal | Envelope serialisation/deserialisation |
| `Foundation.DispatchQueue` | System framework | Internal | Serial private queue for all file I/O isolation |
| `NetworkTransport` (SDK-006) | Calls `append`, `remove`, `pendingPayloads`, `purge` | Inbound caller | The only production caller; drives the WAL lifecycle |

`FileWALStore` has no dependency on network layers, retry policy, or any plugin module. The dependency arrow is strictly: `NetworkTransport` → `WALStore` ← `FileWALStore`.

---

## 4. Data Flow

### 4.1 Write flow — `append(_:)`

```
NetworkTransport.enqueue(payload)
  │
  ├─ 1. payload.encode()
  │       → Data (wire bytes)
  │       → throws: propagate as TransportError.walWriteFailed; payload held in memory only
  │
  ├─ 2. Build WALEnvelope
  │       payloadID  = payload.payloadID
  │       priority   = payload.priority.rawValue
  │       createdAt  = payload.createdAt
  │       type       = WALDecodable.walTypeIdentifier (looked up from registry by runtime type)
  │       data       = wireBytes.base64EncodedString()
  │
  ├─ 3. JSONEncoder().encode(envelope)
  │       → Data (UTF-8 JSON bytes)
  │       → append "\n"
  │
  ├─ 4. Dispatch to private serial queue:
  │       fileHandle.seekToEndOfFile()       (iOS 13: seek(toEndOfFile))
  │       fileHandle.write(jsonData + "\n")
  │       fileHandle.synchronize()           (flush kernel buffer → durable)
  │
  └─ 5. Return to caller (or throw TransportError.walWriteFailed on I/O failure)
```

The `fileHandle.synchronize()` call (equivalent to `fsync(2)`) guarantees that the kernel page cache is flushed to stable storage before `append` returns. This is the durability guarantee — if the process is killed immediately after `append` returns, the entry is recoverable on next launch.

### 4.2 Remove / lazy compaction flow — `remove(payloadID:)`

```
NetworkTransport — HTTP 200 received
  │
  └─ WALStore.remove(payloadID: id)
       │
       ├─ Dispatch to private serial queue:
       │     tombstoneSet.insert(id)        // O(1) in-memory operation
       │
       ├─ If tombstoneSet.count / totalLineCount > 0.5:
       │     trigger compact()              // lazy threshold compaction
       │
       └─ Return immediately (< 0.1 ms from call site perspective)

compact() — runs on private serial queue:
  1. Read WAL file line by line into [WALEnvelope]
  2. Filter out envelopes whose payloadID is in tombstoneSet
  3. Write surviving envelopes to a temp file (wal.jsonl.tmp) in same directory
  4. Atomically rename wal.jsonl.tmp → wal.jsonl  (rename(2) is atomic on same volume)
  5. Clear tombstoneSet
  6. Reset totalLineCount to surviving count
```

The rename-based atomic swap ensures the WAL is never in a half-written state visible to concurrent readers or on crash. If the process dies during step 3, `wal.jsonl` remains intact and `wal.jsonl.tmp` is a partial or complete orphan that is cleaned up on the next launch.

### 4.3 Recovery flow — `pendingPayloads()`

```
NetworkTransport.init(...)
  │
  └─ WALStore.pendingPayloads()
       │
       ├─ Dispatch to private serial queue:
       │
       ├─ 1. Does wal.jsonl exist?
       │       No → return []   (first launch)
       │       Yes → open for reading
       │
       ├─ 2. Read file line by line:
       │     for each line:
       │       a. Skip empty lines
       │       b. JSONDecoder().decode(WALEnvelope.self, from: lineData)
       │          → failure: log .warn("WAL: malformed line, skipping"), continue
       │       c. envelope.payloadID in tombstoneSet?
       │          → yes: skip (already removed in-memory)
       │       d. Look up decoder: walDecoderRegistry[envelope.type]
       │          → nil: log .warn("WAL: unknown type '\(envelope.type)', skipping"), continue
       │       e. Data(base64Encoded: envelope.data)
       │          → nil: log .warn("WAL: invalid base64 in envelope, skipping"), continue
       │       f. decoder.decode(from: rawData)
       │          → throws: log .warn("WAL: decode failed for payloadID \(id), skipping"), continue
       │       g. Append reconstructed payload to result array
       │          Increment totalLineCount
       │
       ├─ 3. Sort result:
       │       priority descending (high → normal → low)
       │       createdAt ascending within each priority tier (oldest first)
       │
       ├─ 4. Trigger compact() if tombstoneSet is non-empty
       │       (removes already-delivered entries from file before re-enqueuing)
       │
       └─ 5. Return sorted [any TransmittablePayload]
```

Calling `compact()` immediately after `pendingPayloads()` on launch ensures that the WAL file on disk reflects only the undelivered items the Transport is about to re-enqueue. This minimises duplicate delivery risk if the process is killed again immediately after recovery.

### 4.4 Purge flow — `purge()`

```
SDK disable / full reset
  │
  └─ WALStore.purge()
       │
       ├─ Dispatch to private serial queue:
       │     fileHandle.seek(toFileOffset: 0)
       │     fileHandle.truncateFile(atOffset: 0)
       │     fileHandle.synchronize()
       │     tombstoneSet.removeAll()
       │     totalLineCount = 0
       │
       └─ Return (or throw on truncation failure — WAL in undefined state)
```

After `purge()`, the WAL file exists on disk but is zero bytes. The next `append(_:)` call begins writing from offset 0. `pendingPayloads()` called after `purge()` returns `[]`.

---

## 5. Error Handling

| Failure | Behavior | Recoverable? |
|---|---|---|
| `append` — `payload.encode()` throws | Throws `TransportError.walWriteFailed(underlying:)`; payload not persisted to WAL; Transport holds it in-memory only (no crash-recovery durability for this item) | No |
| `append` — JSONEncoder fails on WALEnvelope | Throws `TransportError.walWriteFailed(underlying:)`; same consequence as above | No |
| `append` — `fileHandle.write` fails (disk full, permissions revoked) | Throws `TransportError.walWriteFailed(underlying:)`; partial write may be in the file; partial line is skipped as malformed on next recovery | Partial |
| `append` — `fileHandle.synchronize()` fails | Throws `TransportError.walWriteFailed(underlying:)`; data may be in kernel buffer but not on stable storage; recovery not guaranteed | Partial |
| `remove` — `payloadID` not in WAL or already tombstoned | No-op (idempotent); log `.debug("WAL: remove called for unknown payloadID \(id)")`; no throw | Yes |
| `remove` — `tombstoneSet.insert` causes OOM | Extremely unlikely (each UUID is 16 bytes; 10,000 entries = 160 KB); if it occurs, log `.error` and do not crash; the payload will be re-delivered on next launch | Partial (duplicate delivery) |
| `pendingPayloads` — WAL file not found | Return `[]` (first-launch case); no throw | Yes |
| `pendingPayloads` — malformed or unparseable JSON line | Skip that line; log `.warn("WAL: malformed line at offset \(offset), skipping")`; continue reading remaining lines | Partial |
| `pendingPayloads` — unknown `type` discriminator | Skip that line; log `.warn("WAL: unknown payload type '\(type)', skipping")`; payload is lost from this process | Partial |
| `pendingPayloads` — invalid base64 in `data` field | Skip that line; log `.warn`; continue | Partial |
| `pendingPayloads` — `WALDecodable.decode` throws | Skip that line; log `.warn`; continue | Partial |
| `pendingPayloads` — file read error mid-stream | Return whatever payloads were successfully read up to the error point; log `.error`; do not throw | Partial |
| `compact` — temp file write fails | Abort compaction; leave original `wal.jsonl` untouched; log `.error("WAL: compaction failed, will retry on next pendingPayloads()")`; tombstoneSet retained in memory; duplicate delivery on next launch is possible for tombstoned items | Partial |
| `compact` — `rename(2)` fails after full temp write | Same as above; temp file is left on disk and cleaned up on next launch or next compaction | Partial |
| `purge` — `truncateFile(atOffset: 0)` fails | Throws; WAL file is in undefined state; SDK should log `.error` and emit a diagnostic event; subsequent `append` calls may produce a corrupt file | No |

---

## 6. Threading & Concurrency

`FileWALStore` is `@unchecked Sendable`. All mutable state is owned and accessed exclusively on the private serial `DispatchQueue`. From the Swift Concurrency perspective it is actor-equivalent, but uses `DispatchQueue` rather than `actor` to allow synchronous bridging with the `throws` interface expected by `WALStore`.

**Internal serial queue:**

```swift
private let queue = DispatchQueue(
    label: "com.luciq.sdk.wal",
    qos: .utility,
    attributes: [],            // serial (not .concurrent)
    autoreleaseFrequency: .workItem
)
```

**Mutable state inventory — all accesses must be on `queue`:**

| State | Type | Purpose |
|---|---|---|
| `fileHandle` | `FileHandle?` | Open handle to `wal.jsonl`; nil until first append or explicit open |
| `tombstoneSet` | `Set<UUID>` | Accumulates IDs from `remove(payloadID:)` calls |
| `totalLineCount` | `Int` | Tracks approximate line count for compaction threshold calculation |
| `walDecoderRegistry` | `[String: any WALDecodable.Type]` | Static type registry; mutated only at init time, read on recovery |

**Bridging from the call site:**

`WALStore` methods are declared as synchronous `throws`. `FileWALStore` implements them by dispatching to `queue` synchronously:

```swift
public func append(_ payload: any TransmittablePayload) throws {
    // dispatchSync is safe here because callers never hold `queue` themselves.
    var thrownError: Error?
    queue.sync {
        do {
            try _append(payload)        // private, queue-isolated
        } catch {
            thrownError = error
        }
    }
    if let e = thrownError { throw e }
}
```

`NetworkTransport` calls `append(_:)` from within its `TransmissionActor`. Since `append` performs synchronous file I/O on a background `DispatchQueue` thread, the `TransmissionActor` is temporarily suspended (blocked on `queue.sync`). This is acceptable because:
- The `queue` is `.utility` QoS and the actor is not on the main thread.
- The I/O budget is < 5 ms for single-payload appends.
- The alternative (async bridging via `withCheckedThrowingContinuation`) adds complexity with no material benefit at these timescales.

**Type registry thread safety:** `walDecoderRegistry` is mutated only from `FileWALStore.register(_:)`, which is called from `NetworkTransport.init(...)` before any concurrent usage. No synchronisation is required on the registry after init.

**Compaction is non-reentrant:** If `compact()` is already running when a second trigger arrives (e.g., `remove` threshold AND `pendingPayloads` both fire), the second trigger is a no-op (guarded by an `isCompacting: Bool` flag on the queue).

---

## 7. Performance Constraints

| Metric | Target | Notes |
|---|---|---|
| `append` — single payload < 10 KB | < 5 ms p99 | Includes `encode()`, JSON serialisation, `FileHandle.write`, `synchronize()` |
| `remove` — in-memory tombstone insert | < 0.1 ms | Pure `Set.insert`; no file I/O |
| `pendingPayloads` — 100 entries, no compaction needed | < 20 ms p99 | Sequential file read + JSON decode + sort |
| `pendingPayloads` — 100 entries with compaction | < 40 ms p99 | Includes rewrite of surviving entries to temp file + rename |
| `purge` — file truncation | < 5 ms p99 | `ftruncate(2)` + `fsync(2)` |
| WAL file size soft cap before compaction is forced | 10 MB | Enforced via byte-size check in `append`; if exceeded, compaction is triggered before the new entry is written |
| Memory for tombstone set at 500 UUIDs | < 40 KB | 500 × 16 bytes UUID + `Set` overhead |
| Memory for tombstone set at 10,000 UUIDs (extreme) | < 200 KB | Still acceptable; signals a broader delivery failure |

**WAL file size cap policy:** If `fileHandle.seekToEndOfFile()` returns an offset ≥ 10 MB, `append` synchronously triggers `compact()` before writing the new entry. This bounds the file size to `(surviving entries × avg entry size) + 1 new entry`. If the file is still ≥ 10 MB after compaction (e.g., all entries are live), the new entry is written anyway and a `.warn` is logged. The cap is advisory, not a hard limit.

---

## 8. Platform-Specific Notes

### WAL File Location

The WAL file lives in Application Support, not Caches:

```
Library/Application Support/luciq/transport/wal.jsonl
```

This path is constructed as:

```swift
let appSupport = FileManager.default
    .urls(for: .applicationSupportDirectory, in: .userDomainMask)[0]
let walDir = appSupport
    .appendingPathComponent("luciq", isDirectory: true)
    .appendingPathComponent("transport", isDirectory: true)
let walURL = walDir.appendingPathComponent("wal.jsonl")
```

**Why Application Support, not Caches:**
- The OS may purge the `Caches` directory under low-storage pressure without warning.
- Crash payloads and ANR reports are written to the WAL precisely to survive low-storage conditions. If the WAL itself were purged under the same conditions, crash data would be lost.
- `Application Support` is never purged by the OS on iOS. Apple's documentation explicitly reserves `Caches` for re-downloadable content only.

**Directory creation:**

```swift
try FileManager.default.createDirectory(
    at: walDir,
    withIntermediateDirectories: true,
    attributes: nil
)
```

This is idempotent and safe to call on every launch.

### File Protection

The WAL file must be accessible after a device reboot before the user first unlocks the device, so crash reports from a prior session can be uploaded once the network becomes available. The correct protection level is:

```swift
try walURL.setResourceValues({
    var rv = URLResourceValues()
    rv.fileProtection = .completeUntilFirstUserAuthentication
    return rv
}())
```

`.completeUntilFirstUserAuthentication` means:
- File is encrypted at rest.
- File is inaccessible while the device is off or rebooted and not yet unlocked.
- File becomes accessible after the first unlock and remains accessible until the device powers off again, even if the app is backgrounded.

Do not use `.complete` — that would make the file inaccessible after reboot until unlock, blocking the launch-recovery path in scenarios where the SDK starts before the first unlock (e.g., Background App Refresh, VoIP push wakeups).

### iCloud Backup Exclusion

The WAL is transient crash-recovery data. It must not be backed up to iCloud:

```swift
try walURL.setResourceValues({
    var rv = URLResourceValues()
    rv.isExcludedFromBackup = true
    return rv
}())
```

Apply both `fileProtection` and `isExcludedFromBackup` when the file is first created (inside `makeDefaultURL()`).

### iOS 13 FileHandle Compatibility

`FileHandle.seekToEnd()` returning `UInt64` is available from iOS 13.4+. For iOS 13.0–13.3 compatibility, use the non-throwing ObjC-bridged API:

```swift
// iOS 13.0+ safe:
let offset = fileHandle.seekToEndOfFile()   // returns UInt64, non-throwing

// Avoid on iOS < 13.4 (throws variant not available):
// let offset = try fileHandle.seekToEnd()  // iOS 13.4+ only
```

Similarly, `FileHandle.write(_:)` (Data, non-throwing, ObjC-bridged) is available on all iOS 13+ versions. The throwing `write(contentsOf:)` variant requires iOS 13.4+. Use the non-throwing variant and check `errno` after the call if granular error detection is needed, or wrap in `try fileHandle.write(contentsOf: data)` with an availability guard:

```swift
if #available(iOS 13.4, *) {
    try fileHandle.write(contentsOf: jsonData)
} else {
    fileHandle.write(jsonData)   // non-throwing; failures are silent on older OS
}
```

`FileHandle.synchronize()` (non-throwing) is available on all targeted iOS versions.

### Orphaned Temp File Cleanup

If the process is killed during compaction, `wal.jsonl.tmp` may exist on disk at next launch. `FileWALStore.init(fileURL:)` checks for and deletes orphaned temp files at initialisation time:

```swift
let tmpURL = fileURL.deletingLastPathComponent()
    .appendingPathComponent("wal.jsonl.tmp")
if FileManager.default.fileExists(atPath: tmpURL.path) {
    try? FileManager.default.removeItem(at: tmpURL)
}
```

This cleanup happens synchronously in `init`, before the first call to `append` or `pendingPayloads`.

---

## 9. Testing Contract

### Mockable Boundaries

- **`WALStore` (protocol):** The primary seam. Inject a `MockWALStore` (in-memory dictionary) into `NetworkTransport` for all Transport-level unit tests. This decouples Transport retry/priority logic from file I/O entirely.

- **`FileWALStore(fileURL:)`:** In integration tests, pass a URL inside `FileManager.default.temporaryDirectory` rather than the production Application Support path. The temp directory is cleaned up by the OS and avoids test pollution.

- **`WALDecodable` registry:** The static registry is global state. Tests that register types must either use the same production types or reset the registry between test runs. A `FileWALStore._resetRegistry()` internal method (available only in `DEBUG` builds) allows test isolation.

- **`FileHandle` injection:** For unit tests of `FileWALStore` internals (e.g., testing that `synchronize()` is called after every write), inject a `MockFileHandle` via a constructor seam. This is an internal-only capability, not part of the public interface.

- **`DispatchQueue` injection:** Not required. Tests run synchronously by default since `queue.sync` blocks the test thread, making test assertions straightforward without async expectations.

### Key Test Scenarios

| # | Scenario | Expected |
|---|---|---|
| 1 | `append` on first launch (no WAL file exists) | File is created; one line appears in the file; `pendingPayloads()` returns that payload |
| 2 | `append` followed by `remove`; then `pendingPayloads()` called | `pendingPayloads()` returns `[]`; compaction rewrites the file without the tombstoned entry |
| 3 | Process dies after `append` but before `remove`; `FileWALStore` re-initialised | `pendingPayloads()` recovers the payload; priority and `createdAt` match the original |
| 4 | Multiple payloads appended with mixed priorities | `pendingPayloads()` returns them sorted: `.high` items first, then `.normal`, then `.low`; within a priority, oldest `createdAt` first |
| 5 | WAL file contains a malformed JSON line (simulated by writing garbage bytes) | `pendingPayloads()` skips the corrupt line and returns all other valid payloads; no throw |
| 6 | WAL file contains a line with an unregistered `type` discriminator | `pendingPayloads()` skips that line, logs a warning, returns remaining payloads |
| 7 | `remove` called with a `payloadID` not in the WAL | Returns without throwing; subsequent `pendingPayloads()` unaffected |
| 8 | `remove` called 1,000 times without a `pendingPayloads()` call to trigger compaction | Tombstone set grows to 1,000 entries; memory usage is within budget (< 20 KB); no file I/O until threshold or explicit `pendingPayloads()` |
| 9 | Tombstone count exceeds 50% of total line count | `compact()` is triggered automatically; WAL file is rewritten; only live entries remain; tombstone set is cleared |
| 10 | `purge()` called; followed by `pendingPayloads()` | `pendingPayloads()` returns `[]`; WAL file exists but is 0 bytes |
| 11 | `purge()` called; followed by `append()` | New payload is written starting from offset 0; file is valid NDJSON; `pendingPayloads()` returns the new payload |
| 12 | Orphaned `wal.jsonl.tmp` exists at `init` time | Init deletes the orphan; `pendingPayloads()` reads from `wal.jsonl` (intact); no error |
| 13 | `append` called concurrently from two threads | Both writes succeed; file contains exactly two valid lines (serial queue prevents interleaving); no data corruption |
| 14 | WAL file size exceeds 10 MB soft cap | `compact()` is triggered before the new entry is written; file size drops; the new entry is subsequently appended |
| 15 | `payload.encode()` throws during `append` | `append` throws `TransportError.walWriteFailed`; WAL file is unchanged |
| 16 | `FileWALStore.register` called multiple times with the same type | Idempotent; only one entry in registry; no duplicate decoder entries |

---

## 10. Open Questions

- [ ] **WAL format — NDJSON vs. length-prefixed binary:** NDJSON is human-readable and easy to debug (you can `cat wal.jsonl` to inspect it), but it is verbose and requires base64 encoding the payload bytes. A length-prefixed binary format (e.g., 4-byte big-endian frame length + raw bytes) would be more compact and avoid the base64 overhead. Decision should align with the `encode()` wire format agreed with backend. If `encode()` already produces JSON, NDJSON is a natural fit. If `encode()` produces protobuf, binary framing is worth evaluating.

- [ ] **Compaction threshold:** The current spec recommends triggering compaction when `tombstoneSet.count / totalLineCount > 0.5`. Is 50% the right threshold? A lower threshold (e.g., 25%) reduces the window during which duplicate delivery is possible on crash, at the cost of more frequent file rewrites. A higher threshold (e.g., 75%) reduces I/O but increases WAL file bloat.

- [ ] **WAL file location — Application Support confirmed?** The spec recommends `Library/Application Support/luciq/transport/wal.jsonl`. This needs explicit product sign-off. Key question: what happens if the host app's Application Support storage is exhausted? The SDK should degrade gracefully (hold payloads in memory only) rather than crash. Does the team want a configurable fallback directory?

- [ ] **Type registry — init-time vs. DI:** The current design uses a global static registry populated at `NetworkTransport.init` time. An alternative is dependency injection: `FileWALStore.init(fileURL:, decoders: [any WALDecodable.Type])`. The DI approach is more testable and avoids global mutable state, but it requires callers to know and pass all payload types explicitly. Which approach does the team prefer?

- [ ] **Duplicate delivery guarantee on the backend:** If `WALStore.remove(payloadID:)` fails after a successful HTTP 200 (e.g., tombstone OOM, or the app is killed between the HTTP response and the remove call), the payload will be retransmitted on next launch. The backend must deduplicate on `payloadID` to maintain exactly-once semantics from the user's perspective. Is idempotent ingestion on `payloadID` guaranteed in the v2 ingestion contract (T6)?

- [ ] **Maximum WAL file size — hard limit behaviour:** The spec defines a 10 MB soft cap that triggers compaction. What happens if the WAL exceeds the cap after compaction (i.e., all entries are live)? Options: (a) write the new entry anyway and log a warning (current proposal); (b) evict oldest `.low`-priority entries; (c) return `TransportError.walWriteFailed` and let the Transport hold the payload in memory only. Options (b) and (c) guarantee bounded file size but introduce data loss or in-memory-only durability for low-priority items.

- [ ] **Single WAL file vs. per-priority files:** The current design uses a single `wal.jsonl` file for all payload types and priorities. An alternative is one file per priority tier (`wal-high.jsonl`, `wal-normal.jsonl`, `wal-low.jsonl`). This simplifies the sort step in `pendingPayloads()` and allows independent size caps per tier, but introduces three `FileHandle` objects and three `fsync` calls per `append`.

- [ ] **Crash-path synchronous WAL write:** Standard Swift Concurrency and `DispatchQueue.sync` cannot be scheduled from a signal handler context (e.g., SIGABRT, EXC_BAD_ACCESS handlers). If the Crash Reporting plugin needs to write a crash payload directly into the WAL from a crash signal handler, a separate signal-safe write path is required (e.g., a dedicated POSIX `write(2)` call with no locking). This coordination is out of scope for the WAL spec itself but the WAL design must not block this use case. Needs alignment with the Crash Reporting plugin spec.

- [ ] **WAL schema versioning:** The `WALEnvelope` struct is currently unversioned. If a field is added or the encoding of an existing field changes across SDK versions, older SDK versions will encounter unknown keys or missing fields when reading a WAL written by a newer SDK. Consider adding a `version: Int` field to `WALEnvelope` (e.g., `1`) to allow future decoders to identify and handle schema-upgraded lines.

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial draft from architecture docs and SDK-006 parent spec |
