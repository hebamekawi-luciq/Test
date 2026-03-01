# Component Spec: DefaultContextsHub

> **Spec ID:** SDK-004.1
> **Parent Module:** SDK-004 (Contexts Aggregation)
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** T4 (Contexts Hub Contract), T21 (Contexts Hub Implementation)

---

## 1. Responsibility

`DefaultContextsHub` is the concrete actor-based implementation of the `ContextsHub` protocol. It is the single, authoritative store for all environment context within the SDK's collection layer.

**Does:**

- Accept mutation calls from Context Attributors (T15, T16, T17) for user identity fields (`userID`, `email`, `name`, `customAttributes`), feature flags, and tags.
- Maintain actor-isolated, in-memory representations of `UserContext`, feature flags, and tags as mutable dictionaries / value types.
- Persist `UserContext` across process restarts by calling into an injected `ContextPersistence` implementation synchronously at every mutation site (write-through pattern).
- Restore persisted `UserContext` during `init`, before the actor is shared across Swift Concurrency tasks, so the first `snapshot()` call reflects saved identity without requiring explicit re-hydration by callers.
- Vend a consistent, point-in-time `ContextSnapshot` to the Client on demand via `snapshot()`. The snapshot captures the full state of all contexts at the moment of the call and performs zero I/O.
- Satisfy `SDKLifecycleAware` with deliberate no-op implementations of `start()` and `stop()` — state restoration is handled in `init` and writes are synchronous at mutation time.

**Does not:**

- Produce, emit, or route events of any kind.
- Subscribe to, observe, or drive any data stream or notification.
- Perform network I/O or validate the semantic correctness of the values written into it.
- Enforce size limits on tags, feature flags, or custom attributes (enforcement, if added, belongs in callers or a future validation layer — see Open Questions §10).
- Apply business logic to context values; it is a passive store, not an active pipeline participant.
- Persist feature flags across launches (flags are re-fetched from remote config on each launch; see §8).

---

## 2. Public Interface

The full interface consists of the `ContextsHub` protocol (the contract programmed against by all callers) and the `DefaultContextsHub` actor (the concrete implementation). Both are reproduced in their entirety below so an implementer can work from this document alone.

