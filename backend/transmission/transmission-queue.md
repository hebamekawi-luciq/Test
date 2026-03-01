# Component Spec: Transmission Queue

> **Spec ID:** SDK-006.3
> **Parent Module:** SDK-006 (Transmission)
> **Author:** Claude (draft — pending team review)
> **Status:** Draft
> **Last Updated:** 2026-03-01
> **Architecture Ref:** T6 (Transport Contract), T23 (Transport Implementation) — queue subsystem

---

## 1. Responsibility

**Does:** Defines a generic, priority-ordered queue contract (`TransmissionQueue`) and provides the canonical binary max-heap implementation (`HeapTransmissionQueue`) that `TransmissionActor` uses to order outgoing payloads. High-priority payloads (crashes, ANRs, fatal events) are always dequeued before normal-priority payloads (regular events, APM spans), which are always dequeued before low-priority payloads (replay chunks, non-urgent data). Within a single priority tier, items are dequeued oldest-first (FIFO by `createdAt` timestamp).

**Does not:** Enforce capacity limits — that is the exclusive responsibility of `TransmissionActor`. Does not perform I/O, network calls, WAL writes, or serialization. Does not inspect payload semantics beyond `priority` and `createdAt`. Does not hold locks or manage threads; all mutation is expected to occur inside `TransmissionActor`'s isolated executor.

---

## 2. Public Interface

### 2.1 `TransmissionQueue` Protocol

```swift
import Foundation

// MARK: - TransmissionQueue

/// Priority-ordered queue abstraction for outgoing SDK payloads.
///
/// Conforming types order items by `TransmissionPriority` (descending) with
/// a secondary sort by `createdAt` (ascending — oldest first) for equal-priority
/// items. The protocol is declared `Sendable` so concrete value types that satisfy
/// it can be stored inside Swift actors without annotation warnings.
///
/// All mutating methods signal value-type semantics: every conformer must be a
/// `struct` (or equivalent value type) so that `TransmissionActor` can own it as
/// isolated state without requiring additional locking.
public protocol TransmissionQueue: Sendable {

    /// Insert a payload into the queue, maintaining priority order.
    ///
    /// Items with `priority == .high` are positioned ahead of `.normal` and `.low`
    /// items. Among equal-priority items the item with the smallest `createdAt`
    /// value (oldest, in nanoseconds since epoch) will be dequeued first.
    ///
    /// Complexity: O(log n).
    mutating func push(_ payload: any TransmittablePayload)

    /// Remove and return the highest-priority item.
    ///
    /// When multiple items share the same priority, the item with the smallest
    /// `createdAt` value is removed first (FIFO within a tier).
    /// Returns `nil` when the queue is empty.
    ///
    /// Complexity: O(log n).
    mutating func pop() -> (any TransmittablePayload)?

    /// Peek at the next item to be dequeued without removing it.
    ///
    /// Returns `nil` when the queue is empty.
    ///
    /// Complexity: O(1).
    var front: (any TransmittablePayload)? { get }

    /// The number of items currently held in the queue.
    ///
    /// Complexity: O(1).
    var count: Int { get }

    /// `true` when the queue holds no items.
    ///
    /// Complexity: O(1).
    var isEmpty: Bool { get }
}
```

### 2.2 `HeapTransmissionQueue` — Full Implementation

`HeapTransmissionQueue` is a binary max-heap where "max" is defined by the custom comparator `isHigherPriority(_:_:)`: a payload `a` is considered higher-priority than `b` if `a.priority > b.priority`, or if both have the same priority and `a.createdAt < b.createdAt` (older timestamp wins, producing FIFO ordering within a tier).

The heap is backed by a plain Swift `Array` stored in the standard level-order layout: the root is at index `0`, the children of the node at index `i` are at indices `2*i + 1` (left) and `2*i + 2` (right), and the parent of a node at index `i` is at index `(i - 1) / 2`.

