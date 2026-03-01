# Component Spec: Debug Transports (ConsoleTransport & FileTransport)

> **Spec ID:** SDK-006.2
> **Parent Module:** SDK-006 (Transmission)
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** T6 (Transport Contract), T23 (Transport Implementation) — debug variants

---

## 1. Responsibility

**Does:**
- Provides two lightweight, fire-and-forget implementations of the `Transport` protocol intended exclusively for development and testing environments.
- `ConsoleTransport` writes encoded payload bytes as human-readable text to a Swift `TextOutputStream` (defaulting to stdout). It is the SDK's automatic fallback when `NetworkTransport` fails to initialize (see SDK-010, §5).
- `FileTransport` writes encoded payloads as newline-delimited JSON (NDJSON) to a developer-specified file on disk, enabling offline inspection, automated integration test capture, and QA reproduction bundles.

**Does not:**
- Deliver payloads to any remote backend. Neither transport makes network calls.
- Maintain a write-ahead log (WAL) or a retry queue. Both are strictly fire-and-forget.
- Apply rate limiting, batching, or priority-based ordering. All enqueued payloads are processed unconditionally in order of submission.
- Participate in background URLSession delivery. Neither transport survives process suspension.
- Encrypt, compress, or otherwise transform the output of `payload.encode()`. The raw encoded bytes are written as-is (interpreted as UTF-8).
- Replace `NetworkTransport` in any production context. Usage must be limited to `#if DEBUG` call sites or test targets.

---

## 2. Public Interface

```swift
import Foundation

// MARK: - Transport protocol (from SDK-006)

/// The single communication contract between the SDK Client and a delivery medium.
/// Conforming types must be safe to call from any thread or Swift Concurrency task.
public protocol Transport: AnyObject, Sendable {

    /// Enqueue a single payload for transmission. Returns immediately.
    /// The transport decides when (and whether) to write or send the payload.
    func enqueue(_ payload: any TransmittablePayload)

    /// Enqueue multiple payloads atomically. Semantically equivalent to calling
    /// `enqueue(_:)` for each element in order, but implementations may
    /// batch the writes under a single lock acquisition.
    func enqueue(_ payloads: [any TransmittablePayload])

    /// Flush all pending payloads. Resolves when the flush attempt is complete.
    /// For debug transports this is either a no-op (ConsoleTransport) or a
    /// synchronization of OS I/O buffers (FileTransport).
    func flush() async

    /// The number of payloads currently waiting to be written.
    /// Both debug transports always return 0 (no internal queue).
    var pendingCount: Int { get }
}

// MARK: - ConsoleTransport

/// Debug variant of `Transport` that writes encoded payload bytes to a Swift
/// `TextOutputStream`. Defaults to stdout.
///
/// Intended for development builds only. Never use in production builds.
/// Guard usage at call sites with `#if DEBUG`.
///
/// Lifecycle integration (SDK-010):
///   When `NetworkTransport` initialization fails (e.g., invalid configuration,
///   missing entitlement), `SDKBootstrapper` falls back to `ConsoleTransport`
///   and logs a prominent warning. The SDK continues to activate in degraded mode.
///
/// Concurrency:
///   `@unchecked Sendable` because it guards all stream writes with an `NSLock`.
///   The lock is only acquired when a custom `TextOutputStream` is provided;
///   stdout writes are treated as inherently serialized by the OS.
///
/// Output format:
///   Each payload is written as a block separated from adjacent blocks:
///   ```
///   --- PAYLOAD [<priority>] id=<payloadID> ---
///   <UTF-8 JSON produced by payload.encode()>
///   ```
///   If `payload.encode()` produces non-UTF-8 bytes, the raw hex is written
///   with a warning prefix instead.
public final class ConsoleTransport: Transport, @unchecked Sendable {

    // MARK: Initializer