```swift
import Foundation

// MARK: - ContextsHub Protocol

/// The central, mutable store for all environment context.
/// Implemented as a Swift actor to guarantee serialised writes and
/// safe concurrent reads through snapshot vending.
///
/// All callers (Context Attributors, Client) program against this protocol.
/// `DefaultContextsHub` is an internal implementation detail.
public protocol ContextsHub: SDKLifecycleAware, AnyObject, Sendable {

    // MARK: User Context Mutations

    /// Sets or replaces the current user identifier.
    /// Pass `nil` to clear the field while preserving other user fields.
    /// Persisted immediately; survives process restart.
    func setUserID(_ userID: String?) async

    /// Sets or replaces the user's email address.
    /// Stored in a protected storage tier; see §8 for persistence details.
    /// Pass `nil` to clear the field while preserving other user fields.
    /// Persisted immediately; survives process restart.
    func setEmail(_ email: String?) async

    /// Sets or replaces the user's display name.
    /// Pass `nil` to clear the field while preserving other user fields.
    /// Persisted immediately; survives process restart.
    func setName(_ name: String?) async

    /// Merges `attributes` into the current custom attribute map.
    /// Existing keys present in `attributes` are overwritten.
    /// Keys absent from `attributes` are preserved (non-destructive merge).
    /// Persisted immediately after merge.
    func mergeCustomAttributes(_ attributes: [String: String]) async

    /// Removes a single custom attribute by key.
    /// No-op (safe) if the key does not exist.
    /// Persistence is still called after the operation (idempotent).
    func removeCustomAttribute(key: String) async

    /// Clears all user context fields and calls `ContextPersistence.clearUserContext()`.
    /// Use for full sign-out / user reset scenarios.
    /// Feature flags and tags are NOT cleared by this call.
    func clearUserContext() async

    // MARK: Feature Flags

    /// Replaces the entire feature-flag map with `flags`.
    /// Previous flags not present in `flags` are removed.
    /// Not persisted across launches; call after every remote-config fetch.
    func setFeatureFlags(_ flags: [String: String]) async

    /// Sets or updates a single feature flag by key.
    /// Not persisted across launches.
    func setFeatureFlag(key: String, value: String) async

    // MARK: Tags

    /// Merges `tags` into the current tag map.
    /// Existing keys present in `tags` are overwritten.
    /// Keys absent from `tags` are preserved (non-destructive merge).
    func mergeTags(_ tags: [String: String]) async

    /// Removes a single tag by key.
    /// No-op (safe) if the key does not exist.
    func removeTag(key: String) async

    /// Replaces the entire tag map with `tags`.
    /// Previous tags not present in `tags` are removed.
    func setTags(_ tags: [String: String]) async

    // MARK: Snapshot

    /// Returns a consistent, point-in-time snapshot of all contexts.
    ///
    /// Performs zero I/O after the actor hop. `DeviceContext` and `AppContext`
    /// are derived from values captured at hub initialisation.
    /// `capturedAt` is set to the current wall-clock time in nanoseconds
    /// at the moment the method executes on the actor's executor.
    ///
    /// This is the primary read path for the Client during payload enrichment.
    func snapshot() async -> ContextSnapshot
}

// MARK: - ContextPersistence Protocol

/// Synchronous persistence boundary for `UserContext`.
///
/// The synchronous contract is intentional: `DefaultContextsHub` must not
/// `await` during a mutation in order to keep writes atomic from the actor's
/// perspective. Implementations perform I/O synchronously on the actor's
/// executor — they must not call back into any SDK actor (see §6).
///
/// Conforming types must be `Sendable`. The actor may call these methods
/// from its own executor while other SDK components or the host app concurrently
/// access the same underlying storage (e.g., UserDefaults / Keychain).
public protocol ContextPersistence: Sendable {

    /// Loads and returns the persisted `UserContext`, or `nil` if no
    /// data has been saved (first launch / after clear / storage error).
    func loadUserContext() -> UserContext?

    /// Persists the supplied `UserContext`. Implementations should log
    /// internally on failure but must not throw; the hub continues with the
    /// in-memory state regardless.
    func saveUserContext(_ context: UserContext)

    /// Removes all persisted user context data. Called by
    /// `DefaultContextsHub.clearUserContext()`.
    func clearUserContext()
}

// MARK: - DefaultContextsHub Actor (framework-internal)

/// Concrete actor that satisfies `ContextsHub`.
///
/// Access level is `internal` — all callers program against the `ContextsHub`
/// protocol. Only the SDK's dependency-injection / composition root constructs
/// a `DefaultContextsHub` directly.
actor DefaultContextsHub: ContextsHub {

    // MARK: Injected at init — immutable after construction

    /// Captured once at SDK start. Static fields only; dynamic fields such
    /// as orientation and available memory are excluded (they belong in
    /// event attributes, not in the context hub). See §8.
    private let deviceContext: DeviceContext

    /// Captured once at SDK start from `Bundle.main` and SDK configuration.
    private let appContext: AppContext

    /// Synchronous persistence boundary. Thread-safe; `Sendable`.
    private let persistence: ContextPersistence

    // MARK: Actor-isolated mutable state

    /// Current user identity. Replaced atomically on every mutation.
    /// Restored from `persistence` during `init`.
    private var userContext: UserContext

    /// Current feature flag map. Not persisted across launches.
    private var featureFlags: [String: String]

    /// Current tag map.
    private var tags: [String: String]

    // MARK: Initialiser

    /// Creates a new hub, injecting static contexts and the persistence layer.
    ///
    /// `persistence.loadUserContext()` is called synchronously during `init`,
    /// before the actor is shared across tasks, so the restored state is
    /// visible on the first `snapshot()` call without any explicit setup by
    /// callers.
    ///
    /// Feature flags and tags always start empty on each process launch.
    ///
    /// - Parameters:
    ///   - deviceContext: Pre-constructed device context; captured at SDK start
    ///                    before this init is called.
    ///   - appContext:    Pre-constructed app context; captured from `Bundle.main`
    ///                    and SDK configuration at SDK start.
    ///   - persistence:   Injected persistence implementation. Must be thread-safe.
    public init(
        deviceContext: DeviceContext,
        appContext: AppContext,
        persistence: ContextPersistence
    ) {
        self.deviceContext = deviceContext
        self.appContext    = appContext
        self.persistence   = persistence
        // Restore persisted user context. This call is synchronous and happens
        // before the actor is shared — no actor-isolation concern here.
        self.userContext = persistence.loadUserContext() ?? UserContext(
            userID: nil,
            email: nil,
            name: nil,
            customAttributes: [:]
        )
        self.featureFlags = [:]
        self.tags = [:]
    }

    // MARK: SDKLifecycleAware

    /// No-op. State is restored synchronously in `init` before the SDK
    /// shares this actor with any other component.
    public func start() { /* intentional no-op */ }

    /// No-op. All writes are persisted synchronously at mutation time;
    /// no flushing or teardown is required on stop.
    public func stop() { /* intentional no-op */ }

    // MARK: User Context Mutations

    /// Replaces `userID` while preserving all other user context fields.
    /// Calls `persistence.saveUserContext(_:)` synchronously before returning.
    public func setUserID(_ userID: String?) {
        userContext = UserContext(
            userID: userID,
            email: userContext.email,
            name: userContext.name,
            customAttributes: userContext.customAttributes
        )
        persistence.saveUserContext(userContext)
    }

    /// Replaces `email` while preserving all other user context fields.
    /// Calls `persistence.saveUserContext(_:)` synchronously before returning.
    public func setEmail(_ email: String?) {
        userContext = UserContext(
            userID: userContext.userID,
            email: email,
            name: userContext.name,
            customAttributes: userContext.customAttributes
        )
        persistence.saveUserContext(userContext)
    }

    /// Replaces `name` while preserving all other user context fields.
    /// Calls `persistence.saveUserContext(_:)` synchronously before returning.
    public func setName(_ name: String?) {
        userContext = UserContext(
            userID: userContext.userID,
            email: userContext.email,
            name: name,
            customAttributes: userContext.customAttributes
        )
        persistence.saveUserContext(userContext)
    }

    /// Merges `attributes` into `userContext.customAttributes`.
    ///
    /// Keys present in `attributes` overwrite existing values.
    /// Keys absent from `attributes` are unchanged.
    /// Calls `persistence.saveUserContext(_:)` synchronously after the merge.
    public func mergeCustomAttributes(_ attributes: [String: String]) {
        var merged = userContext.customAttributes
        merged.merge(attributes) { _, new in new }
        userContext = UserContext(
            userID: userContext.userID,
            email: userContext.email,
            name: userContext.name,
            customAttributes: merged
        )
        persistence.saveUserContext(userContext)
    }

    /// Removes the custom attribute with the given `key` from `userContext`.
    ///
    /// If the key does not exist, this is a no-op; no error is thrown.
    /// `persistence.saveUserContext(_:)` is called regardless (idempotent).
    public func removeCustomAttribute(key: String) {
        var attrs = userContext.customAttributes
        attrs.removeValue(forKey: key)
        userContext = UserContext(
            userID: userContext.userID,
            email: userContext.email,
            name: userContext.name,
            customAttributes: attrs
        )
        persistence.saveUserContext(userContext)
    }

    /// Resets `userContext` to an empty value and calls
    /// `persistence.clearUserContext()`.
    ///
    /// Feature flags and tags are not affected.
    /// Ordering note: actor serialisation guarantees that if `clearUserContext()`
    /// and a subsequent `setUserID(_:)` are called in sequence with `await`,
    /// the clear always completes first. See §6 and Open Question OQ-7.
    public func clearUserContext() {
        userContext = UserContext(
            userID: nil,
            email: nil,
            name: nil,
            customAttributes: [:]
        )
        persistence.clearUserContext()
    }

    // MARK: Feature Flags

    /// Replaces the entire in-memory feature-flag map with `flags`.
    /// Previous entries not present in `flags` are discarded.
    /// Not persisted — flags are expected to be re-fetched on every launch.
    public func setFeatureFlags(_ flags: [String: String]) {
        featureFlags = flags
    }

    /// Sets or updates a single feature flag in the in-memory map.
    /// Not persisted.
    public func setFeatureFlag(key: String, value: String) {
        featureFlags[key] = value
    }

    // MARK: Tags

    /// Merges `tags` into the current in-memory tag map.
    /// Keys present in `tags` overwrite existing values.
    /// Keys absent from `tags` are unchanged.
    public func mergeTags(_ tags: [String: String]) {
        self.tags.merge(tags) { _, new in new }
    }

    /// Removes the tag with the given `key` from the in-memory map.
    /// No-op if the key does not exist.
    public func removeTag(key: String) {
        tags.removeValue(forKey: key)
    }

    /// Replaces the entire in-memory tag map with `tags`.
    /// Previous entries not present in `tags` are discarded.
    public func setTags(_ tags: [String: String]) {
        self.tags = tags
    }

    // MARK: Snapshot

    /// Returns a consistent, point-in-time `ContextSnapshot`.
    ///
    /// Consistency is guaranteed because `UserContext` is a value type replaced
    /// atomically inside the actor — no partial struct read is possible. The
    /// actor's serial executor ensures that if a write is in progress when
    /// `snapshot()` is called, the snapshot observes either the state fully
    /// before or fully after the write, never a torn intermediate state.
    ///
    /// Performs zero I/O. Expected < 1 ms (p99) under normal scheduling load.
    /// See §7 for crash-scenario latency budget.
    ///
    /// `capturedAt` is set to the current wall-clock time in nanoseconds
    /// at the moment this method executes on the actor's executor. See §8
    /// for the `UInt64.now()` helper and the discrepancy note regarding
    /// the definition in `00-shared-types.md`.
    public func snapshot() -> ContextSnapshot {
        ContextSnapshot(
            deviceContext: deviceContext,
            appContext: appContext,
            userContext: userContext,
            featureFlags: featureFlags,
            tags: tags,
            capturedAt: .now()   // UInt64 unix-nanoseconds helper; see §8
        )
    }
}
```