```swift
// MARK: - HeapTransmissionQueue

/// Concrete priority queue backed by a binary max-heap.
///
/// ## Ordering guarantee
/// Items are dequeued in the following order:
///   1. `.high` priority before `.normal` before `.low`.
///   2. Within a priority tier, oldest `createdAt` (smallest nanosecond value) first.
///
/// ## Value semantics
/// `HeapTransmissionQueue` is a `struct`. All mutations must occur inside
/// `TransmissionActor`, which owns it as isolated state. No locking is needed.
///
/// ## Capacity
/// The queue has no internal size limit. Capacity enforcement is the
/// responsibility of `TransmissionActor`, which calls `removeLowest()` before
/// `push(_:)` whenever the queue would exceed `maxQueueSize`.
public struct HeapTransmissionQueue: TransmissionQueue, Sendable {

    // MARK: - Storage

    /// Level-order array representation of the max-heap.
    /// Index 0 is always the highest-priority item (the root).
    private var heap: [any TransmittablePayload] = []

    // MARK: - Init

    /// Creates an empty queue.
    public init() {}

    /// Creates a queue pre-populated with the given payloads.
    ///
    /// Uses Floyd's heapify algorithm to build the heap in O(n) time rather
    /// than the O(n log n) cost of pushing items individually.
    ///
    /// - Parameter payloads: Items to seed the queue with.
    public init(payloads: [any TransmittablePayload]) {
        heap = payloads
        // Floyd's bottom-up heapify: start from the last non-leaf node and sift down.
        guard heap.count > 1 else { return }
        let lastNonLeaf = (heap.count / 2) - 1
        for i in stride(from: lastNonLeaf, through: 0, by: -1) {
            siftDown(from: i)
        }
    }

    // MARK: - TransmissionQueue Conformance

    /// Insert a payload and restore the heap invariant by sifting up.
    ///
    /// Complexity: O(log n).
    public mutating func push(_ payload: any TransmittablePayload) {
        heap.append(payload)
        siftUp(from: heap.count - 1)
    }

    /// Remove and return the highest-priority payload.
    ///
    /// Swaps the root with the last element, removes the last element,
    /// then sifts the new root down to restore the heap invariant.
    ///
    /// Returns `nil` when empty.
    ///
    /// Complexity: O(log n).
    public mutating func pop() -> (any TransmittablePayload)? {
        guard !heap.isEmpty else { return nil }
        if heap.count == 1 { return heap.removeFirst() }

        // Swap root (highest priority) with the last element, then remove the last.
        heap.swapAt(0, heap.count - 1)
        let popped = heap.removeLast()
        siftDown(from: 0)
        return popped
    }

    /// The highest-priority item without removing it. `nil` when empty.
    ///
    /// Complexity: O(1).
    public var front: (any TransmittablePayload)? {
        heap.first
    }

    /// Number of items in the queue.
    ///
    /// Complexity: O(1).
    public var count: Int {
        heap.count
    }

    /// `true` when no items are present.
    ///
    /// Complexity: O(1).
    public var isEmpty: Bool {
        heap.isEmpty
    }

    // MARK: - Eviction Support

    /// Remove and return the lowest-priority item in the queue.
    ///
    /// Used exclusively by `TransmissionActor` to evict the least-valuable
    /// item when the queue is at capacity before inserting a new payload.
    ///
    /// The lowest-priority item is the one that would be dequeued last:
    /// the item with the smallest `priority` rawValue, and — among items
    /// sharing the minimum priority — the one with the largest `createdAt`
    /// (most recent / youngest within the lowest tier).
    ///
    /// ## Implementation note
    /// The current implementation performs a linear scan (O(n)) to locate the
    /// minimum item, then removes it via swap-and-sift-down (O(log n)), giving
    /// O(n) overall. At the practical maximum of n = 500 items this completes
    /// in well under 0.1 ms. See Open Questions for a discussion of min-max heap
    /// as an O(log n) alternative.
    ///
    /// Returns `nil` when the queue is empty.
    ///
    /// Complexity: O(n) find + O(log n) remove = O(n).
    public mutating func removeLowest() -> (any TransmittablePayload)? {
        guard !heap.isEmpty else { return nil }

        // Linear scan to find the index of the lowest-priority item.
        var lowestIndex = 0
        for i in 1 ..< heap.count {
            if isHigherPriority(heap[lowestIndex], heap[i]) {
                // heap[lowestIndex] is higher-priority than heap[i],
                // so heap[i] is the new candidate for "lowest".
                lowestIndex = i
            }
        }

        return removeAt(index: lowestIndex)
    }

    // MARK: - Heap Mutation Helpers

    /// Sift the element at `index` upward until the heap invariant is restored.
    /// Called after appending a new element at the end of the array.
    private mutating func siftUp(from index: Int) {
        var child = index
        while child > 0 {
            let parent = (child - 1) / 2
            guard isHigherPriority(heap[child], heap[parent]) else { break }
            heap.swapAt(child, parent)
            child = parent
        }
    }

    /// Sift the element at `index` downward until the heap invariant is restored.
    /// Called after removing the root (pop) or after a mid-heap removal.
    private mutating func siftDown(from index: Int) {
        let count = heap.count
        var parent = index
        while true {
            let left  = 2 * parent + 1
            let right = 2 * parent + 2
            var highest = parent  // index of the highest-priority among parent, left, right

            if left  < count, isHigherPriority(heap[left],  heap[highest]) { highest = left  }
            if right < count, isHigherPriority(heap[right], heap[highest]) { highest = right }

            guard highest != parent else { break }
            heap.swapAt(parent, highest)
            parent = highest
        }
    }

    /// Remove the element at an arbitrary `index` and restore the heap.
    ///
    /// Strategy: swap with the last element, remove last, then sift both up and
    /// down from the new occupant's position (one direction will be a no-op).
    private mutating func removeAt(index: Int) -> any TransmittablePayload {
        guard index < heap.count else {
            // Defensive guard — should never be reached in correct usage.
            assertionFailure("[HeapTransmissionQueue] removeAt(index:) called with out-of-bounds index \(index); heap.count = \(heap.count)")
            return heap[heap.count - 1] // fallback: return last element without removing
        }

        if index == heap.count - 1 {
            // Removing the last element — no heap fixup needed.
            return heap.removeLast()
        }

        heap.swapAt(index, heap.count - 1)
        let removed = heap.removeLast()

        // The new occupant at `index` may violate the invariant in either direction.
        siftUp(from: index)
        siftDown(from: index)

        return removed
    }

    // MARK: - Comparator

    /// Returns `true` if `a` should be dequeued before `b` (i.e., `a` is "higher"
    /// in the max-heap sense).
    ///
    /// Ordering rules:
    ///   1. Higher `priority` rawValue wins.
    ///   2. On equal priority, lower `createdAt` wins (older item is dequeued first,
    ///      producing FIFO order within a priority tier).
    private func isHigherPriority(
        _ a: any TransmittablePayload,
        _ b: any TransmittablePayload
    ) -> Bool {
        if a.priority != b.priority {
            return a.priority > b.priority
        }
        // Tie-break: earlier timestamp = higher priority (FIFO).
        return a.createdAt < b.createdAt
    }
}
```

