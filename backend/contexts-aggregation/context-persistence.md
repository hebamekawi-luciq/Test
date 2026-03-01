# Component Spec: Context Persistence

> **Spec ID:** SDK-004.2
> **Parent Module:** SDK-004 (Contexts Aggregation)
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** T4 (Contexts Hub Contract), T21 (Contexts Hub Implementation) — persistence subsystem

---

## 1. Responsibility

`ContextPersistence` is the synchronous persistence boundary for `UserContext` within `DefaultContextsHub`. Its sole responsibility is to durably read, write, and clear user context data across app launches — without exposing any storage mechanism to the caller.

### What it owns

- Loading a previously persisted `UserContext` on SDK initialization.
- Saving the full `UserContext` whenever it is mutated by the actor.
- Clearing all persisted context on `logout()` or explicit reset calls.
- Routing PII fields (userID, email, name) to Keychain and non-PII fields (customAttributes) to UserDefaults.

### What it does NOT own

- Any business logic over the stored data (merging, diffing, validation).
- Deciding *when* to persist — that responsibility belongs to `DefaultContextsHub`.
- Asynchronous scheduling. The contract is deliberately synchronous so that `DefaultContextsHub` can call these methods inside its actor executor without `await`, keeping writes atomic from the actor's perspective.
- Keychain entitlement provisioning or App Group setup — those are the host app's responsibility; this component only consumes them.

### Design rationale: synchronous contract

`DefaultContextsHub` is a Swift actor. If `ContextPersistence` methods were `async`, the actor would `await` mid-mutation, releasing its executor and allowing re-entrant calls. A second mutation arriving during that gap could interleave with the first, producing partial or inconsistent state. By keeping all persistence calls synchronous, the actor holds its executor for the entire read-modify-write cycle, and atomicity is guaranteed without any explicit locking in the hub itself.

The trade-off is that slow Keychain operations block the actor executor for their duration (typically < 5 ms; see Section 7). This is an acceptable cost given the infrequency of context mutations.

---

## 2. Public Interface

### 2.1 `ContextPersistence` Protocol

```swift
import Foundation

// MARK: - ContextPersistence

/// Synchronous persistence boundary for user context.
///
/// Synchronous contract is intentional: `DefaultContextsHub` calls these
/// methods inside its own actor executor. Awaiting during a mutation would
/// yield the executor, allowing re-entrant calls to observe partial state.
/// Keeping writes synchronous preserves atomicity without additional locking.
///
/// - Note: Conforming types must be `Sendable` because `DefaultContextsHub`
///   stores a reference to the persistence object and the actor may be
///   accessed from any Swift concurrency context.
public protocol ContextPersistence: Sendable {

    /// Loads the previously persisted user context, or `nil` if nothing has
    /// ever been stored (all fields absent and `customAttributes` is empty).
    func loadUserContext() -> UserContext?

    /// Persists `context`, overwriting any previously stored values.
    /// A `nil` field in `context` deletes the corresponding stored value.
    func saveUserContext(_ context: UserContext)

    /// Removes all persisted user context data.
    /// After this call, `loadUserContext()` must return `nil`.
    func clearUserContext()
}
```

### 2.2 `KeychainContextPersistence` (Production — Default)

`KeychainContextPersistence` is the default production implementation. PII fields (`userID`, `email`, `name`) are stored in Keychain under the `kSecClassGenericPassword` item class. The `customAttributes` dictionary is JSON-encoded and stored in a named `UserDefaults` suite.

#### Keychain field mapping

| `UserContext` field | Keychain `kSecAttrAccount` key | `kSecAttrAccessible` |
|---|---|---|
| `userID` | `"com.luciq.sdk.userID"` | `kSecAttrAccessibleAfterFirstUnlock` |
| `email` | `"com.luciq.sdk.email"` | `kSecAttrAccessibleAfterFirstUnlock` |
| `name` | `"com.luciq.sdk.name"` | `kSecAttrAccessibleAfterFirstUnlock` |

All three items share the service identifier `"com.luciq.sdk"` (`kSecAttrService`).

#### UserDefaults configuration

| Setting | Value |
|---|---|
| Suite name | `"com.luciq.sdk.contexts"` |
| Key | `"customAttributes"` |
| Stored type | JSON-encoded `Data` representing `[String: String]` |

Never use `UserDefaults.standard` — the named suite avoids collisions with host-app keys and enables optional App Group sharing.

#### Full implementation

