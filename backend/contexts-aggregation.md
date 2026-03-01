# Module Spec: Contexts Hub (Contexts Aggregation)

> **Spec ID:** SDK-004
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** T4 (Contexts Hub Contract), T21 (Contexts Hub Implementation)

---

## 1. Responsibility

**Does:** Maintains the authoritative key-value state of all environment contexts (device, app, user, feature flags, tags), persists user-supplied fields across process restarts via an injected `ContextPersistence` implementation, and vends a point-in-time `ContextSnapshot` to the Client on demand.

**Does not:** Produce or emit events, subscribe to data streams, perform network I/O, or enforce business logic on the values written into it. It is a passive, serialised store — not an active pipeline participant.

---

## 2. Component Index

| Spec ID | Component | File | Status |
|---|---|---|---|
| SDK-004.1 | DefaultContextsHub actor | [contexts-aggregation/default-contexts-hub.md](contexts-aggregation/default-contexts-hub.md) | Draft |
| SDK-004.2 | ContextPersistence protocol + KeychainContextPersistence + InMemoryContextPersistence | [contexts-aggregation/context-persistence.md](contexts-aggregation/context-persistence.md) | Draft |

---

## 3. Public Interface (Protocol Level)

```swift
// MARK: - ContextsHub Protocol

/// The central, mutable store for all environment context.
/// Implemented as a Swift actor to guarantee serialised writes and
/// safe concurrent reads through snapshot vending.
public protocol ContextsHub: SDKLifecycleAware, AnyObject, Sendable {

    // MARK: User Context Mutations

    /// Sets or replaces the current user identifier.
    /// Pass `nil` to clear the field (anonymous session).
    func setUserID(_ userID: String?) async

    /// Sets or replaces the user's email address.
    func setEmail(_ email: String?) async

    /// Sets or replaces the user's display name.
    func setName(_ name: String?) async

    /// Merges `attributes` into the current custom attribute map.
    /// Existing keys are overwritten; absent keys are preserved.
    func mergeCustomAttributes(_ attributes: [String: String]) async

    /// Removes a single custom attribute by key.
    func removeCustomAttribute(key: String) async

    /// Clears all user context fields (full sign-out / reset).
    func clearUserContext() async

    // MARK: Feature Flags

    /// Replaces the entire feature-flag map. Call after every remote-config fetch.
    func setFeatureFlags(_ flags: [String: String]) async

    /// Sets or updates a single feature flag.
    func setFeatureFlag(key: String, value: String) async

    // MARK: Tags

    /// Merges `tags` into the current tag map.
    /// Existing keys are overwritten; absent keys are preserved.
    func mergeTags(_ tags: [String: String]) async

    /// Removes a single tag by key.
    func removeTag(key: String) async

    /// Replaces the entire tag map.
    func setTags(_ tags: [String: String]) async

    // MARK: Snapshot

    /// Returns a consistent point-in-time snapshot of all contexts.
    /// Must complete without I/O — device and app contexts are derived
    /// from values captured at hub initialisation.
    func snapshot() async -> ContextSnapshot
}

// MARK: - ContextPersistence Protocol

/// Synchronous persistence boundary for user context.
/// Synchronous contract is intentional: the actor must not `await` during
/// a mutation, keeping writes atomic from the actor's perspective.
public protocol ContextPersistence: Sendable {
    func loadUserContext() -> UserContext?
    func saveUserContext(_ context: UserContext)
    func clearUserContext()
}
```

---

## 4. Module Dependencies

| Dependency                          | Direction                        | Purpose                                                                      |
| ----------------------------------- | -------------------------------- | ---------------------------------------------------------------------------- |
| Context Attributors (T15, T16, T17) | Inward (writers)                 | Call `set*` / `merge*` methods to update context state                       |
| Client                              | Inward (reader)                  | Calls `snapshot()` during report-payload construction                        |
| `ContextPersistence`                | Inward (injected, internal seam) | Persists and restores `UserContext` across process restarts                  |
| `DeviceContext` / `AppContext`      | Inward (injected at init)        | Immutable value types captured once at SDK start; included in every snapshot |
| `ContextSnapshot`                   | Outward (returned)               | Value type consumed by the Client during payload enrichment                  |

---

## 5. Key Data Flows

**Mutation flow (Attributor writes context):**

1. A Context Attributor (e.g. UserManagement) calls a `set*` or `merge*` method on `ContextsHub`.
2. The actor serialises the call — any concurrent writes queue behind it.
3. The actor updates its in-memory state (value-type replacement or dictionary merge).
4. The actor calls `ContextPersistence.saveUserContext(_:)` synchronously before returning, ensuring persistence is atomic with respect to the actor's own state.
5. The method returns; the caller's `await` resumes.

**Snapshot flow (Client reads context):**

1. The Client calls `snapshot()` on `ContextsHub`.
2. The actor hop occurs — the Client suspends until the actor is free.
3. The actor copies its current in-memory state into a new `ContextSnapshot` value type, stamping `capturedAt` with the current unix-millisecond timestamp.
4. The snapshot is returned to the Client. Zero I/O is performed during this step.

---

## 6. Design Decisions

- **Actor isolation:** `DefaultContextsHub` is a Swift `actor` so that all mutable state is serialised without explicit locking and is safe to access from any concurrency context.
- **Synchronous persistence contract:** `ContextPersistence` methods are synchronous (non-`async`) so the actor can call them within a mutation without introducing an `await`, which would release the actor's executor and allow interleaving writes.
- **DeviceContext captured once at init:** Device and app context is treated as static for the process lifetime. Dynamic fields (e.g. orientation, available memory) belong in event attributes, not in the context hub.
- **Feature flags not persisted:** Flags are re-fetched on each launch from remote config. Persisting them is a conscious deferral; see Open Questions if a bootstrap cache becomes necessary.
- **`snapshot()` is zero-I/O:** The Client may call `snapshot()` on crash-handling paths where I/O is unsafe or too slow. All persistence is done eagerly at mutation time so the read path is always a pure memory copy.

---

## 7. Open Questions

- [ ] **Keychain vs UserDefaults for `customAttributes`:** Should all custom attributes be treated as potentially PII and routed through Keychain? Keychain imposes a per-item size limit (~4 KB); a large attribute map could exceed it. Options: Keychain with chunking, encrypted UserDefaults, or caller documentation requiring non-PII values.
- [ ] **Snapshot consistency — `capturedAt` usage:** The `capturedAt` field exists on `ContextSnapshot`; confirm the Client treats it as "context at the moment of capture" rather than fetching a fresh snapshot just before send, to avoid context drift during async payload construction.
- [ ] **DeviceContext — static vs dynamic locale:** `Locale` can change at runtime (user changes language in Settings). Determine whether re-deriving `DeviceContext` on each `snapshot()` call is required for v2 or if a static capture is acceptable.
- [ ] **Feature flag bootstrap cache:** If the remote-config fetch has not completed before the first event is sent, flags will be empty in the snapshot. Decide whether to persist the last-known flag set to UserDefaults as a cold-start bootstrap.
- [ ] **Access group configuration scope:** Determine how the host app configures the Keychain access group for `ContextPersistence` — as part of the top-level `SDKConfiguration` or a dedicated `ContextsHubConfiguration` — and whether App Extension support is a v2 requirement.

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial draft from architecture docs |
| 2026-03-01 | Claude (draft) | Rewritten as high-level module overview; implementation detail moved to SDK-004.1 and SDK-004.2 |