### 2.3 Heap Invariant, Illustrated

For a queue containing payloads with the following (priority, createdAt) pairs, the valid max-heap arrangement looks like this:

```
Payloads inserted (in order):
  P1: (priority: .normal,  createdAt: T+10)
  P2: (priority: .high,    createdAt: T+20)
  P3: (priority: .high,    createdAt: T+05)   ← older .high than P2
  P4: (priority: .low,     createdAt: T+01)
  P5: (priority: .normal,  createdAt: T+03)

Expected pop() sequence:
  1st → P3 (.high,   T+05)   — highest priority, oldest within .high
  2nd → P2 (.high,   T+20)
  3rd → P5 (.normal, T+03)   — .normal tier, oldest first
  4th → P1 (.normal, T+10)
  5th → P4 (.low,    T+01)   — only .low item

Heap array after all pushes (one valid arrangement):
  Index 0 → P3 (.high,   T+05)  [root — highest priority]
  Index 1 → P2 (.high,   T+20)
  Index 2 → P1 (.normal, T+10)
  Index 3 → P4 (.low,    T+01)
  Index 4 → P5 (.normal, T+03)

             P3 (.high, T+05)
            /                \
  P2 (.high, T+20)    P1 (.normal, T+10)
   /          \
P4(.low,T+01) P5(.normal,T+03)
```

The invariant holds: every node is "higher priority" than its children under `isHigherPriority(_:_:)`.

### 2.4 `removeAt(index:)` Correctness Note

When removing a mid-heap element, the replacement node (last element moved to the vacated index) may be either greater or less than its new neighbours. The implementation calls `siftUp` followed by `siftDown`. Exactly one of these will be a no-op in every case:

- If the replacement is greater than its parent, `siftUp` moves it up and `siftDown` is a no-op (it is already greater than its children, since it was swapped from a leaf region).
- If the replacement is less than a child, `siftDown` moves it down and `siftUp` is a no-op.
- If the replacement is already in a valid position, both are no-ops.

---

## 3. Dependencies

| Dependency | Interface | Direction | Purpose |
|---|---|---|---|
| `TransmittablePayload` (00-shared-types) | Protocol | Inbound | Provides `payloadID`, `priority`, and `createdAt` — the only payload fields the queue inspects |
| `TransmissionPriority` (00-shared-types) | `Comparable` enum (`.low = 0`, `.normal = 1`, `.high = 2`) | Inbound | Drives the primary sort key in `isHigherPriority(_:_:)` |
| `TransmissionActor` (SDK-006 internal) | Owns and mutates `HeapTransmissionQueue` | Inbound | The sole mutator of the queue at runtime; responsible for capacity enforcement and eviction via `removeLowest()` |
| `Foundation.UUID` | Value type | Inbound (via `TransmittablePayload.payloadID`) | Payload identity — not inspected by the queue itself, but carried through |

No framework imports beyond `Foundation` are required. The queue does not depend on UIKit, network APIs, file I/O, or any other SDK module.

---

## 4. Data Flow

### 4.1 Normal push lifecycle

```
Caller (TransmissionActor)
  │
  ├─ Checks: queue.count >= maxQueueSize?
  │     Yes → queue.removeLowest()          [evict the cheapest item]
  │           ↳ WALStore.remove(evicted.payloadID)   [outside queue's scope]
  │
  ├─ queue.push(newPayload)
  │     ↳ heap.append(newPayload)           [O(1) amortized]
  │     ↳ siftUp(from: heap.count - 1)     [O(log n) — restores invariant]
  │
  └─ [push complete; front is now the highest-priority item]
```

### 4.2 Normal pop lifecycle

```
TransmissionActor (drain cycle)
  │
  ├─ guard !queue.isEmpty else { return }
  │
  ├─ let payload = queue.pop()
  │     ↳ heap.swapAt(0, last)             [move root to end]
  │     ↳ let item = heap.removeLast()     [remove old root — O(1)]
  │     ↳ siftDown(from: 0)               [O(log n) — restores invariant]
  │     ↳ returns item
  │
  ├─ payload.encode() → Data              [outside queue's scope]
  ├─ URLSession POST → server             [outside queue's scope]
  └─ WALStore.remove(payload.payloadID)   [outside queue's scope]
```

### 4.3 Eviction flow (capacity exceeded)

When `TransmissionActor` receives a new high-priority payload but the queue is at capacity (`count >= maxQueueSize`), it must evict before pushing. The eviction strategy is: remove the single lowest-priority, youngest item (the item that would have been dequeued last).

```
TransmissionActor
  │
  ├─ incoming: .high priority crash payload
  ├─ queue.count == 500  (at capacity)
  │
  ├─ let evicted = queue.removeLowest()
  │     ↳ linear scan for min item         [O(n)]
  │     ↳ removeAt(lowestIndex)            [O(log n)]
  │     ↳ returns evicted payload
  │
  ├─ WALStore.remove(evicted.payloadID)   [outside queue's scope]
  │     ↳ logs eviction at .warn level
  │
  └─ queue.push(crashPayload)             [O(log n)]
        ↳ crash payload is now at the front
```

### 4.4 Launch recovery re-population

On `NetworkTransport` initialization, previously undelivered payloads are recovered from the WAL and bulk-inserted into a fresh `HeapTransmissionQueue` using the `init(payloads:)` initializer, which runs Floyd's heapify in O(n) rather than O(n log n) repeated pushes.

```
NetworkTransport.init(...)
  │
  ├─ let pending = try walStore.pendingPayloads()   [array, arbitrary order]
  ├─ var queue = HeapTransmissionQueue(payloads: pending)
  │     ↳ Floyd's heapify — O(n)
  └─ actor.queue = queue
```

### 4.5 Interaction diagram (TransmissionActor ↔ HeapTransmissionQueue)