```swift
import Foundation
import Security

// MARK: - KeychainContextPersistence

/// Production `ContextPersistence` implementation.
///
/// - PII fields (`userID`, `email`, `name`) → Keychain (`kSecClassGenericPassword`).
/// - Non-PII fields (`customAttributes`) → named `UserDefaults` suite.
///
/// Thread-safety:
/// - Keychain `SecItem*` APIs are thread-safe at the system level.
/// - `UserDefaults` `set(_:forKey:)` and `data(forKey:)` are thread-safe.
/// - The type itself is `Sendable`; no additional locking is required.
///
/// App Extension support:
/// - Supply `keychainAccessGroup` to share Keychain items with extensions
///   or other apps in the same App Group. The host app and all extensions
///   must declare the same access group in their entitlements.
public final class KeychainContextPersistence: ContextPersistence, Sendable {

    // MARK: - Constants

    private enum Keys {
        static let service         = "com.luciq.sdk"
        static let userID          = "com.luciq.sdk.userID"
        static let email           = "com.luciq.sdk.email"
        static let name            = "com.luciq.sdk.name"
        static let customAttributes = "customAttributes"
        static let defaultsSuite   = "com.luciq.sdk.contexts"
    }

    // MARK: - Properties

    /// Optional Keychain access group for sharing items across App Group members.
    /// When set, `kSecAttrAccessGroup` is added to every Keychain query.
    private let keychainAccessGroup: String?

    /// Named UserDefaults suite. Force-unwrapped intentionally: a `nil` result
    /// indicates the suite name is invalid, which is a programmer error.
    private let defaults: UserDefaults

    // MARK: - Initialisation

    /// Creates a new `KeychainContextPersistence`.
    ///
    /// - Parameter keychainAccessGroup: Optional Keychain access group
    ///   identifier (e.g. `"TEAMID.com.yourcompany.shared"`).
    ///   Pass `nil` (default) for apps that do not use App Groups or
    ///   extensions requiring shared Keychain access.
    public init(keychainAccessGroup: String? = nil) {
        self.keychainAccessGroup = keychainAccessGroup
        self.defaults = UserDefaults(suiteName: Keys.defaultsSuite)!
    }

    // MARK: - ContextPersistence

    /// Loads the persisted `UserContext`.
    ///
    /// Returns `nil` if and only if all PII fields are absent from Keychain
    /// *and* `customAttributes` is empty or has never been written.
    /// This condition signals that the SDK is encountering a first-launch
    /// scenario (or that `clearUserContext()` was previously called).
    ///
    /// - Complexity: O(1) — three sequential Keychain reads + one
    ///   UserDefaults data read + one JSON decode.
    public func loadUserContext() -> UserContext? {
        let userID = keychainRead(key: Keys.userID)
        let email  = keychainRead(key: Keys.email)
        let name   = keychainRead(key: Keys.name)

        let attrsData = defaults.data(forKey: Keys.customAttributes) ?? Data()
        let attrs: [String: String]
        if attrsData.isEmpty {
            attrs = [:]
        } else {
            if let decoded = try? JSONDecoder().decode([String: String].self, from: attrsData) {
                attrs = decoded
            } else {
                // Stored data is corrupt or an unrecognised format. Log warn,
                // return empty map rather than propagating a partial failure.
                // (Logging hook plugged in by host — see Section 5.)
                attrs = [:]
            }
        }

        // Return nil only if the store is entirely empty (first launch / post-clear).
        if userID == nil && email == nil && name == nil && attrs.isEmpty {
            return nil
        }

        return UserContext(
            userID: userID,
            email:  email,
            name:   name,
            customAttributes: attrs
        )
    }

    /// Persists `context`, overwriting any previously stored field values.
    ///
    /// Fields set to `nil` in `context` will have their corresponding Keychain
    /// item deleted (via `keychainWrite(value:key:)` nil-path → `keychainDelete`).
    /// An empty `customAttributes` dictionary still writes an encoded `"{}"` to
    /// UserDefaults so subsequent loads correctly see an empty map.
    public func saveUserContext(_ context: UserContext) {
        keychainWrite(value: context.userID, key: Keys.userID)
        keychainWrite(value: context.email,  key: Keys.email)
        keychainWrite(value: context.name,   key: Keys.name)

        if let data = try? JSONEncoder().encode(context.customAttributes) {
            defaults.set(data, forKey: Keys.customAttributes)
        } else {
            // JSONEncoder failure on [String: String] is extremely unlikely
            // (only possible for NaN/Inf floats, not strings). Log error.
        }
    }

    /// Removes all persisted user context data from both Keychain and UserDefaults.
    ///
    /// After this call, `loadUserContext()` is guaranteed to return `nil`
    /// (assuming no concurrent external writes to the same Keychain items).
    public func clearUserContext() {
        keychainDelete(key: Keys.userID)
        keychainDelete(key: Keys.email)
        keychainDelete(key: Keys.name)
        defaults.removeObject(forKey: Keys.customAttributes)
    }

    // MARK: - Keychain Helpers (Private)

    /// Reads a UTF-8 string from Keychain for `key`.
    ///
    /// Returns `nil` on any failure: item not found (`errSecItemNotFound`),
    /// device locked before first unlock (`errSecNotAvailable`), bad data
    /// encoding, or access group mismatch (`errSecMissingEntitlement`).
    ///
    /// Security framework query attributes:
    /// - `kSecClass`: `kSecClassGenericPassword` — generic password item class.
    /// - `kSecAttrService`: stable reverse-DNS namespace for all SDK items.
    /// - `kSecAttrAccount`: per-field discriminator key.
    /// - `kSecReturnData`: request raw `Data` back from Keychain.
    /// - `kSecMatchLimit`: `kSecMatchLimitOne` — return at most one result.
    /// - `kSecAttrAccessGroup` (optional): shared access group if configured.
    private func keychainRead(key: String) -> String? {
        var query: [String: Any] = [
            kSecClass as String:       kSecClassGenericPassword,
            kSecAttrService as String: Keys.service,
            kSecAttrAccount as String: key,
            kSecReturnData as String:  true,
            kSecMatchLimit as String:  kSecMatchLimitOne
        ]
        if let group = keychainAccessGroup {
            query[kSecAttrAccessGroup as String] = group
        }

        var result: AnyObject?
        let status = SecItemCopyMatching(query as CFDictionary, &result)

        guard status == errSecSuccess,
              let data = result as? Data,
              let string = String(data: data, encoding: .utf8)
        else {
            // errSecItemNotFound is the expected "absent" status on first launch
            // or after clearUserContext(). All other non-success statuses are
            // unexpected and should be logged at warn level by the caller's site.
            return nil
        }

        return string
    }

    /// Writes `value` to Keychain for `key`, or deletes the item if `value` is `nil`.
    ///
    /// Write strategy — update-then-add:
    /// 1. Attempt `SecItemUpdate` on the existing item.
    /// 2. If `errSecItemNotFound`, the item does not exist yet — call `SecItemAdd`.
    /// 3. Set `kSecAttrAccessible = kSecAttrAccessibleAfterFirstUnlock` only on
    ///    `SecItemAdd` (accessibility is an attribute of the item, not the update payload).
    ///
    /// iCloud sync is explicitly disabled by omitting `kSecAttrSynchronizable`.
    /// Default behaviour when the attribute is absent is non-synchronisable.
    private func keychainWrite(value: String?, key: String) {
        guard let value else {
            keychainDelete(key: key)
            return
        }

        let data = value.data(using: .utf8)!

        // Base query used for both update lookup and add.
        var baseQuery: [String: Any] = [
            kSecClass as String:       kSecClassGenericPassword,
            kSecAttrService as String: Keys.service,
            kSecAttrAccount as String: key
        ]
        if let group = keychainAccessGroup {
            baseQuery[kSecAttrAccessGroup as String] = group
        }

        // Attempt to update an existing item first.
        let updateAttributes: [String: Any] = [kSecValueData as String: data]
        let updateStatus = SecItemUpdate(baseQuery as CFDictionary, updateAttributes as CFDictionary)

        if updateStatus == errSecSuccess {
            return // Item updated successfully.
        }

        if updateStatus == errSecItemNotFound {
            // Item does not exist — add it with accessibility attribute.
            var addQuery = baseQuery
            addQuery[kSecValueData as String]    = data
            addQuery[kSecAttrAccessible as String] = kSecAttrAccessibleAfterFirstUnlock

            let addStatus = SecItemAdd(addQuery as CFDictionary, nil)
            if addStatus != errSecSuccess {
                // Log warn: field will not be persisted this session.
                // Common causes: errSecNotAvailable (device locked after reboot),
                // errSecMissingEntitlement (access group not in entitlements).
            }
            return
        }

        // updateStatus is some other unexpected error.
        // Log warn: field not persisted.
    }

    /// Deletes the Keychain item for `key`.
    ///
    /// `errSecItemNotFound` on delete is silently ignored — it means the item
    /// was already absent, which is a valid state (e.g., field was never written,
    /// or called redundantly after `clearUserContext()`).
    private func keychainDelete(key: String) {
        var query: [String: Any] = [
            kSecClass as String:       kSecClassGenericPassword,
            kSecAttrService as String: Keys.service,
            kSecAttrAccount as String: key
        ]
        if let group = keychainAccessGroup {
            query[kSecAttrAccessGroup as String] = group
        }

        let status = SecItemDelete(query as CFDictionary)
        if status != errSecSuccess && status != errSecItemNotFound {
            // Log warn: unexpected deletion failure.
        }
    }
}
```