    /// Creates a new `ConsoleTransport`.
    ///
    /// - Parameter outputStream: The stream to write payloads to.
    ///   Pass `nil` (the default) to write to stdout via `Swift.print`.
    ///   Pass a custom `TextOutputStream` — for example, an in-memory
    ///   string buffer — to capture output in tests.
    ///
    /// Example (default — stdout):
    /// ```swift
    /// #if DEBUG
    /// let transport = ConsoleTransport()
    /// #endif
    /// ```
    ///
    /// Example (custom stream for test capture):
    /// ```swift
    /// var buffer = StringOutputStream()
    /// let transport = ConsoleTransport(outputStream: buffer)
    /// ```
    public init(outputStream: (any TextOutputStream)? = nil)

    // MARK: Transport conformance

    /// Encodes `payload` and writes the result synchronously to the output stream.
    ///
    /// Steps:
    ///   1. Call `payload.encode()` to obtain `Data`.
    ///   2. Attempt to decode as UTF-8; fall back to hex representation on failure.
    ///   3. Acquire `NSLock` (custom stream only).
    ///   4. Write the formatted block to the stream.
    ///   5. Release lock.
    ///
    /// If `encode()` throws, the error is logged to stderr and the payload is skipped.
    /// This method never throws and never blocks the caller beyond synchronous I/O.
    public func enqueue(_ payload: any TransmittablePayload)

    /// Calls `enqueue(_:)` for each element in `payloads`, in order.
    /// The lock (if a custom stream is active) is acquired and released per payload,
    /// not once for the entire array, to keep individual write latency bounded.
    public func enqueue(_ payloads: [any TransmittablePayload])

    /// No-op. All writes in `ConsoleTransport` are synchronous; there is nothing
    /// to flush. Resolves immediately.
    public func flush() async

    /// Always returns `0`. `ConsoleTransport` maintains no internal queue.
    public var pendingCount: Int { get }
}

// MARK: - FileTransport

/// Debug / audit variant of `Transport` that writes encoded payloads as
/// newline-delimited JSON (NDJSON) to a file on disk.
///
/// Use cases:
///   - Automated integration tests that assert on captured payloads.
///   - QA engineers inspecting full SDK output without a backend.
///   - Offline reproducibility bundles attached to bug reports.
///
/// File behavior:
///   - If the file does not exist, it is created on `FileTransport.init(fileURL:)`.
///   - If the file already exists, new payloads are appended (content is preserved).
///   - Each payload occupies exactly one line: `<JSON>\n`.
///   - The file is NOT encrypted. Use only in development environments.
///   - File protection class and access group are the caller's responsibility.
///
/// Concurrency:
///   `@unchecked Sendable` because all file operations are serialized on an
///   internal `DispatchQueue` named `"com.luciq.sdk.transport.file"`.
///   `enqueue(_:)` is synchronous from the caller's perspective (dispatches
///   asynchronously to the queue); `flush() async` bridges back to async via
///   `withCheckedContinuation`.
public final class FileTransport: Transport, @unchecked Sendable {

    // MARK: Initializer

    /// Creates a new `FileTransport` targeting `fileURL`.
    ///
    /// If the file at `fileURL` does not exist, it is created immediately.
    /// If creation fails, the error is logged prominently; subsequent calls to
    /// `enqueue(_:)` will log the error and skip the payload rather than crash.
    ///
    /// - Parameter fileURL: The destination file URL. Must be a `file://` URL
    ///   pointing to a writable location. For tests, prefer a path under
    ///   `FileManager.default.temporaryDirectory` so the file is automatically
    ///   cleaned up after the test run.
    ///
    /// Example (integration test):
    /// ```swift
    /// let url = FileManager.default.temporaryDirectory
    ///     .appendingPathComponent("sdk-payloads-\(UUID().uuidString).ndjson")
    /// let transport = FileTransport(fileURL: url)
    /// defer { try? FileManager.default.removeItem(at: url) }
    /// ```
    public init(fileURL: URL)