```
TransmissionActor (isolated)
┌────────────────────────────────────────────────────────────────┐
│  var queue: HeapTransmissionQueue   ← value type, actor-owned  │
│                                                                  │
│  func push(_ payload) async {                                    │
│      if queue.count >= maxQueueSize {                            │
│          if let evicted = queue.removeLowest() { ... }          │
│      }                                                           │
│      queue.push(payload)                                         │
│  }                                                               │
│                                                                  │
│  func drainAndUpload() async {                                   │
│      while let payload = queue.pop() {                           │
│          // encode, upload, WAL remove                           │
│      }                                                           │
│  }                                                               │
└────────────────────────────────────────────────────────────────┘
```

---

## 5. Error Handling

| Failure | Behavior | Recoverable? |
|---|---|---|
| `push` called when queue is at capacity | `TransmissionActor` calls `removeLowest()` first; the queue itself has no size limit and will accept the push unconditionally | Yes — by `TransmissionActor` |
| `pop` on an empty queue | Returns `nil`; no state mutation | Yes |
| `front` on an empty queue | Returns `nil` | Yes |
| `removeLowest` on an empty queue | Returns `nil`; no state mutation | Yes |
| `removeAt(index:)` called with an out-of-bounds index | `assertionFailure` in DEBUG builds with a descriptive message; in RELEASE, returns the last element without modifying the queue (conservative fallback to avoid a crash on production devices). This path should never be reached in correct usage. | N/A — indicates a programming error |
| Heap invariant violated (push/pop logic bug) | There is no explicit runtime invariant check in the hot path. If a bug causes ordering violations, payloads will be dequeued in incorrect order — functionally degraded but not crash-inducing. A debug-only `validateHeapInvariant()` method (see Testing Contract) can be called from tests to assert invariants. | N/A — indicates a programming error; detectable in tests |
| `payload.encode()` throws during drain | Not the queue's concern; handled by `TransmissionActor`. The queue delivers the payload via `pop()` successfully. | Yes — by `TransmissionActor` |

---

## 6. Threading & Concurrency

### 6.1 Actor isolation guarantees serial access

`HeapTransmissionQueue` is a `struct` (value type). It is stored as a `var` property on `TransmissionActor`. Swift's actor model guarantees that only one task may execute on the actor's executor at a time — there is therefore no concurrent mutation of the queue and **no locking is needed inside `HeapTransmissionQueue`**.

```swift
internal actor TransmissionActor {
    // The queue is exclusively owned by this actor.
    // Only code running on TransmissionActor's executor may read or write it.
    private var queue: HeapTransmissionQueue = HeapTransmissionQueue()

    // All push/pop operations are actor-isolated: callers must await.
    func push(_ payload: any TransmittablePayload) async { ... }
    func drainAndUpload() async { ... }
}
```

### 6.2 `Sendable` requirements

`TransmissionQueue` is declared `Sendable` at the protocol level. This is required because the protocol type `any TransmissionQueue` may be passed across actor boundaries in certain test injection scenarios. Conforming to `Sendable` imposes no runtime overhead; it is a compile-time constraint only.

`HeapTransmissionQueue` satisfies `Sendable` automatically because:
- Its sole stored property `heap: [any TransmittablePayload]` is an `Array`.
- `Array` is `Sendable` when its element type is `Sendable`.
- `any TransmittablePayload` is `Sendable` because `TransmittablePayload` is declared `: Sendable`.

### 6.3 Why `mutating` on protocol methods

The `TransmissionQueue` protocol uses `mutating` on `push` and `pop` to signal that all conformers must be value types (structs). A class-based conformer would be a protocol violation in intent (though not currently enforced at the type level). Using `mutating` also makes the copy-on-write semantics explicit: any caller that holds a copy of the queue before a mutation will see the pre-mutation state, which is the correct semantics for a value type.

### 6.4 No internal concurrency primitives

`HeapTransmissionQueue` contains no `DispatchQueue`, `NSLock`, `NSRecursiveLock`, `os_unfair_lock`, `Mutex`, `Task`, or other concurrency primitives. It is a pure data structure. All concurrency safety is provided externally by `TransmissionActor`.

---

## 7. Performance Constraints

### 7.1 Complexity table

| Operation | Complexity | Notes |
|---|---|---|
| `push` | O(log n) | Append + sift up |
| `pop` | O(log n) | Swap root with last + sift down |
| `front` (peek) | O(1) | `heap.first` |
| `count` | O(1) | `heap.count` |
| `isEmpty` | O(1) | `heap.isEmpty` |
| `removeLowest` | O(n) find + O(log n) remove | Linear scan for min; see Open Questions for O(log n) alternative |
| `init(payloads:)` (Floyd heapify) | O(n) | Preferred for bulk recovery from WAL |