### 2.3 `InMemoryContextPersistence` (Testing Only)

`InMemoryContextPersistence` is a test double that satisfies the `ContextPersistence` protocol using only in-memory state. It does not touch Keychain, UserDefaults, or any OS-level storage. It is the canonical substitute for `KeychainContextPersistence` in all unit tests for `DefaultContextsHub` and any component that depends on `ContextPersistence`.

`@unchecked Sendable` is required because `NSLock` and mutable `stored` are not automatically `Sendable`. The lock guarantees that concurrent access from multiple Swift Tasks is safe.

```swift
import Foundation

// MARK: - InMemoryContextPersistence

/// In-memory `ContextPersistence` implementation for use in unit tests only.
///
/// Stores `UserContext` in a single optional property, protected by `NSLock`
/// to handle concurrent access from multiple Swift Tasks in test scenarios.
///
/// Do NOT ship this type in production builds. Consider placing it in a
/// separate `LuciqTestingSupport` module (see Open Questions, Section 10).
///
/// Usage in tests:
/// ```swift
/// let persistence = InMemoryContextPersistence()
/// let hub = DefaultContextsHub(persistence: persistence)
/// ```
public final class InMemoryContextPersistence: ContextPersistence, @unchecked Sendable {

    // MARK: - State

    private var stored: UserContext?
    private let lock = NSLock()