    // MARK: Transport conformance

    /// Encodes `payload` and appends the result as one NDJSON line to the file.
    ///
    /// Steps:
    ///   1. Dispatch asynchronously to the internal serial queue.
    ///   2. Call `payload.encode()` to obtain `Data`.
    ///   3. Append `<data>\n` to the file using `FileHandle.write(_:)`.
    ///
    /// `enqueue(_:)` returns immediately to the caller; the actual write is
    /// asynchronous. If `encode()` throws, the error is logged and the payload
    /// is skipped. If the file write fails (e.g., disk full), the error is logged
    /// and the `FileHandle` is left open for future writes.
    public func enqueue(_ payload: any TransmittablePayload)

    /// Dispatches `enqueue(_:)` for each element in `payloads` to the internal
    /// serial queue as a single block, preserving order and minimizing queue
    /// task overhead.
    public func enqueue(_ payloads: [any TransmittablePayload])

    /// Calls `FileHandle.synchronize()` on the internal queue to flush OS write
    /// buffers to disk. Suspends the caller until synchronization completes.
    ///
    /// If `FileHandle.synchronize()` fails, the error is logged; data already
    /// handed to the OS page cache may or may not be on disk.
    public func flush() async

    /// Always returns `0`. `FileTransport` maintains no internal queue;
    /// payloads are dispatched directly to the serial write queue.
    public var pendingCount: Int { get }
}
```

### Output format details

#### ConsoleTransport output block

```
--- PAYLOAD [normal] id=3F2504E0-4F89-11D3-9A0C-0305E82C3301 ---
{"payloadID":"3F2504E0-4F89-11D3-9A0C-0305E82C3301","type":"non_fatal",...}
```

The `[<priority>]` token maps directly from `TransmissionPriority`:

| `TransmissionPriority` | Token |
|---|---|
| `.low` | `[low]` |
| `.normal` | `[normal]` |
| `.high` | `[high]` |

If the encoded `Data` cannot be decoded as UTF-8, the fallback line is:
```
--- PAYLOAD [high] id=<UUID> (non-UTF-8 — hex follows) ---
<hex string>
```

#### FileTransport NDJSON line

Each line is exactly the raw bytes produced by `payload.encode()`, followed by a single `0x0A` newline byte. No wrapper, no metadata prefix. The file is valid NDJSON: one JSON object per line.

```
{"payloadID":"3F2504E0-...","type":"crash","timestamp":1709251200000000000,...}
{"payloadID":"7C7E4B01-...","type":"non_fatal","timestamp":1709251201000000000,...}
```

---

## 3. Dependencies

| Dependency | Interface | Direction | Purpose |
|---|---|---|---|
| `TransmittablePayload` (00-shared-types) | Protocol | Inbound | Only data contract accepted; `encode()` produces the bytes written to stream or file |
| `TransmissionPriority` (00-shared-types) | Enum | Inbound | Read from `payload.priority` to construct the console output separator line |
| `Transport` (SDK-006) | Protocol | Implemented | Both classes conform; callers depend only on this abstraction |
| `Foundation.FileHandle` | Framework | Outbound (FileTransport only) | Append-mode file I/O; `write(_:)` and `synchronize()` |
| `Foundation.FileManager` | Framework | Outbound (FileTransport only) | File existence check and creation at init |
| `Foundation.DispatchQueue` | Framework | Internal (FileTransport only) | Internal serial queue serializing all file operations |
| `Swift.TextOutputStream` | Standard library | Inbound (ConsoleTransport) | Custom output target; `nil` defaults to `Swift.print` (stdout) |
| `Foundation.NSLock` | Framework | Internal (ConsoleTransport) | Guards writes to a custom `TextOutputStream` |
| SDK-010 (SDKBootstrapper) | Consumer | Inbound | Instantiates `ConsoleTransport` as fallback when `NetworkTransport` init fails |

---

## 4. Data Flow

### ConsoleTransport: enqueue flow

```
Caller (any thread)
  │
  │  transport.enqueue(payload)          // synchronous call
  ▼