### 7.2 Time budgets

| Metric | Budget | Rationale |
|---|---|---|
| `push` at n = 500 | < 0.05 ms | log₂(500) ≈ 9 comparisons; trivial on any iOS device |
| `pop` at n = 500 | < 0.05 ms | Same number of comparisons as push |
| `front` (peek) | < 0.001 ms | Single array index dereference |
| `removeLowest` at n = 500 | < 0.1 ms | 500 comparisons + 9 fixup comparisons |
| `init(payloads:)` at n = 500 | < 0.5 ms | Floyd heapify: ≈ n comparisons total |
| Memory overhead per entry (beyond payload itself) | ~24 bytes | Existential container (`any TransmittablePayload`) metadata overhead |
| Total queue memory at n = 500 (container overhead only) | ~12 KB | 500 × 24 bytes; payload bodies accounted for separately |

### 7.3 Memory layout

`any TransmittablePayload` is an existential container. On 64-bit systems, a Swift protocol existential for a class-backed type takes 40 bytes (two words for the witness tables, one for the value), while a value-type conformer that fits in three words is stored inline. In practice, all SDK payload types exceed three words and will be heap-allocated. The array slot itself stores only the existential reference, not the payload bytes.

At the practical cap of 500 items, the array's allocated capacity is at most ~4 KB of pointer-sized slots (8 bytes × 500) plus the ~12 KB existential container overhead. Payload bodies (encoded Data, stack traces, etc.) are accounted for separately and are not the queue's concern.

---

## 8. Platform-Specific Notes

### 8.1 Swift Collections `Heap` consideration

Apple's open-source `swift-collections` package (available from Swift 5.7+) includes a `Heap<Element>` type. At the time of this spec, adopting `swift-collections` was not decided for SDK v2. If the package is added as a dependency for other uses, the `HeapTransmissionQueue` implementation should be evaluated against `swift-collections.Heap` as a potential replacement for the internal `heap: [any TransmittablePayload]` storage. The primary consideration is that `swift-collections.Heap` requires `Element: Comparable`, which would require wrapping `any TransmittablePayload` in a `Comparable`-conforming box type.

### 8.2 iOS 13 compatibility

- The `actor` keyword requires Swift 5.5 / Xcode 13+ (iOS deployment target has no direct bearing on Swift language features, but Xcode 13 is required).
- `any TransmittablePayload` (the `any` keyword for existential types) requires Swift 5.7 / Xcode 14+.
- `HeapTransmissionQueue` itself uses no API introduced after iOS 13. The `Array` backing store and integer arithmetic are fully available on iOS 13+.
- `Duration` (used in `RetryPolicy` within the parent module) requires Swift 5.7+, but `HeapTransmissionQueue` does not use `Duration` directly.

### 8.3 `Sendable` and strict concurrency checking

SDK v2 is built with Swift strict concurrency checking (`-strict-concurrency=complete`). The existential type `any TransmittablePayload` satisfies `Sendable` transitively because `TransmittablePayload: Sendable`. Conformers that store `class` properties must mark those properties carefully or be final classes with `@unchecked Sendable`. `HeapTransmissionQueue` itself is a struct with no class properties, so it satisfies `Sendable` unconditionally.

### 8.4 Copy-on-write and array mutation

Swift `Array` uses copy-on-write (CoW) semantics. Because `HeapTransmissionQueue` is a `struct` stored on an `actor`, mutations to `heap` inside `push`, `pop`, `removeLowest`, and related methods trigger a CoW copy only if another reference to the same array storage exists. Since the actor owns the queue exclusively, there is no second reference in steady state, and CoW copies do not occur on the hot path. This is a correctness and performance non-issue in practice, but worth noting for engineers writing tests that copy a `HeapTransmissionQueue` value to inspect before-and-after state.

### 8.5 Crash-path considerations

Crash reporters (for `.high`-priority payloads such as `CrashEvent` and `ANREvent`) must enqueue a payload before the process terminates. The `push` operation in `HeapTransmissionQueue` allocates memory (array append triggers a potential reallocation). On crash paths, memory allocation may fail. This is outside the queue's scope — the crash reporting subsystem is responsible for pre-allocating its payload and calling `push` from a path that does not risk re-entry or allocation failure. See the parent module (SDK-006) for crash-path WAL flush considerations.