    // MARK: - Initialisation

    public init() {}

    // MARK: - ContextPersistence

    public func loadUserContext() -> UserContext? {
        lock.withLock { stored }
    }

    public func saveUserContext(_ context: UserContext) {
        lock.withLock { stored = context }
    }

    public func clearUserContext() {
        lock.withLock { stored = nil }
    }
}
```

---

## 3. Dependencies

| Dependency | Kind | Used by | Notes |
|---|---|---|---|
| `Security` (framework) | System | `KeychainContextPersistence` | `SecItemAdd`, `SecItemUpdate`, `SecItemCopyMatching`, `SecItemDelete`, all `kSec*` constants. Must be imported explicitly: `import Security`. |
| `Foundation.UserDefaults` | System | `KeychainContextPersistence` | Named suite `UserDefaults(suiteName:)`. Never `UserDefaults.standard`. |
| `Foundation.JSONEncoder` | System | `KeychainContextPersistence` | Encodes `[String: String]` to `Data` for UserDefaults storage. |
| `Foundation.JSONDecoder` | System | `KeychainContextPersistence` | Decodes `Data` back to `[String: String]` on load. |
| `Foundation.NSLock` | System | `InMemoryContextPersistence` | Guards the in-memory `stored` property against concurrent access. Not needed in the production implementation (Keychain APIs and UserDefaults are already thread-safe at the OS level). |
| `UserContext` | Internal (SDK-004, `00-shared-types.md`) | Both implementations | The struct being persisted. Fields: `userID: String?`, `email: String?`, `name: String?`, `customAttributes: [String: String]`. |

No third-party dependencies. No networking. No async runtimes.

---

## 4. Data Flow

### 4.1 `loadUserContext()` flow

```
DefaultContextsHub (actor init)
        │
        │ calls synchronously (on actor executor)
        ▼
KeychainContextPersistence.loadUserContext()
        │
        ├─── keychainRead("com.luciq.sdk.userID")
        │         │
        │         └── SecItemCopyMatching → Data? → String? (UTF-8)
        │
        ├─── keychainRead("com.luciq.sdk.email")
        │         │
        │         └── SecItemCopyMatching → Data? → String? (UTF-8)
        │
        ├─── keychainRead("com.luciq.sdk.name")
        │         │
        │         └── SecItemCopyMatching → Data? → String? (UTF-8)
        │
        └─── defaults.data(forKey: "customAttributes")
                  │
                  ├── nil  → attrs = [:]
                  └── Data → JSONDecoder → [String: String]
                                │
                                ├── success → attrs = decoded
                                └── failure → attrs = [:], log warn

        All four results collected synchronously.

        Guard: if userID == nil && email == nil && name == nil && attrs.isEmpty
               → return nil   (first launch / post-clear)

        Otherwise:
               → return UserContext(userID:email:name:customAttributes:)
```

### 4.2 `saveUserContext(_:)` flow

```
DefaultContextsHub (actor, inside setUser / setAttribute / etc.)
        │
        │ calls synchronously (on actor executor, mid-mutation)
        ▼