---

## 3. Dependencies

| Dependency | Kind | Direction | Purpose |
|---|---|---|---|
| `ContextPersistence` | Protocol (defined in this module alongside `DefaultContextsHub`) | Inward — injected at `init` | Persist and restore `UserContext` across process restarts. Concrete implementations ship as SDK-004.2. |
| `DeviceContext` | Value type (`00-shared-types`) | Inward — injected at `init`, immutable | Captured once at SDK start; embedded in every `ContextSnapshot`. |
| `AppContext` | Value type (`00-shared-types`) | Inward — injected at `init`, immutable | Bundle / version / SDK metadata; embedded in every `ContextSnapshot`. |
| `UserContext` | Value type (`00-shared-types`) | Internal — actor-isolated mutable state | Represents the user identity dimension of the hub's state. |
| `ContextSnapshot` | Value type (`00-shared-types`) | Outward — returned by `snapshot()` | Consumed by the Client (SDK-005.1) during payload enrichment. |
| `SDKLifecycleAware` | Protocol (`00-shared-types`) | Implemented | Allows the SDK orchestrator to call `start()` / `stop()` uniformly. Both are deliberate no-ops for this component. |
| Context Attributors (T15, T16, T17) | `ContextsHub` protocol | Inward — writers | Frontend-layer components that call `set*` / `merge*` / `clear*` methods with `await`. |
| Client (SDK-005.1) | `ContextsHub` protocol | Inward — reader | Calls `await hub.snapshot()` during report-payload construction (enrichment step). |

No third-party dependencies. No cross-module imports beyond `Foundation` (for `Date`).

---

## 4. Data Flow

### 4.1 Init / Restore Flow

```
SDK Composition Root
  │
  ├─ Construct DeviceContext          (UIDevice, UIScreen, Locale, Bundle APIs; one-time)
  ├─ Construct AppContext             (Bundle.main, SDKConfiguration; one-time)
  ├─ Construct ContextPersistence    (SDK-004.2 concrete implementation)
  │
  └─ DefaultContextsHub.init(deviceContext:appContext:persistence:)
         │
         ├─ self.deviceContext = deviceContext   (stored — immutable)
         ├─ self.appContext    = appContext       (stored — immutable)
         ├─ self.persistence   = persistence     (stored — Sendable)
         │
         ├─ persistence.loadUserContext()        (synchronous; no actor isolation yet)
         │     ├─ returns UserContext            → self.userContext = restored value
         │     └─ returns nil (first launch /   → self.userContext = UserContext(
         │        storage error)                      userID: nil, email: nil,
         │                                            name: nil, customAttributes: [:])
         │
         ├─ self.featureFlags = [:]              (always empty on launch)
         └─ self.tags         = [:]              (always empty on launch)
```

After `init` returns, the actor is ready for use. `start()` is called by the SDK orchestrator but performs no additional work.

### 4.2 Mutation Flow (User Context — `setUserID` representative)

