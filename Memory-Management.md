# Memory Management

> **GC-backed cleanup** — `FinalizationRegistry`, `WeakMap`, and automatic resource management

---

## Three Layers of Cleanup

```
Layer 1: useEffect cleanup (React unmount)
    ↓ explicit unobserve
Layer 2: WeakMap (DOM element GC)
    ↓ automatic key removal
Layer 3: FinalizationRegistry (belt-and-suspenders)
    ↓ automatic size-counter correction on element GC
```

## Layer 1: useEffect Cleanup

When a component unmounts, the `useEffect` cleanup function fires:

```typescript
useEffect(() => {
  pool.observe(element, { box }, callback);
  return () => {
    pool.unobserve(element, callback);  // ← explicit cleanup
  };
}, [targetRef, box, root]);
```

This is the primary cleanup path and handles 99% of cases.

## Layer 2: WeakMap

The pool's registry is a `WeakMap<Element, ResizeCallback | Set<ResizeCallback>>` (single callbacks are stored directly; a `Set` is allocated only when a second callback observes the same element):

```typescript
readonly #registry = new WeakMap<Element, ResizeCallback | Set<ResizeCallback>>();
```

If a DOM element is removed from the document and all JavaScript references to it are released, the `WeakMap` entry is automatically garbage collected. No manual cleanup needed.

## Layer 3: FinalizationRegistry

For edge cases where an element is garbage collected without explicit `unobserve` (e.g., a component tree is forcefully removed), the `FinalizationRegistry` provides a safety net. The browser's `ResizeObserver` already stops observing GC'd targets and the `WeakMap` entry disappears with the element, so the registry's only job is keeping the `observedCount` counter accurate:

```typescript
readonly #finalizer = new FinalizationRegistry<void>(() => {
  // Element was GC'd — the browser's ResizeObserver internally stops
  // observing garbage-collected targets. We only need to correct the
  // size counter. WeakMap entries auto-clean on GC.
  this.#size--;
});
```

### Registration

```typescript
// In observe():
this.#finalizer.register(
  target,      // value to track (the element)
  undefined,   // no held value needed — the callback only decrements
  target       // unregistration token
);
```

### Unregistration

```typescript
// In unobserve():
this.#finalizer.unregister(target);
```

If `unobserve()` is called explicitly, the finalizer registration is cancelled — preventing double cleanup.

## ES2026 Explicit Resource Management

All core classes implement `Disposable`:

```typescript
class ObserverPool implements Disposable {
  [Symbol.dispose](): void {
    this.#observer.disconnect();
    this.#scheduler.cancel();
    this.#size = 0;
  }
}

class RafScheduler implements Disposable {
  [Symbol.dispose](): void {
    this.cancel();
  }
}
```

This enables the `using` pattern:

```typescript
{
  using pool = new ObserverPool();
  using scheduler = createScheduler();
  // Resources disposed at end of block
}
```

## Memory Footprint

### Per Document Root

| Allocation | Size | Notes |
|-----------|------|-------|
| `ObserverPool` instance | ~256B | 1 per document/shadow root |
| `RafScheduler` instance | ~128B | 1 per pool |
| `ResizeObserver` instance | ~64B | 1 per pool |
| `FinalizationRegistry` | ~32B | 1 per pool |

### Per Observed Element

| Allocation | Size | Lifetime |
|-----------|------|----------|
| `WeakMap` entry | ~64B | Until element GC |
| `Set<Callback>` entry | ~32B per callback | Until unobserve |
| Finalizer registration | ~24B | Until unobserve or GC |
| rAF queue entry | ~48B | Single frame only |

### Total for 100 Elements

```
Pool overhead: ~480B (fixed, amortized across all elements)
Per element: ~120B × 100 = ~12KB
Total: ~12.5KB

Compare: 100 separate ResizeObservers ≈ ~6.4KB + overhead
```

The shared pool has slightly higher per-element overhead due to the callback Set and finalizer, but eliminates the O(n) ResizeObserver instances, callback closures, and WeakMap entries that the naive approach requires.

## Leak Prevention Checklist

| Scenario | Prevention |
|----------|-----------|
| Component unmounts | useEffect cleanup → `pool.unobserve()` |
| Element removed from DOM | WeakMap auto-cleanup |
| Element GC'd without unobserve | FinalizationRegistry corrects the counter |
| Pool disposed | `Symbol.dispose` → disconnect all |
| rAF pending on dispose | `scheduler.cancel()` clears both buffers |
| Last worker-mode hook unmounts | `cleanupIfIdle()` — observer disconnected, SAB released, bitmap reset |