KeychainContextPersistence.saveUserContext(context)
        │
        ├─── keychainWrite(value: context.userID, key: "com.luciq.sdk.userID")
        │         │
        │         ├── value != nil →
        │         │       SecItemUpdate (lookup by kSecAttrService + kSecAttrAccount)
        │         │           ├── errSecSuccess      → done
        │         │           ├── errSecItemNotFound → SecItemAdd (with kSecAttrAccessibleAfterFirstUnlock)
        │         │           │                            ├── errSecSuccess → done
        │         │           │                            └── other error  → log warn; field lost this session
        │         │           └── other error        → log warn; field lost this session
        │         │
        │         └── value == nil → keychainDelete(key:)
        │                               └── SecItemDelete
        │                                       ├── errSecSuccess      → done
        │                                       ├── errSecItemNotFound → silently ignored
        │                                       └── other error        → log warn
        │
        ├─── keychainWrite(value: context.email, key: "com.luciq.sdk.email")
        │         └── (same branching as above)
        │
        ├─── keychainWrite(value: context.name, key: "com.luciq.sdk.name")
        │         └── (same branching as above)
        │
        └─── JSONEncoder().encode(context.customAttributes)
                  │
                  ├── success → defaults.set(data, forKey: "customAttributes")
                  └── failure → log error; customAttributes not persisted this call
```

### 4.3 `clearUserContext()` flow

```
DefaultContextsHub (actor, inside logout / reset)
        │
        │ calls synchronously (on actor executor)
        ▼
KeychainContextPersistence.clearUserContext()
        │
        ├─── keychainDelete("com.luciq.sdk.userID")
        │         └── SecItemDelete → errSecItemNotFound silently ignored
        │
        ├─── keychainDelete("com.luciq.sdk.email")
        │         └── SecItemDelete → errSecItemNotFound silently ignored
        │
        ├─── keychainDelete("com.luciq.sdk.name")
        │         └── SecItemDelete → errSecItemNotFound silently ignored
        │
        └─── defaults.removeObject(forKey: "customAttributes")