The same pattern applies to `setEmail`, `setName`, `mergeCustomAttributes`, and `removeCustomAttribute`. The actor serialises all incoming calls; there is no additional locking.

```
Context Attributor (T16 — UserManagement)
  │
  │  await hub.setUserID("usr_abc123")
  │
  ▼
DefaultContextsHub actor executor (enqueued)
  │
  ├─ Build new UserContext value (immutable struct — atomically replaces old value):
  │     UserContext(
  │         userID: "usr_abc123",         ← new value
  │         email:  userContext.email,    ← preserved from existing state
  │         name:   userContext.name,     ← preserved
  │         customAttributes: userContext.customAttributes  ← preserved
  │     )
  │
  ├─ self.userContext = newContext        (actor-isolated assignment — atomic)
  │
  └─ persistence.saveUserContext(newContext)   (synchronous; blocks actor executor
                                               until storage write completes)
         ├─ success → returns; caller resumes
         └─ failure → implementation logs internally; does not throw;
                       in-memory state already updated — session continues
```

### 4.3 Feature Flag and Tag Mutation Flow

Feature flags and tags follow simpler patterns. Neither category is persisted.

```
// setFeatureFlags (full replace):
self.featureFlags = flags

// setFeatureFlag (single key):
self.featureFlags[key] = value

// mergeTags:
self.tags.merge(tags) { _, new in new }

// removeTag:
self.tags.removeValue(forKey: key)

// setTags (full replace):
self.tags = tags
```

All six operations complete in O(n) or O(1) dictionary time; none call persistence.

### 4.4 Snapshot Flow

```
Client (SDK-005.1) — crash or event payload enrichment
  │
  │  let ctx = await hub.snapshot()
  │
  ▼
DefaultContextsHub actor executor (enqueued behind any in-flight write)
  │
  ├─ Read self.deviceContext   (immutable — no copy cost)
  ├─ Read self.appContext      (immutable — no copy cost)
  ├─ Copy self.userContext     (value type — O(n) of customAttributes)
  ├─ Copy self.featureFlags    (dictionary copy — O(n) of flags)
  ├─ Copy self.tags            (dictionary copy — O(n) of tags)
  ├─ Compute capturedAt        (UInt64.now() — one Date() call, no I/O)
  │
  └─ return ContextSnapshot(...)   (value type; ownership transferred to caller)

Client resumes with ContextSnapshot — no further hub involvement.
```

### 4.5 Concrete Example — User Signs In, Then Crash Is Captured

This sequence illustrates the full lifecycle from a developer's perspective.

**Step 1 — User signs in.**

`UserManagement` (T16, a Context Attributor) calls the hub with the authenticated user's identity:

```swift
await hub.setUserID("usr_abc123")
await hub.setEmail("alice@example.com")
await hub.setName("Alice Appleseed")
```

Each call hops onto the actor's executor, atomically replaces `userContext`, and calls `persistence.saveUserContext(_:)` synchronously. After all three calls, `userID`, `email`, and `name` are written to Keychain (see §8 for storage tier details).

**Step 2 — Remote config fetch completes.**

A remote-config Attributor calls:

```swift
await hub.setFeatureFlags(["dark_mode": "true", "new_checkout": "false"])
```

`featureFlags` is replaced in-memory. No persistence write occurs.

**Step 3 — App-level tag is set.**

```swift
await hub.setTags(["plan": "premium", "cohort": "beta"])
```

`tags` is replaced in-memory.

**Step 4 — Crash is detected.**

The crash handler (executing on a crash-handling thread) obtains the SDK Client and calls:

```swift
let ctx = await hub.snapshot()
```

Because `DefaultContextsHub` is an actor, this is a cooperative hop. If the actor is currently executing a write (e.g., a concurrent `mergeCustomAttributes` call), the snapshot waits for that write to complete, then captures a consistent post-write state. No I/O occurs during the snapshot; the actor returns a `ContextSnapshot` containing:

- `deviceContext` — the statically captured device context
- `appContext` — the statically captured app context
- `userContext` — `{userID: "usr_abc123", email: "alice@example.com", name: "Alice Appleseed", customAttributes: [:]}`
- `featureFlags` — `["dark_mode": "true", "new_checkout": "false"]`
- `tags` — `["plan": "premium", "cohort": "beta"]`
- `capturedAt` — current wall-clock time in nanoseconds

**Step 5 — Client builds payload.**

The Client embeds `ctx` fields into the outgoing crash report. `ContextsHub` is not involved further.

**Step 6 — Process restarts after crash.**

On next launch, `DefaultContextsHub.init` calls `persistence.loadUserContext()`. The user's `userID`, `email`, and `name` are restored from Keychain. The first `snapshot()` reflects the restored identity without requiring the host app to call `setUserID` again.

---

## 5. Error Handling