---

## 9. Testing Contract

### 9.1 Mockable boundaries

- `TransmissionQueue` (protocol) — inject a `MockTransmissionQueue` into `TransmissionActor` unit tests to control exactly which payloads are returned by `pop()`, record push calls, and assert eviction behaviour without needing real heap logic.
- `HeapTransmissionQueue` — test directly as a value type; no mocking needed. Because it is a struct, tests can capture snapshots before and after mutations.

```swift
/// Test double: records all push calls; returns pre-programmed payloads on pop.
struct MockTransmissionQueue: TransmissionQueue {
    var pushedPayloads: [any TransmittablePayload] = []
    var popQueue: [any TransmittablePayload] = []  // FIFO; pre-loaded in tests
    var front: (any TransmittablePayload)? { popQueue.first }
    var count: Int { popQueue.count }
    var isEmpty: Bool { popQueue.isEmpty }

    mutating func push(_ payload: any TransmittablePayload) {
        pushedPayloads.append(payload)
    }
    mutating func pop() -> (any TransmittablePayload)? {
        popQueue.isEmpty ? nil : popQueue.removeFirst()
    }
}
```

### 9.2 Debug-only heap invariant validator

Add the following method in a `#if DEBUG` block for use in test assertions:

```swift
#if DEBUG
extension HeapTransmissionQueue {
    /// Walks the entire heap array and asserts that every parent satisfies
    /// `isHigherPriority(parent, child)` for both its children.
    /// Fails with a descriptive message if the invariant is broken.
    func validateHeapInvariant(file: StaticString = #file, line: UInt = #line) {
        for i in 0 ..< heap.count {
            let left  = 2 * i + 1
            let right = 2 * i + 2
            if left < heap.count {
                assert(
                    !isHigherPriority(heap[left], heap[i]),
                    "Heap invariant violated at index \(i): left child [\(left)] has higher priority than parent",
                    file: file, line: line
                )
            }
            if right < heap.count {
                assert(
                    !isHigherPriority(heap[right], heap[i]),
                    "Heap invariant violated at index \(i): right child [\(right)] has higher priority than parent",
                    file: file, line: line
                )
            }
        }
    }
}
#endif
```

### 9.3 Key test scenarios

| # | Scenario | Expected outcome |
|---|---|---|
| 1 | Push one `.high` and one `.low` payload (in that order); `pop()` twice | First pop returns `.high` item; second returns `.low` item |
| 2 | Push one `.low` then one `.high` (reversed insertion order); `pop()` | Returns `.high` item regardless of insertion order |
| 3 | Push three `.normal` payloads with `createdAt` T+30, T+10, T+20; pop all | Pop order is T+10, T+20, T+30 (ascending `createdAt` — FIFO within tier) |
| 4 | Mix of all three priorities, various timestamps; pop all | All `.high` items (oldest first), then all `.normal` (oldest first), then all `.low` (oldest first) |
| 5 | `pop()` on empty queue | Returns `nil`; `count` is 0; `isEmpty` is `true`; no crash |
| 6 | `front` on empty queue | Returns `nil`; no state mutation |
| 7 | `front` does not remove the element | After calling `front`, `count` is unchanged; subsequent `pop()` returns the same item |
| 8 | `push` 500 items; call `validateHeapInvariant()` | Invariant holds for all 500 nodes; no assertion failure |
| 9 | `pop()` on a single-element queue | Returns the element; `count` becomes 0; `isEmpty` becomes `true` |
| 10 | `removeLowest()` on a queue with one `.high`, two `.normal`, one `.low` | Returns the `.low` item; heap invariant holds after removal; remaining items pop in correct order |
| 11 | `removeLowest()` on empty queue | Returns `nil`; no crash |
| 12 | `removeLowest()` on a queue where all items share the same priority | Returns the item with the largest `createdAt` (youngest within the only tier) |
| 13 | `init(payloads:)` with 100 randomly ordered payloads; pop all | Items dequeue in priority-then-FIFO order; `validateHeapInvariant()` passes immediately after init |
| 14 | Alternating `push` and `pop` under randomized priority input (fuzz-style) | At every step, `front` matches what a naive sorted array would produce as its first element; invariant holds throughout |
| 15 | `removeAt` targets the root node (index 0) | Equivalent to `pop()`; correct item removed; heap invariant holds |
| 16 | `removeAt` targets a leaf node | Item removed; `siftUp` is a no-op; `siftDown` is a no-op; invariant holds |
| 17 | Capacity enforcement simulation: push 501 items; `TransmissionActor` calls `removeLowest()` then `push` | Final queue contains 500 items; evicted item is the lowest-priority/youngest; newly pushed item is present |
| 18 | Two `.high` payloads with identical `createdAt` values (exact tie) | Either may be dequeued first (comparator is not required to be stable for exact ties on both fields); no crash; both are eventually dequeued |