ConsoleTransport.enqueue(_:)
  │
  ├─ payload.encode() throws?
  │     YES → fputs(error description, stderr)
  │            return                    // payload skipped
  │
  │     NO  → data: Data
  │
  ├─ String(data: data, encoding: .utf8)
  │     nil → fallback to hex string + warning prefix
  │
  ├─ Build formatted block:
  │     "--- PAYLOAD [\(priority)] id=\(payloadID) ---\n\(body)\n"
  │
  ├─ Custom stream?
  │     YES → lock.lock()
  │            stream.write(block)
  │            lock.unlock()
  │
  │     NO  → Swift.print(block)         // stdout, no lock needed
  │
  └─ return                              // caller unblocked
```

### FileTransport: enqueue flow

```
Caller (any thread)
  │
  │  transport.enqueue(payload)          // returns immediately
  ▼
FileTransport.enqueue(_:)
  │
  └─ fileQueue.async {                   // dispatched; caller is free
       │
       ├─ fileHandle == nil?
       │     YES → log error, return     // init failed; skip payload
       │
       ├─ payload.encode() throws?
       │     YES → log error, return     // payload skipped
       │
       │     NO  → data: Data
       │
       ├─ fileHandle.write(data)         // append payload bytes
       ├─ fileHandle.write(newline)      // append 0x0A
       │
       ├─ write error (disk full, etc.)?
       │     YES → log error             // fileHandle stays open
       │
       └─ }                             // dispatch block ends
```

### FileTransport: flush flow

```
Caller (async context)
  │
  │  await transport.flush()
  ▼
FileTransport.flush() async
  │
  └─ withCheckedContinuation { continuation in
         fileQueue.async {
           fileHandle?.synchronize()     // flush OS page cache to disk
           continuation.resume()
         }
     }
  │
  └─ returns to caller                  // OS buffers flushed (or error logged)
```

### SDK fallback scenario (SDK-010 integration)

When `Luciq.configure(appToken:)` runs the STARTING sequence:

```
SDKBootstrapper (SDK-010)
  │
  ├─ attempt: NetworkTransport(configuration: ...) throws
  │     success → use NetworkTransport           (normal path)
  │
  │     failure → log: "[Luciq] WARNING: NetworkTransport init failed: \(error)."
  │               log: "[Luciq] Falling back to ConsoleTransport. No data will"
  │               log: "        be delivered to the backend."
  │
  │               ConsoleTransport()             (degraded path)
  │                 └─ injected into Client as the active Transport
  │
  └─ SDK continues to ACTIVATED state
       (all plugins start; payloads are written to console instead of network)