After this call, loadUserContext() returns nil.
```

### 4.4 `InMemoryContextPersistence` flows

All three operations acquire `NSLock`, mutate/read `stored`, and release the lock. No OS calls are involved.

```
load  → lock → return stored → unlock
save  → lock → stored = context → unlock
clear → lock → stored = nil → unlock
```

---

## 5. Error Handling

All errors are non-throwing. The persistence layer absorbs failures internally, applies a defined fallback, and surfaces them only through a logging hook. No error propagates to `DefaultContextsHub` — partial failures result in partial state rather than a thrown error, matching the "best effort persistence" model.

| Failure scenario | OSStatus / cause | Behavior | Recoverable? |
|---|---|---|---|
| Keychain item not found on read | `errSecItemNotFound` | Return `nil` for that field. Expected on first launch and after `clearUserContext()`. No log needed. | Yes — benign |
| Keychain item inaccessible (device locked after reboot, before first unlock) | `errSecNotAvailable` | Return `nil` for that field on read; field not persisted on write. Log warn. | Partial — resolved after user unlocks device |
| Keychain write — update-then-add both fail (unexpected OS error) | Any non-`errSecSuccess` on `SecItemAdd` | Log warn; field not persisted for this session. | Partial — may succeed on next save |
| Keychain access group mismatch (entitlement missing or wrong group ID) | `errSecMissingEntitlement` | Log error; all Keychain ops fail silently for this session. `loadUserContext()` returns `nil` or previously-read stale data. | No — requires entitlement fix and app rebuild |
| `errSecDuplicateItem` on `SecItemAdd` | Race between two processes writing simultaneously | Handled by update-then-add strategy: `SecItemUpdate` succeeds on the second writer; `SecItemAdd` returning `errSecDuplicateItem` after a failed update is an edge case — log warn, retry on next save. | Partial |
| `JSONEncoder` fails encoding `customAttributes` | Structural impossibility for `[String: String]` (no NaN/Inf values). Can only occur if future field types change. | Log error; `customAttributes` not persisted this call. PII fields still written. | Partial |
| `JSONDecoder` fails decoding stored `customAttributes` | Corrupt UserDefaults data (e.g., written by an incompatible SDK version) | Return empty `[:]` for `customAttributes`. Log warn. PII fields still loaded from Keychain. | Partial — self-healing on next save |
| `UserDefaults.set(_:forKey:)` fails | Extremely rare; disk full or sandbox violation | Log warn; `customAttributes` not persisted. | Partial |
| `UserDefaults(suiteName:)` returns `nil` | Invalid suite name (programmer error) | Force-unwrap in `init` intentionally crashes at launch. Caught immediately in development. | No — programmer error |

**Logging protocol:** The current implementation includes inline comments marking where a logging hook should be wired. The concrete logging mechanism (OSLog, internal `LuciqLogger`, or host-provided callback) is resolved at the SDK-004 parent module level and is not part of this component's contract. Log severity levels: `warn` for recoverable field loss, `error` for configuration issues or data corruption.

---

## 6. Threading & Concurrency

### 6.1 Actor integration and synchronous contract

`DefaultContextsHub` is a Swift actor. Its executor serialises all mutations. When `DefaultContextsHub` calls `saveUserContext(_:)`, that call executes on the actor's executor without any `await` point. From the actor's perspective, the save is atomic: no other code can interleave between the state mutation and the persistence call.

If `ContextPersistence` were `async throws`, the actor would need to `await` the persistence call, which would yield its executor. A second mutation arriving during that yield would observe partially-updated context and write its own save before the first save completed, producing a write-order inversion. The synchronous contract eliminates this class of concurrency bug entirely.

### 6.2 Thread-safety of `KeychainContextPersistence`

- **`SecItem*` APIs**: Thread-safe at the system (launchd/securityd) level. Multiple threads (or actors) may call Keychain APIs concurrently without additional locking. Apple's Security framework serialises access internally.
- **`UserDefaults.set(_:forKey:)` and `data(forKey:)`**: Thread-safe per Apple documentation. `UserDefaults` uses internal locking for its in-process dictionary; cross-process coherence is handled by `CFPreferences`.
- **`JSONEncoder` and `JSONDecoder`**: Instances are not reused across calls (created per-call in the implementation above). Per-call allocation is safe. If instances are promoted to stored properties in the future, note that `JSONEncoder`/`JSONDecoder` are thread-safe for concurrent *read* operations but not concurrent *write* (property mutation). Date formatter caveats do not apply here.
- **`KeychainContextPersistence` itself**: Stateless except for `keychainAccessGroup` (immutable, set in `init`) and `defaults` (a thread-safe `UserDefaults`). The type conforms to `Sendable` without `@unchecked` — the compiler can verify this automatically.

### 6.3 Thread-safety of `InMemoryContextPersistence`

`InMemoryContextPersistence` uses `NSLock` to guard the mutable `stored` property. In test scenarios, multiple Swift Tasks may access the persistence object concurrently (e.g., testing concurrent `setUser` calls on the hub). `NSLock.withLock { }` ensures mutual exclusion for each operation.

The type uses `@unchecked Sendable` because `NSLock` and the `var stored` property are not automatically `Sendable`. The manual lock guarantees safety; the `@unchecked` annotation informs the compiler that safety is asserted by the implementor.

### 6.4 Sendable conformance summary

| Type | Sendable strategy |
|---|---|
| `KeychainContextPersistence` | `Sendable` (compiler-verified: all stored properties are immutable or thread-safe) |
| `InMemoryContextPersistence` | `@unchecked Sendable` (manual `NSLock` guards mutable state) |

---

## 7. Performance Constraints

All operations are called synchronously on the `DefaultContextsHub` actor executor. Operations must be fast enough to not noticeably delay SDK initialization (`loadUserContext`) or context mutation (`saveUserContext`, `clearUserContext`).

| Operation | Sub-operations | Budget (wall time) | Notes |
|---|---|---|---|
| `loadUserContext()` | 3x `SecItemCopyMatching` + 1x `UserDefaults.data(forKey:)` + 1x `JSONDecoder` | < 5 ms | Called once during `DefaultContextsHub` init. Keychain reads are the bottleneck (~1–2 ms each on real hardware). |
| `saveUserContext()` | 3x (`SecItemUpdate` or `SecItemAdd`) + 1x `JSONEncoder` + 1x `UserDefaults.set` | < 10 ms (p99) | Called on every user context mutation. Must not visibly delay the host app's call site. |
| `clearUserContext()` | 3x `SecItemDelete` + 1x `UserDefaults.removeObject` | < 10 ms | Called on logout. Acceptable if slightly slower since it is user-initiated. |
| `InMemoryContextPersistence` (all ops) | 1x lock acquire + 1x property access + 1x lock release | < 0.1 ms | No OS calls; negligible. |

**Measurement guidance:** Instrument with `os_signpost` in the development build. P99 latency should be measured on a low-end device (e.g., iPhone SE 1st generation equivalent) under memory pressure. If `loadUserContext` consistently exceeds 5 ms, consider caching the loaded result in `DefaultContextsHub` and skipping the re-read on subsequent initializations.

**Do not pre-warm or cache:** `KeychainContextPersistence` must not cache Keychain values in memory. Keychain is the source of truth; a cached copy would diverge if another process (e.g., app extension) modifies the same items.

---

## 8. Platform-Specific Notes

### 8.1 `kSecAttrAccessibleAfterFirstUnlock`

This accessibility setting makes Keychain items readable immediately after the device boots, even before the user enters their passcode (after the first unlock). It is essential for:

- **Background crash reporters** that run before the user interacts with the device.
- **App Extensions** (Today widgets, Share extensions, Background fetch handlers) that execute before the user unlocks the device.
- **SDK analytics** that need to associate events with a user identity during background execution.

Do not use `kSecAttrAccessibleWhenUnlocked` (the default for `SecItemAdd` without an explicit attribute) — it would make Keychain items unavailable during background execution after a reboot.
Do not use `kSecAttrAccessibleAlways` — it is deprecated in iOS 12+ and provides weaker security guarantees.

### 8.2 App Extension support via `keychainAccessGroup`

Keychain items are sandboxed per app by default. To share items between a host app and its extensions, or between multiple apps in the same App Group:

1. Both the host app and extensions must declare the same Keychain access group in their `.entitlements` files:
   ```xml
   <key>keychain-access-groups</key>
   <array>
       <string>$(AppIdentifierPrefix)com.yourcompany.shared</string>
   </array>
   ```
2. Pass the access group string to `KeychainContextPersistence(keychainAccessGroup:)` in the SDK init call.
3. The access group string in code must match the entitlement exactly (including the team ID prefix).

If `keychainAccessGroup` is set but the entitlement is missing, all Keychain operations will return `errSecMissingEntitlement`. This is a configuration issue that cannot be recovered at runtime.

### 8.3 Named `UserDefaults` suite

`UserDefaults(suiteName: "com.luciq.sdk.contexts")` creates a separate plist file in the app's container under `Library/Preferences/`. Benefits:

- **No collision** with host-app keys. Using `.standard` risks overwriting or being overwritten by host-app keys with the same name.
- **App Group sharing** (optional): If the suite name matches an App Group identifier declared in entitlements, the defaults file is placed in the shared container, accessible by extensions and other group members.

The SDK always uses the named suite. The host app never needs to configure this; `UserDefaults(suiteName:)` creates the file on first write.

### 8.4 iCloud Keychain sync disabled

The implementation intentionally omits `kSecAttrSynchronizable`. When this attribute is absent, items default to non-synchronisable. User context is device-specific — syncing it to iCloud would expose PII across all of the user's devices and could cause identity confusion in multi-device scenarios.

Do not add `kSecAttrSynchronizable: kCFBooleanTrue` to any query.

### 8.5 Keychain service identifier

`"com.luciq.sdk"` is used as `kSecAttrService` for all Keychain items. This reverse-DNS string namespaces all SDK items away from items written by the host app or other SDKs. It is stable across SDK versions — changing it in a future release would orphan all previously-written items, requiring a migration path.

If the host app embeds multiple SDK instances (not expected for Luciq, but worth noting), the service identifier would need to be configurable. See Open Questions, Section 10.

### 8.6 `import Security` requirement

The `Security` framework must be explicitly imported. It is not re-exported by `Foundation`. Omitting the import produces "use of unresolved identifier 'kSecClass'" compilation errors. Add to the file containing `KeychainContextPersistence`:

```swift
import Security
```

It does not need to be imported by consumers of the `ContextPersistence` protocol.

---

## 9. Testing Contract

### 9.1 Test double

All tests for `DefaultContextsHub` and any component accepting `ContextPersistence` must use `InMemoryContextPersistence` as the injected implementation. No test should instantiate `KeychainContextPersistence` unless the test is explicitly testing Keychain integration (integration tests, not unit tests).

```swift
// Standard test setup pattern
let persistence = InMemoryContextPersistence()
let hub = DefaultContextsHub(persistence: persistence)
```

### 9.2 Unit test scenarios for `KeychainContextPersistence`

These tests require a real Keychain (device or simulator). They belong in an integration test target, not the main unit test target.

| # | Scenario | Setup | Expected outcome |
|---|---|---|---|
| 1 | First launch — nothing stored | Fresh Keychain (no pre-existing items) | `loadUserContext()` returns `nil` |
| 2 | Save then load round-trip | `saveUserContext(context)` with all fields populated | `loadUserContext()` returns equal `UserContext` |
| 3 | Save nil PII fields | `saveUserContext` with `userID = nil`, `email = nil`, `name = nil`, non-empty `customAttributes` | Load returns `UserContext` with nil PII, correct attrs |
| 4 | Save then clear | `saveUserContext`, then `clearUserContext()` | `loadUserContext()` returns `nil` |
| 5 | Overwrite existing context | Two consecutive `saveUserContext` calls with different values | `loadUserContext()` returns the second context |
| 6 | `customAttributes` JSON round-trip | Save context with `customAttributes: ["key1": "val1", "key2": "val2"]` | Load returns identical dictionary |
| 7 | Empty `customAttributes` | Save context with `customAttributes: [:]` | Load returns `UserContext` with empty attrs; does not return `nil` if PII fields are present |
| 8 | Clear when nothing stored | `clearUserContext()` on a fresh persistence | No crash, no error; `loadUserContext()` returns `nil` |
| 9 | Nil field deletes Keychain item | Save with `email = "a@b.com"`, then save with `email = nil` | Third load has `email == nil`; Keychain item for email is absent |
| 10 | Access group — shared with extension | Configure access group matching test entitlement | Items readable from both app and extension target contexts |

### 9.3 Unit test scenarios for `InMemoryContextPersistence`

These tests run in the standard unit test target with no OS dependencies.

| # | Scenario | Expected outcome |
|---|---|---|
| 11 | Initial state | `loadUserContext()` returns `nil` |
| 12 | Save then load | Returns the saved context |
| 13 | Save then clear | `loadUserContext()` returns `nil` |
| 14 | Overwrite | Second save wins |
| 15 | Concurrent access (Task group) | No crash, no data race (verified with Thread Sanitizer enabled) |
| 16 | Clear when empty | No crash |

### 9.4 Regression scenarios for `DefaultContextsHub` using `InMemoryContextPersistence`

| # | Scenario | Expected outcome |
|---|---|---|
| 17 | Hub init with pre-stored context | `DefaultContextsHub` restores user context on init without explicit `setUser` |
| 18 | Hub init with nil persistence result | Hub starts with nil `currentUser`; no crash |
| 19 | `setUser` writes through to persistence | After `hub.setUser(...)`, `persistence.loadUserContext()` returns the same context |
| 20 | `logout` clears persistence | After `hub.logout()`, `persistence.loadUserContext()` returns `nil` |

### 9.5 Thread Sanitizer (TSan) requirement

All tests touching `InMemoryContextPersistence` from concurrent Tasks must be run with Thread Sanitizer enabled to verify that `NSLock` usage is correct and no data races exist. Add the `-sanitize=thread` build flag to the unit test scheme.

---

## 10. Open Questions

- [ ] **`customAttributes` in Keychain?** Should `customAttributes` be moved to Keychain if the host app stores PII in custom attribute values (e.g., `"phoneNumber": "555-1234"`)? Consideration: Keychain generic password items have a practical per-item limit of ~4 KB. Large attribute maps (100+ keys) could exceed this. If moved, a chunking or serialisation strategy is needed. Current decision: UserDefaults (non-PII by convention); revisit if PII-in-attributes becomes a documented use case.

- [ ] **Async contract?** Should `ContextPersistence` be `async throws` to allow non-blocking Keychain access? Trade-off: `async` eliminates the blocking-actor-executor concern at the cost of losing atomicity guarantees in `DefaultContextsHub` (requires explicit locking in the hub to maintain write order). Current decision: synchronous; revisit if p99 Keychain latency exceeds the 10 ms budget on real devices.

- [ ] **Feature flag persistence?** If a future SDK version persists feature flags (e.g., A/B test assignments) locally, should `ContextPersistence` be extended with `saveFeatureFlags`/`loadFeatureFlags`, or should a separate `FlagPersistence` protocol be introduced? Recommendation: separate protocol to keep concerns isolated and allow independent caching strategies.

- [ ] **Configurable service identifier?** The Keychain service identifier `"com.luciq.sdk"` is currently hardcoded. In multi-SDK or white-label scenarios, two instances of the SDK might collide on the same Keychain items. Should `KeychainContextPersistence.init` accept a `keychainService: String` parameter? Current decision: hardcoded; defer until a concrete multi-SDK use case is identified.

- [ ] **`InMemoryContextPersistence` module placement?** The testing implementation currently lives in the same module as the production code. Shipping it in production binaries is wasteful and could create a misuse surface (engineer accidentaly injects it in production). Should it be moved to a separate `LuciqTestingSupport` module (analogous to `XCTest`)? Current decision: keep together for simplicity; revisit before public SDK release.

- [ ] **Keychain migration strategy?** If key names or service identifiers change between SDK major versions, a migration path is needed on first launch of the new version. No migration strategy is defined in this spec. Should `KeychainContextPersistence.init` run a one-time migration from old key names to new ones?

---

## Revision Log

| Version | Date | Author | Summary |
|---|---|---|---|
| 0.1 | 2026-03-01 | Claude (draft) | Initial draft. Full interface, implementations, error table, threading rationale, and 20 test scenarios. Pending team review. |