---

## 10. Open Questions

- [ ] **Min-max heap vs. naive linear scan for `removeLowest`:** A min-max heap supports both `removeMax` (O(log n)) and `removeMin` (O(log n)), eliminating the O(n) linear scan in `removeLowest`. At n ≤ 500, the linear scan completes in under 0.1 ms and the simpler single-heap implementation is easier to audit. However, if the queue capacity is raised significantly, or if `removeLowest` is called more frequently than expected, a min-max heap becomes worthwhile. Decision: accept O(n) for v2 initial release; revisit if profiling shows `removeLowest` on the critical path.

- [ ] **Should `removeLowest()` be on the `TransmissionQueue` protocol or remain an implementation detail of `HeapTransmissionQueue`?** Adding it to the protocol forces all conformers (including test mocks) to implement it, which is a reasonable contract since capacity enforcement requires it. Keeping it on the struct hides it from the protocol surface and requires `TransmissionActor` to be generic over concrete queue type (`HeapTransmissionQueue`) rather than the protocol (`any TransmissionQueue`). Current preference: add to protocol so mocks can intercept eviction calls in tests.

- [ ] **Should the queue support `removeAll(where:)` for bulk eviction?** On SDK disable or purge, `TransmissionActor` may need to drop all `.low` payloads from the queue atomically (e.g., replay chunks are useless after session end). Implementing `removeAll(where:)` naively as a filter + Floyd heapify is O(n) and cleaner than repeated `removeLowest()` calls. Worth adding to the protocol before finalising the v2 API surface.

- [ ] **Secondary sort within `.high`: FIFO by `createdAt` vs. payload type ordering.** Currently, two `.high` payloads (e.g., a crash followed by an ANR) are ordered oldest-first by `createdAt`. There is an argument for crash reports always preceding ANR/fatal-hang reports within `.high`, regardless of timestamp, since crash data is the most critical. This would require an additional comparator level (priority → payload type rank → createdAt). Decision: keep FIFO for v2; revisit if product requirements specify crash-before-ANR ordering explicitly.

- [ ] **Duplicate `payloadID` handling:** The queue does not check for duplicate `payloadID` values on `push`. If `TransmissionActor` calls `push` with the same payload twice (e.g., due to a WAL recovery race), both copies will be enqueued and both will eventually be transmitted. The backend is expected to deduplicate on `payloadID`. Should the queue enforce uniqueness via a `Set<UUID>` shadow index? Cost: O(1) amortized for insert/remove, plus ~32 bytes per entry for the UUID. Benefit: prevents duplicate transmissions in pathological cases.

- [ ] **`init(payloads:)` ordering stability:** Floyd's heapify does not guarantee a stable sort. Two payloads with identical `priority` and `createdAt` may be placed in either order. This is acceptable per spec (exact ties on both sort keys are not required to be stable). Confirm with the product team that this is acceptable before closing.

- [ ] **`removeLowest` tie-breaking among multiple lowest items:** When multiple items share the minimum priority and the maximum `createdAt`, the current implementation returns whichever one the linear scan finds last (since the comparator `isHigherPriority(heap[lowestIndex], heap[i])` updates `lowestIndex` only when `heap[i]` is strictly lower). This means on exact ties the highest-index (most recently appended to the backing array) item is evicted. This is an implementation detail, not a contractual guarantee. If a specific eviction tie-breaking rule is needed (e.g., evict the item with the highest `payloadID` lexicographically for determinism in tests), the comparator must be updated.

---

## Revision Log

| Date | Author | Change |
|---|---|---|
| 2026-03-01 | Claude (draft) | Initial draft — full implementation of HeapTransmissionQueue, all sections |