```

The caller (host application) observes no crash. Payloads appear in the Xcode console. The degraded state should surface as an SDK internal log at `.error` level visible to developers with `sdkLogLevel = .debug`.

---

## 5. Error Handling

| Failure | Transport | Behavior | Recoverable? |
|---|---|---|---|
| `payload.encode()` throws | `ConsoleTransport` | Log error description to stderr via `fputs(_:_:)`; skip payload; continue | No |
| Custom `TextOutputStream` write throws / crashes | `ConsoleTransport` | Log error to stderr; skip payload. (`TextOutputStream.write` is non-throwing by protocol; implementations that fail silently must document this.) | No |
| `payload.encode()` throws | `FileTransport` | Log error (SDK internal logger at `.error` level); skip payload; dispatch queue continues processing subsequent payloads | No |
| File creation fails at `FileTransport.init` | `FileTransport` | Log error prominently at `.error` level; store `nil` for `fileHandle`; all subsequent `enqueue` calls log and skip | No — init should be treated as a configuration error; caller should validate `fileURL` is writable before constructing |
| File write fails (e.g., disk full) | `FileTransport` | Log error at `.error` level; skip that payload; `fileHandle` remains open so future writes can succeed if space becomes available | Partial — future writes may succeed if disk space is freed |
| `FileHandle.synchronize()` fails during `flush()` | `FileTransport` | Log error at `.error` level; `flush()` still resolves (continuation is resumed); data in the OS page cache may or may not be on disk | Partial — OS may have already committed some data |
| `NetworkTransport` init fails (triggers ConsoleTransport fallback) | SDK-010 / `ConsoleTransport` | SDK activates in degraded mode; `ConsoleTransport` is the active transport; warning logged at startup | Partial — SDK is functional but payloads are lost at process exit |

---

## 6. Threading & Concurrency

Both transports are declared `@unchecked Sendable` because their internal synchronization is implemented below the Swift Concurrency checker's visibility. Conformance is correct because all mutable state is guarded as described below.

### ConsoleTransport

```swift
public final class ConsoleTransport: Transport, @unchecked Sendable {
    private var outputStream: (any TextOutputStream)?
    private let lock = NSLock()           // guards outputStream only

    // stdout path: Swift.print() is documented as thread-safe on Apple platforms.
    // Custom stream path: lock acquired before every write and released after.
}
```

- `enqueue(_:)` is fully synchronous. The caller blocks for the duration of the stream write (typically < 1 ms).
- `flush() async` suspends and resumes immediately (no-op body) — no work is dispatched.
- `pendingCount` is a constant getter returning `0`; no synchronization needed.
- The `NSLock` is only acquired when `outputStream != nil` (custom stream). The default stdout path relies on `Swift.print`, which is thread-safe on Darwin.

### FileTransport

```swift
public final class FileTransport: Transport, @unchecked Sendable {
    private var fileHandle: FileHandle?
    private let fileQueue = DispatchQueue(
        label: "com.luciq.sdk.transport.file",
        qos: .utility
    )
    // fileHandle is read and written exclusively on fileQueue.
}
```

- All accesses to `fileHandle` occur on `fileQueue`. No locks are needed because the queue is serial.
- `enqueue(_:)` returns immediately to the caller. Work is dispatched with `fileQueue.async { }`.
- `enqueue(_ payloads:)` dispatches a single block that iterates the array, reducing queue overhead for batch calls.
- `flush() async` uses `withCheckedContinuation` to bridge from the Swift Concurrency runtime to `fileQueue`:

```swift
public func flush() async {
    await withCheckedContinuation { continuation in
        fileQueue.async {
            self.fileHandle?.synchronize()
            continuation.resume()
        }
    }
}
```

- `pendingCount` is a constant getter returning `0`. It is safe to read from any context.
- There is no risk of priority inversion: `fileQueue` uses `.utility` QoS. If a high-priority caller awaits `flush()`, the continuation resumes on the caller's executor after the queue block completes — standard Swift Concurrency behavior.

---

## 7. Performance Constraints

| Metric | Budget | Notes |
|---|---|---|
| `ConsoleTransport.enqueue(_:)` wall-clock latency (single payload, stdout) | < 5 ms | Dominated by stdout I/O. `encode()` is the caller's responsibility and not counted here. |
| `ConsoleTransport.enqueue(_:)` wall-clock latency (single payload, custom stream) | < 5 ms | Includes `NSLock` acquisition and release. |
| `FileTransport.enqueue(_:)` call-site latency (dispatch overhead only) | < 1 ms | The call returns after `fileQueue.async { }` enqueues the block. Actual file write is asynchronous. |
| `FileTransport` file write per payload (on the dispatch queue) | < 10 ms | Assumes a writable local filesystem (not a network volume). SSD writes for a single NDJSON line are typically sub-millisecond. |
| `FileTransport.flush()` latency | < 20 ms | `FileHandle.synchronize()` on a local SSD. Network volumes or heavily loaded storage may exceed this. |
| Memory overhead — both transports | < 100 KB | Neither transport allocates a queue. The only retained memory is the `FileHandle` / stream reference and the internal queue. |
| `pendingCount` read latency | < 0.01 ms | Constant return of `0`; no synchronization. |

Neither transport imposes backpressure on the caller. If the caller enqueues faster than the file can be written (FileTransport), work accumulates in the `DispatchQueue`'s internal buffer. There is no bound on this buffer. In practice this is not a concern for development/test use, but callers should not enqueue thousands of payloads per second against `FileTransport` in tight loops without interleaving `await flush()` calls.

---

## 8. Platform-Specific Notes

### DEBUG guard — ConsoleTransport

`ConsoleTransport` must never be used in App Store distribution builds. Enforce this at every call site:

```swift
#if DEBUG
let transport: any Transport = ConsoleTransport()
#else
// NetworkTransport or another approved transport
#endif
```

The SDK's own fallback path in `SDKBootstrapper` (SDK-010) must also be wrapped in `#if DEBUG` so that the fallback is compiled out in release builds. If `NetworkTransport` init fails in a release build, the SDK should log the failure and deactivate rather than silently falling back to a no-op console transport.