| Failure | Behavior | Recoverable? |
|---|---|---|
| Persistence write fails (disk full, Keychain error, entitlement mismatch) | In-memory state is already updated before the persistence call returns. The failure is logged to the SDK's internal diagnostics logger. It is not propagated to the caller — the `ContextPersistence.saveUserContext(_:)` contract is non-throwing by design. Session continues with the new in-memory value. | Partial — the current session reflects the intended state; the value will not survive a process restart if the failure persists. |
| Persistence read fails on launch (`loadUserContext()` returns `nil`) | Hub starts with a fully empty `UserContext`. Context Attributors are expected to re-supply identity after sign-in (which they do anyway as part of the host app's normal sign-in flow). The first `snapshot()` will have nil user fields until a `set*` call is made. | Yes — the SDK remains fully functional; identity is simply absent from the first session or until Attributors supply it. |
| `snapshot()` called before `start()` or before any Attributor has written state | Returns a valid `ContextSnapshot` with nil user identity fields, empty `featureFlags`, and empty `tags`. `deviceContext` and `appContext` are always populated — they are injected at `init` and are independent of lifecycle or Attributor activity. | Yes — snapshot is always safe to call at any point after `init`. |
| Rapid writes (e.g., 1,000 `mergeTags` calls/second from an Attributor) | The actor's serial executor queues all incoming calls. No data races, no data loss, no crashes. The last write before any given `snapshot()` call determines the observed state. Latency-sensitive callers should batch mutations via `setTags(_:)` or `setFeatureFlags(_:)` rather than per-key calls. | Yes — correctness is guaranteed; throughput is bounded by actor scheduling overhead. |
| `removeCustomAttribute(key:)` for a key that does not exist | `attrs.removeValue(forKey: key)` is a no-op. `userContext` is still replaced (the struct is rebuilt identically) and `persistence.saveUserContext(_:)` is still called (idempotent). No crash, no error. | Yes — deliberately idempotent. |
| `removeTag(key:)` for a key that does not exist | Same as above for the `tags` dictionary. No-op at the dictionary level; no state change; no error. | Yes — idempotent. |
| `clearUserContext()` followed immediately by `setUserID(_:)` in the same async scope | The actor serialises both calls in declaration order (Swift structured concurrency `await` guarantees program-order sequencing within a task). `clear` always completes before `set`. Final state: `userContext` contains only the new `userID` with nil `email`, nil `name`, and empty `customAttributes`. See OQ-7. | Yes — ordering is deterministic when both calls are `await`-ed in the same task. |
| `ContextPersistence` implementation re-enters the actor or calls back into an SDK actor | Deadlock. This is a programming contract violation. Implementations must not call back into any SDK actor from within `saveUserContext`, `loadUserContext`, or `clearUserContext`. | No — prevented by design contract documented in §6 and the `ContextPersistence` protocol docstring. |

---

## 6. Threading & Concurrency

### Actor Isolation

`DefaultContextsHub` is a Swift `actor`. All three mutable properties — `userContext`, `featureFlags`, and `tags` — are actor-isolated. The Swift runtime guarantees serial access; no additional locking (`NSLock`, `DispatchQueue`, etc.) is required or permitted on these properties.

### Immutable State

`deviceContext` and `appContext` are `let` constants of `Sendable` value types (`DeviceContext` and `AppContext` are both `Sendable, Codable` structs with no mutable state). They can be safely read from any concurrency context without crossing the actor boundary. No `await` is needed to access them outside the actor (though in practice, external callers access them only through `snapshot()`).

### Persistence Thread-Safety Requirement

`ContextPersistence` is declared `Sendable`. Concrete implementations (SDK-004.2) must be internally thread-safe, because:

1. The actor may invoke `saveUserContext(_:)` from its own executor (a cooperative thread pool thread).
2. The host application's main thread or other framework components may independently read or write to the same underlying storage (e.g., `UserDefaults` or `Keychain`) at the same time.

Implementations must use appropriate synchronisation internally (e.g., `NSLock` for UserDefaults access, or rely on the atomic guarantees of `SecItemAdd`/`SecItemUpdate` in Security.framework for Keychain access).

### No Re-Entrancy from Persistence

`ContextPersistence.save*` and `clear*` methods are called synchronously from within actor-isolated methods (i.e., they execute on the actor's executor). Implementations must not:

- Call `await` on any SDK actor (this would create a cycle and cause a deadlock).
- Synchronously call back into `DefaultContextsHub` or any other SDK actor through any indirect path.
- Dispatch work onto the main thread synchronously while holding any lock that a main-thread-side call might also try to acquire.

Violating this contract causes a deadlock that is detectable only at runtime. The architecture enforces this contractually, not via the type system.

### Snapshot Consistency During Crash

When the crash handler calls `await hub.snapshot()`:

- If the actor is idle, the hop is immediate (sub-millisecond under normal scheduling).
- If the actor is executing a write (e.g., `setUserID` triggered by a concurrent Attributor), the snapshot is enqueued and executes after the write completes.
- The snapshot therefore observes a complete, consistent state — either fully before or fully after the concurrent write. A "torn" partial `UserContext` (e.g., with a new `userID` but the old `email`) is structurally impossible because `UserContext` is a value type replaced atomically inside the actor via a single struct assignment.

### Caller Coordination

Context Attributors (T15, T16, T17) call `set*` and `merge*` methods independently, each with `await`. No inter-Attributor coordination protocol is needed — the actor's serial executor enforces a consistent total ordering of all writes. Attributors do not observe each other's writes; they only call `set*` with their own data.

---

## 7. Performance Constraints

| Metric | Budget | Notes |
|---|---|---|
| `snapshot()` actor-hop + value copy | < 1 ms (p99) under normal load | No I/O; cost is cooperative thread scheduling + dictionary copy. Dictionaries with hundreds of string keys copy in tens of microseconds on A-series silicon. |
| `snapshot()` during crash (actor possibly busy with a write) | < 5 ms (p99) | The crash handler can tolerate a brief cooperative wait for the in-flight write to complete. This budget includes the write's persistence call completing. |
| `setUserID` / `setEmail` / `setName` (actor hop + struct rebuild + persistence write) | < 10 ms (p99) | Dominated by Keychain write latency (~1–5 ms for `SecItemAdd`/`SecItemUpdate` on a non-busy device). Fire-and-forget from the caller's perspective. |
| `mergeCustomAttributes` / `removeCustomAttribute` (actor hop + dict merge + UserDefaults write) | < 5 ms (p99) | UserDefaults writes are synchronous and fast (< 1 ms in-process; async flush to disk). |
| `setFeatureFlags` (full replace, up to 500 flags) | < 2 ms (in-actor) | Pure dictionary assignment. No persistence. 500 flags × avg 32-byte key + 32-byte value = ~32 KB dictionary; copy is fast. |
| `mergeTags` / `setTags` (in-actor, no persistence) | < 0.5 ms | O(n) dictionary merge/assignment with no I/O. |
| Memory footprint of all in-memory state | < 50 KB | Hundreds of string keys across `featureFlags`, `tags`, and `customAttributes`. Monitor in practice if any of these grow unbounded (see OQ-5). |
| Launch-time restore (`loadUserContext` in `init`) | < 5 ms | Called synchronously during `init` before the actor is shared. Dominated by Keychain read latency (~1–3 ms). If persistently exceeded, consider async pre-fetch in the composition root. |

---

## 8. Platform-Specific Notes

### `capturedAt` Timestamp and Unit Discrepancy

`ContextSnapshot.capturedAt` is defined in `00-shared-types.md` as:

```swift
public let capturedAt: UInt64         // nanoseconds since epoch
```

The recommended helper for generating this value:

```swift
extension UInt64 {
    /// Returns the current wall-clock time as nanoseconds since the Unix epoch.
    static func now() -> UInt64 {
        UInt64(Date().timeIntervalSince1970 * 1_000_000_000)
    }
}
```

> **Discrepancy note (OQ-8):** The behavior reference provided during spec authoring showed the formula `UInt64(Date().timeIntervalSince1970 * 1_000)`, which produces milliseconds. The authoritative field definition in `00-shared-types.md` (comment: `// nanoseconds since epoch`) specifies nanoseconds. This spec adopts the `00-shared-types.md` definition (nanoseconds, multiplier `* 1_000_000_000`) as the source of truth. The team must reconcile this discrepancy before implementation — if milliseconds are the intended unit, `00-shared-types.md` must be updated to reflect this.

### Device and App Context Capture

`DeviceContext` is constructed once by the SDK composition root before `DefaultContextsHub.init` is called, using the following system APIs:

| Field | Source API |
|---|---|
| `manufacturer` | Hardcoded `"Apple"` |
| `model` | `sysctlbyname("hw.machine")` (returns e.g. `"iPhone16,2"`) |
| `osName` | `UIDevice.current.systemName` (returns `"iOS"`) |
| `osVersion` | `UIDevice.current.systemVersion` |
| `screenWidth` | `Int(UIScreen.main.bounds.width)` |
| `screenHeight` | `Int(UIScreen.main.bounds.height)` |
| `screenScale` | `Float(UIScreen.main.scale)` |
| `locale` | `Locale.current.identifier` (returns e.g. `"en_US"`) |

Dynamic fields — orientation, available memory, battery level — are explicitly excluded from `DeviceContext`. Those belong in event-level attributes, not the context hub. See OQ-3 for the question of whether `locale` (which can change while the app is running) should be re-derived on each `snapshot()` call.

`AppContext` is similarly captured once from `Bundle.main` and the `SDKConfiguration` struct:

| Field | Source |
|---|---|
| `bundleID` | `Bundle.main.bundleIdentifier ?? ""` |
| `appVersion` | `Bundle.main.infoDictionary?["CFBundleShortVersionString"]` |
| `buildNumber` | `Bundle.main.infoDictionary?["CFBundleVersion"]` |
| `sdkVersion` | SDK constant (e.g. `"2.0.0"`) |
| `appToken` | `SDKConfiguration.appToken` |
| `launchID` | `UUID().uuidString` — generated fresh on each process launch |

### User Context Persistence Tiers

`ContextPersistence` implementations (SDK-004.2) must use the following storage tiers:

| Field | Storage Tier | Rationale |
|---|---|---|
| `userID` | Keychain, `.afterFirstUnlock` accessibility | PII-adjacent identifier; survives app uninstall when a shared Keychain access group is configured; readable immediately after device boot without user unlock (critical for crash handlers during background execution). |
| `email` | Keychain, `.afterFirstUnlock` accessibility | PII — must not appear in unencrypted UserDefaults plists, which are trivially readable from filesystem backups. |
| `name` | Keychain, `.afterFirstUnlock` accessibility | PII — same reasoning as `email`. |
| `customAttributes` | Named `UserDefaults` suite | Non-PII assumed. Simpler storage; no 4 KB per-item Keychain limit concern. Host apps storing PII in `customAttributes` should provide a custom `ContextPersistence` implementation that routes the entire `customAttributes` map to Keychain (with chunking if needed — see OQ-1). |

### Keychain Accessibility and Background Execution

All Keychain items must use `kSecAttrAccessibleAfterFirstUnlock`. This ensures:

- Items are readable immediately after the device boots, even before the user unlocks the screen.
- Crash handlers that fire during a background app refresh, push notification extension, or silent push receive the persisted user context.
- Items are encrypted at rest (the default for all Keychain items on iOS).

### App Extensions and Keychain Access Groups

If the SDK is embedded in an iOS App Extension (e.g., a Share Extension, Notification Content Extension), Keychain access requires a shared Keychain access group to be configured in both the extension target's and the host app's entitlements.

The `ContextPersistence` concrete implementation (SDK-004.2) must accept an optional `keychainAccessGroup: String?` parameter. When non-nil, all Keychain operations must include `kSecAttrAccessGroup: keychainAccessGroup` in the attribute dictionary. See OQ-6 for how the access group is surfaced through SDK configuration.

### Named UserDefaults Suite

`customAttributes` storage must use a named `UserDefaults` suite:

```swift
UserDefaults(suiteName: "com.sdk.v2.contexts")
```

Using the named suite (rather than `UserDefaults.standard`) prevents key collisions with host-app data and enables the suite to be shared with App Extensions via App Groups when an `App Group` suite name is configured (e.g., `"group.com.myapp.shared"`).

### Feature Flags: Not Persisted in v2

Feature flags are not persisted across launches. They are re-fetched from the remote config service on each launch. This means:

- If the remote-config fetch has not completed by the time the first event is reported, `featureFlags` will be empty in that event's payload.
- This is an accepted trade-off in v2. A bootstrap cache (last-known flags persisted to UserDefaults) is under consideration — see OQ-4.

---

## 9. Testing Contract

### Mockable Boundaries

Two injectable protocols define the testable seams for this component:

**`ContextsHub` (protocol)** — Inject a mock implementation to unit-test the Client (SDK-005.1) and all Context Attributors (T15, T16, T17) in isolation. Any conforming type can substitute `DefaultContextsHub` without recompiling dependents.

**`ContextPersistence` (protocol)** — Inject an in-memory stub to test `DefaultContextsHub`'s persistence behavior without touching UserDefaults, Keychain, or any on-disk state.

**Minimal stubs:**

```swift
// In-memory ContextPersistence stub for unit tests
final class InMemoryContextPersistence: ContextPersistence, @unchecked Sendable {
    private var stored: UserContext?

    func loadUserContext() -> UserContext? { stored }
    func saveUserContext(_ context: UserContext) { stored = context }
    func clearUserContext() { stored = nil }
}

// Record-keeping ContextPersistence stub for asserting call counts/order
final class SpyContextPersistence: ContextPersistence, @unchecked Sendable {
    private(set) var saveCallCount = 0
    private(set) var clearCallCount = 0
    private(set) var loadCallCount = 0
    var stubbedLoad: UserContext? = nil

    func loadUserContext() -> UserContext? { loadCallCount += 1; return stubbedLoad }
    func saveUserContext(_ context: UserContext) { saveCallCount += 1 }
    func clearUserContext() { clearCallCount += 1 }
}
```

### Test Scenarios

The following scenarios must be covered. All tests construct a `DefaultContextsHub` with an `InMemoryContextPersistence` unless stated otherwise.

| # | Scenario | Setup | Expected Outcome |
|---|---|---|---|
| T1 | Snapshot on freshly initialised hub with no persisted data | `persistence.stubbedLoad = nil`; no mutations | `snapshot()` returns a `ContextSnapshot` where `userContext.userID == nil`, `userContext.email == nil`, `userContext.name == nil`, `userContext.customAttributes == [:]`, `featureFlags == [:]`, `tags == [:]`; `deviceContext` and `appContext` match the injected values. |
| T2 | `setUserID` then `snapshot()` | `await hub.setUserID("u1")` | `snapshot().userContext.userID == "u1"`; `email`, `name`, `customAttributes` remain nil / empty. `persistence.saveCallCount == 1`. |
| T3 | `setEmail` then `snapshot()` | `await hub.setEmail("alice@example.com")` | `snapshot().userContext.email == "alice@example.com"`; `userID`, `name`, `customAttributes` remain nil / empty. |
| T4 | `setUserID` then `setEmail` — field independence | `await hub.setUserID("u1"); await hub.setEmail("a@b.com")` | `snapshot()` returns `userID == "u1"` AND `email == "a@b.com"`. Each `set*` call preserves fields it did not touch. |
| T5 | `mergeCustomAttributes` — additive merge | `await hub.mergeCustomAttributes(["k": "v1"]); await hub.mergeCustomAttributes(["k": "v2", "x": "y"])` | `snapshot().userContext.customAttributes == ["k": "v2", "x": "y"]`. Second merge overwrites `"k"`, adds `"x"`, preserves nothing from removed keys. |
| T6 | `setFeatureFlags` then `setFeatureFlag` — additive | `await hub.setFeatureFlags(["a": "1"]); await hub.setFeatureFlag(key: "b", value: "2")` | `snapshot().featureFlags == ["a": "1", "b": "2"]`. |
| T7 | `setFeatureFlags` — full replace discards previous flags | `await hub.setFeatureFlag(key: "old", value: "x"); await hub.setFeatureFlags(["new": "y"])` | `snapshot().featureFlags == ["new": "y"]`. `"old"` key is absent. |
| T8 | `clearUserContext()` resets all user fields | Set all user fields; then `await hub.clearUserContext()` | `snapshot().userContext == UserContext(userID: nil, email: nil, name: nil, customAttributes: [:])`. Feature flags and tags are unaffected. `persistence.clearCallCount == 1`. |
| T9 | Persistence restore on init | `persistence.stubbedLoad = UserContext(userID: "restored", email: "r@x.com", name: "Res", customAttributes: ["tier": "gold"])` | First `snapshot()` — before any mutations — reflects the restored context: `userID == "restored"`, `email == "r@x.com"`, `name == "Res"`, `customAttributes == ["tier": "gold"]`. |
| T10 | Persistence write failure — in-memory state still updated | Stub `saveUserContext` to no-op (simulating failure / logging only); call `await hub.setUserID("u2")` | `snapshot().userContext.userID == "u2"` — in-memory state reflects the mutation even though persistence silently failed. No error is thrown. |
| T11 | 100 concurrent `setFeatureFlag` calls (structured concurrency `TaskGroup`) | Launch 100 tasks, each calling `await hub.setFeatureFlag(key: "flag_\($0)", value: "\($0)")` | No data races (verified by Swift's concurrency runtime in debug builds with `-Xfrontend -strict-concurrency=complete`). Final `snapshot().featureFlags.count == 100`. Actor serialises all writes. |
| T12 | `snapshot()` called concurrently with `setUserID` in flight | Launch two concurrent tasks: one calls `await hub.setUserID("new")`, the other calls `let s = await hub.snapshot()` | `s.userContext.userID` is either `nil` (old value) or `"new"` (new value) — never a partial/torn struct. Verified by checking that `s.userContext` is a valid `UserContext` value type. |
| T13 | `removeCustomAttribute(key:)` for nonexistent key | Call `await hub.removeCustomAttribute(key: "ghost")` on a hub with empty `customAttributes` | No crash; no error; `snapshot().userContext.customAttributes == [:]`. `persistence.saveCallCount == 1` (idempotent call is still made). |
| T14 | `mergeTags` then `removeTag` then `snapshot()` | `await hub.mergeTags(["env": "prod", "region": "us"]); await hub.removeTag(key: "region")` | `snapshot().tags == ["env": "prod"]`. `"region"` is absent. |
| T15 | `setTags` replaces entire tag map | `await hub.mergeTags(["old": "v"]); await hub.setTags(["new": "w"])` | `snapshot().tags == ["new": "w"]`. `"old"` is absent. |
| T16 | `stop()` does not clear state | Set all fields; call `hub.stop()`; call `hub.snapshot()` | State is identical to pre-stop state. `stop()` is a no-op. |
| T17 | `clearUserContext()` then `setUserID(_:)` ordering | `await hub.clearUserContext(); await hub.setUserID("after_clear")` | `snapshot().userContext.userID == "after_clear"`; all other user fields nil/empty. Actor serialisation guarantees the clear runs before the set. |
| T18 | Feature flags are NOT restored from persistence on init | Persistence stub has flags stored (hypothetically); hub init is called | `snapshot().featureFlags == [:]` — flags always start empty regardless of any stored state. (Flags are not part of the `UserContext` persistence contract.) |

---

## 10. Open Questions

- [ ] **OQ-1 — Keychain vs. UserDefaults for `customAttributes`:** Should all custom attributes be treated as potentially PII and routed through Keychain? The Keychain has an effective item size limit of approximately 4 KB after overhead. A large `customAttributes` map could exceed this. Options: (a) Keychain with chunking across multiple items, (b) encrypted UserDefaults using `CryptoKit`, (c) document explicitly that custom attributes are assumed non-PII and callers who store PII must supply a custom `ContextPersistence`. Option (c) is the current approach. Decision required before SDK-004.2 implementation starts.

- [ ] **OQ-2 — Snapshot consistency and `capturedAt` semantics:** The Client calls `snapshot()`, then performs async work (serialisation, WAL write) before the payload is transmitted. If context changes between `snapshot()` and transmission, the transmitted payload reflects a past state. Should the Client treat `capturedAt` as the canonical "event time" and always use the snapshot's timestamp rather than re-querying the hub? This should be explicitly documented in the Client spec (SDK-005.1) and confirmed with the team.

- [ ] **OQ-3 — `DeviceContext` static vs. dynamic:** `DeviceContext` is captured once at SDK start. `locale` can change at runtime (if the user changes the device language while the app is running in the background). Should `locale` be re-derived on each `snapshot()` call, or is a static capture acceptable for v2? If re-derived, `DeviceContext` would need to carry a closure or the hub would need direct access to `Locale.current`.

- [ ] **OQ-4 — Feature flag bootstrap cache:** Feature flags are not persisted and will be empty until the first remote-config fetch completes. If a crash occurs before that fetch finishes (e.g., during app launch), the crash report will have no flag context. Should the hub persist the last-known flag set to the named UserDefaults suite as a bootstrap cache, loading it on init and overwriting when the fetch completes?

- [ ] **OQ-5 — Tag and feature flag size limits:** No limit is currently enforced on the number of tags, feature flags, or custom attributes, nor on key/value string lengths. To prevent unbounded memory growth (which violates the < 50 KB footprint budget in §7), should the hub enforce maximums — e.g., 64 tags, 500 feature flags, 128 custom attributes, keys/values ≤ 256 characters — and silently drop or truncate excess entries?

- [ ] **OQ-6 — Keychain access group configuration surface:** How does the host app supply the Keychain access group for the `ContextPersistence` implementation? Options: (a) as a field on `SDKConfiguration` passed at SDK init, (b) as a separate `ContextsHubConfiguration` struct, (c) as a direct initialiser parameter on the concrete `DefaultContextPersistence` class. Option (a) is simplest for integrators. Decision should be made as part of `SDKConfiguration` design (see `00-shared-types.md`).

- [ ] **OQ-7 — Rapid user-switching ordering guarantee:** If `clearUserContext()` and `setUserID(_:)` are called in sequence within the same Swift task (both with `await`), the actor guarantees they execute in program order. However, if they are called from two different concurrent tasks without explicit ordering, there is no guarantee which executes first. Should the spec explicitly warn callers that user-switching sequences (clear + set) must be performed from a single task, or should the SDK provide a dedicated `switchUser(id:email:name:)` atomic method?

- [ ] **OQ-8 — `capturedAt` unit (nanoseconds vs. milliseconds):** As noted in §8, `00-shared-types.md` defines `capturedAt` as nanoseconds (multiplier `* 1_000_000_000`), but the behavior reference used during spec authoring showed `* 1_000` (milliseconds). The team must confirm the intended unit and update either `00-shared-types.md` or this spec accordingly. All consumers of `ContextSnapshot.capturedAt` (the Client, SDK-005.1) must use a consistent interpretation.

- [ ] **OQ-9 — App Extension support scope for v2:** Is Keychain-backed persistence in App Extensions a v2 requirement or a planned follow-up? If it is v2, the `DefaultContextPersistence` implementation (SDK-004.2) must ship with Keychain access group support and the composition root must plumb the access group from `SDKConfiguration` from day one. Deferring this to a follow-up means extension-embedded SDK instances fall back to UserDefaults-only persistence for all fields.

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial component spec derived from SDK-004 parent module spec and architecture reference docs |