Consider annotating the class with `@available(*, deprecated, message: "ConsoleTransport is for DEBUG use only.")` in release configurations, or mark the module as `INTERNAL` with conditional compilation.

### File location — FileTransport

The SDK does not dictate where `FileTransport` writes its output. Callers choose the `fileURL`. Recommended conventions:

| Use case | Recommended location |
|---|---|
| Automated unit / integration tests | `FileManager.default.temporaryDirectory.appendingPathComponent("luciq-<UUID>.ndjson")` — cleaned up with `defer { try? FileManager.default.removeItem(at: url) }` |
| Manual QA inspection | `FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first!.appendingPathComponent("luciq-debug.ndjson")` — visible in Xcode's device file browser |
| QA reproduction bundle | Include the NDJSON file as an attachment in the bug report bundle alongside the session directory |

The SDK does not create or manage the parent directory of `fileURL`. If the parent directory does not exist, `FileHandle` creation will fail. Callers are responsible for ensuring the parent directory exists before constructing `FileTransport`.

### File protection

The output file's data protection class defaults to whatever `FileManager.default.createFile(atPath:contents:attributes:)` applies based on the app's entitlements and Info.plist settings. The SDK does not force any particular protection class. For test environments this is usually `NSFileProtectionCompleteUntilFirstUserAuthentication`. If the file must be accessible while the device is locked (e.g., for background test runners), the caller must set `NSFileProtectionNone` or an appropriate class via file attributes at creation time.

### No background URLSession

Neither `ConsoleTransport` nor `FileTransport` registers a background `URLSession`. They have no out-of-process delivery capability. If the app is suspended or terminated, any payloads already dispatched to `FileTransport`'s queue but not yet written to disk are lost. Call `await transport.flush()` before entering background to minimize data loss:

```swift
// In AppDelegate or SceneDelegate:
func sceneDidEnterBackground(_ scene: UIScene) {
    Task {
        await transport.flush()  // ensure OS buffers are committed
    }
}
```

### No App Extension constraints

`ConsoleTransport` uses only `Swift.print` (stdout) or a caller-provided `TextOutputStream`. It has no UIKit dependency and is safe to use in App Extensions.

`FileTransport` uses `Foundation.FileHandle` and `DispatchQueue`, both of which are available in App Extensions. The caller must ensure the `fileURL` is accessible from the extension's sandbox (shared App Group container if needed).

### Minimum deployment target

Both transports require iOS 13.0 (SDK v2 minimum). `withCheckedContinuation` (used in `FileTransport.flush()`) requires Swift 5.5 / Xcode 13+, which is within the SDK v2 toolchain requirement (Swift 5.9+, Xcode 15+).

---

## 9. Testing Contract

### Mockable boundaries

| Boundary | How to substitute in tests |
|---|---|
| `Transport` protocol | Replace `ConsoleTransport` or `FileTransport` with any conforming mock in Gateway/Client unit tests |
| `TextOutputStream` (ConsoleTransport) | Inject a `StringOutputStream` (in-memory buffer) to capture and assert on console output without touching stdout |
| `fileURL` (FileTransport) | Pass a `FileManager.default.temporaryDirectory` URL; assert file contents after flush; clean up in `tearDown` |
| `FileHandle` (FileTransport internal) | Not directly injectable via the public API. Test via the file URL: read the file after `flush()` and assert NDJSON content |
| `DispatchQueue` (FileTransport internal) | Not injectable. Tests should `await transport.flush()` to synchronize before asserting file contents |

### StringOutputStream helper (for ConsoleTransport tests)

```swift
/// In-memory TextOutputStream for test capture.
struct StringOutputStream: TextOutputStream {
    private(set) var output: String = ""
    mutating func write(_ string: String) {
        output += string
    }
}
```

### Test scenarios

| # | Scenario | Transport | Expected outcome |
|---|---|---|---|
| 1 | `enqueue` a single payload with a valid `encode()` → stdout (default stream) | `ConsoleTransport` | A block matching `--- PAYLOAD [normal] id=<UUID> ---\n<JSON>\n` appears in captured stdout or injected stream |
| 2 | `enqueue` a payload whose `encode()` throws | `ConsoleTransport` | No output written to stream; error description written to stderr; `pendingCount` remains 0 |
| 3 | `enqueue` payloads with `.low`, `.normal`, `.high` priorities in that order | `ConsoleTransport` | Three blocks appear in the stream in submission order; priority tokens `[low]`, `[normal]`, `[high]` are present in respective blocks |
| 4 | `flush()` called on `ConsoleTransport` | `ConsoleTransport` | Returns immediately (no-op); no writes occur; caller is not blocked |
| 5 | `pendingCount` read immediately after `enqueue` | `ConsoleTransport` | Returns `0` |
| 6 | `ConsoleTransport` called concurrently from 10 threads with a custom stream | `ConsoleTransport` | All 10 payloads appear in the stream; no interleaved partial writes; no crash |
| 7 | `enqueue` a single payload with a valid `encode()` | `FileTransport` | After `await flush()`, file at `fileURL` contains exactly one NDJSON line equal to the encoded data followed by `\n` |
| 8 | `enqueue` N payloads sequentially | `FileTransport` | After `await flush()`, file contains exactly N lines; each line parses as valid JSON; order matches submission order |
| 9 | `enqueue` a payload whose `encode()` throws | `FileTransport` | After `await flush()`, file is unchanged (or empty if first call); error logged; `pendingCount` remains 0 |
| 10 | `FileTransport` initialized with a `fileURL` in a non-existent directory | `FileTransport` | Init logs a prominent error; subsequent `enqueue` calls log and skip; no crash; `flush()` resolves immediately |
| 11 | `FileTransport` initialized with a `fileURL` pointing to an existing file with prior content | `FileTransport` | New payloads are appended after existing content; pre-existing lines are not modified or deleted |
| 12 | `flush()` called on `FileTransport` | `FileTransport` | Suspends caller; returns after `FileHandle.synchronize()` completes; file content is on disk (verifiable by reading the file after flush) |
| 13 | Concurrent `enqueue` calls from multiple threads | `FileTransport` | After `await flush()`, all payloads are present; no torn writes; file is valid NDJSON |
| 14 | `NetworkTransport` init fails in `SDKBootstrapper`; `ConsoleTransport` instantiated as fallback | Integration (SDK-010) | SDK reaches `.activated` state; subsequent `Client.submit(event)` calls produce console output; no crash; warning logged at `.error` level |
| 15 | `enqueue(_ payloads:)` with an empty array | Both | No output written; no crash; `pendingCount` remains 0 |

---

## 10. Open Questions

- [ ] **Console output format**: The current spec uses `--- PAYLOAD [priority] id=<UUID> ---` as the separator. Should this include a timestamp (e.g., nanoseconds since epoch, or ISO-8601)? Should it include the payload type if available? A richer separator aids manual reading but couples `ConsoleTransport` to payload internals it is otherwise agnostic to.

- [ ] **NDJSON vs. binary for FileTransport**: The spec mandates NDJSON (one JSON line per payload). An alternative is to use the raw bytes produced by `payload.encode()` with a length-prefix framing (e.g., 4-byte big-endian length + payload bytes). Binary format is more compact and aligns with potential protobuf output from `encode()`, but NDJSON is human-readable and trivially inspectable with `jq`. Which format does the QA tooling need?

- [ ] **Max file size for FileTransport**: There is currently no upper bound on the file written by `FileTransport`. A long test run could produce a very large file. Should `FileTransport` support a `maxFileSizeBytes` parameter that causes the file to be rotated (renamed with a timestamp suffix) when exceeded? Or is cleanup solely the caller's responsibility?

- [ ] **ConsoleTransport in release fallback**: The current spec says the SDK-010 fallback to `ConsoleTransport` must be wrapped in `#if DEBUG`. If `NetworkTransport` init fails in a release build, there is no fallback transport — the SDK deactivates. Is silent deactivation on transport failure acceptable in production? An alternative is a `NullTransport` that silently drops payloads without writing anything, which could be included in release builds without the data-exposure risk of `ConsoleTransport`.

- [ ] **Stderr vs. SDK logger for ConsoleTransport errors**: Encoding errors are currently specified to go to `stderr` via `fputs`. Should these instead route through the SDK's own internal logger (`SDKLogger`) so they respect the configured `sdkLogLevel` and can be suppressed in test environments that do not want noise on stderr?

- [ ] **FileTransport `fileURL` validation at init**: Should `FileTransport.init(fileURL:)` be a throwing initializer (`init(fileURL:) throws`) so that callers are forced to handle file creation failure at the point of construction rather than discovering it silently at the first `enqueue` call? The current spec uses a non-throwing init that logs on failure. A throwing init is more explicit but breaks the uniform `Transport` factory pattern used in SDK-010.

- [ ] **Encoding format assumption**: `ConsoleTransport` decodes `payload.encode()` output as UTF-8 to produce human-readable console output. If `TransmittablePayload.encode()` is standardized on a binary format (protobuf, MessagePack) rather than JSON, the UTF-8 decode will fail for every payload, always falling back to hex output. The spec should be updated once the wire format is finalized (see SDK-006 §10).

- [ ] **ConsoleTransport output stream lifetime**: The `TextOutputStream` is stored as `any TextOutputStream`. If the caller passes a stream backed by a value type (struct), mutations to the stream after construction will not be reflected unless the storage is a class-based wrapper. Should the interface require `AnyObject & TextOutputStream` or use a closure `((String) -> Void)` instead to avoid this gotcha?

- [ ] **`enqueue` lock granularity in ConsoleTransport**: The spec acquires and releases the `NSLock` per payload in `enqueue(_ payloads:)`. An alternative is to acquire once for the entire array, reducing lock overhead but holding the lock longer. Which granularity is preferred — minimal lock hold time, or minimal lock acquisitions?

- [ ] **FileTransport QoS**: The internal `DispatchQueue` uses `.utility` QoS. For integration tests where `FileTransport` is the primary transport and the test thread awaits `flush()`, a higher QoS (`.userInitiated`) might reduce test latency. Should `FileTransport.init` accept a `qos: DispatchQoS` parameter, or is `.utility` fixed?

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial draft — SDK-006.2 component spec for ConsoleTransport and FileTransport |
