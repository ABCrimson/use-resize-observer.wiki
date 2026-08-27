# Architecture Overview

This page explains how `@crimson_dev/use-resize-observer` achieves single-observer pooling, rAF batching, and `startTransition` integration.

## High-Level Data Flow

```
┌─────────────────────────────────────────────────────┐
│                   Your Components                    │
│  useResizeObserver()    useResizeObserverEntries()   │
│  createResizeObserver() createResizeObservable()     │
└──────────────────────────┬──────────────────────────┘
                           │ observe / unobserve
                  ┌─────────▼─────────┐
                  │    ObserverPool   │  ← 1 per document root
                  │ WeakMap<E,CB|Set> │  ← FinalizationRegistry
                  └─────────┬─────────┘
                           │ ResizeObserver callback
                  ┌────────▼────────┐
                  │   RafScheduler  │  ← Map<Element, FlushEntry>
                  │  last-write-wins│  ← requestAnimationFrame
                  └────────┬────────┘
                           │ single rAF flush
                  ┌────────▼────────┐
                  │ startTransition │  ← non-urgent batched update
                  │   setState()    │  ← 1 render per frame
                  └─────────────────┘
```

## The Shared Observer Pool

### Problem

Most resize hooks create **one `ResizeObserver` per component**. With 100 components observing elements, that's 100 separate observers competing for the browser's layout thread.

### Solution

All hook instances share a **single `ResizeObserver`** per document root through a module-level `WeakMap`:

```
poolRegistry: WeakMap<Document | ShadowRoot, ObserverPool>
```

- **`document`** → one pool for the main document
- **`shadowRoot`** → separate pool per shadow DOM boundary
- **GC-safe** — `WeakMap` allows pools to be garbage collected when roots are detached

The `ObserverPool` constructor accepts an optional `ResizeObserver` constructor for dependency injection (testing, SSR, custom implementations via `ResizeObserverContext`).

### Registration Flow

```
1. useResizeObserver mounts
2. pool = getSharedPool(element.ownerDocument)
3. pool.observe(element, { box }, callback)
4. Internal: registry.get(element) -> callback or Set<Callback> -> add
5. Internal: ResizeObserver.observe(element, options) -- ALWAYS called
```

Note: `observe()` is always called even for already-tracked elements, ensuring box option changes take effect immediately.

### Deregistration Flow

```
1. useEffect cleanup fires
2. pool.unobserve(element, callback)
3. Internal: weakMap.get(element) → directly-stored callback or Set<Callback>
4. Last callback removed → ResizeObserver.unobserve(element), WeakMap entry deleted
5. Set left with exactly 1 callback → demoted back to a directly-stored callback
```

## rAF Batching

### Problem

`ResizeObserver` callbacks fire **synchronously during layout**. Calling `setState` directly would trigger synchronous re-renders, potentially causing layout thrashing.

### Solution: `RafScheduler`

The scheduler coalesces all resize observations into a single `requestAnimationFrame` flush:

```
ResizeObserver fires → entries stored in Map<Element, FlushEntry>
                     → rAF requested (if not already pending)
                     → next animation frame: flush all entries
                     → startTransition(() => { all callbacks })
                     → React batches all setState calls → 1 render
```

### Last-Write-Wins Semantics

If an element resizes multiple times before the rAF flush (e.g., during a drag operation), only the **last** entry is kept:

```
Resize 1: element → { width: 100, height: 50 }   ← overwritten
Resize 2: element → { width: 200, height: 100 }   ← overwritten
Resize 3: element → { width: 300, height: 150 }   ← this one flushes
```

This eliminates redundant renders and ensures React sees only the final state.

## startTransition Integration

The flush is wrapped in `React.startTransition()`:

```typescript
startTransition(() => {
  for (const { callbacks, entry } of snapshot.values()) {
    for (const cb of callbacks) {
      cb(entry);
    }
  }
});
```

This marks resize updates as **non-urgent**, allowing React to:
- Interrupt resize rendering if a higher-priority update (like user input) arrives
- Batch resize updates with other pending transitions
- Avoid blocking the main thread with large resize cascades

## FinalizationRegistry

When a DOM element is removed and garbage collected, we need to clean up its pool registration. `FinalizationRegistry` handles this:

```typescript
readonly #finalizer = new FinalizationRegistry<void>(() => {
  this.#size--;
});
```

- On `pool.observe()`: element is registered with the finalizer
- On GC: the finalizer callback decrements the internal counter (the browser's ResizeObserver already stops observing GC'd targets — `WeakRef.deref()` returns `undefined` for GC'd elements, making explicit `unobserve()` impossible)
- On `pool.unobserve()`: the finalizer registration is cancelled via `unregister(element)`

This prevents stale counter values from accumulating when detached elements are never explicitly unobserved.

## Callback Identity Stability

The hook uses the **ref pattern** for stable callback identity (equivalent to `useEffectEvent`):

```typescript
const onResizeRef = useRef(onResize);
onResizeRef.current = onResize;  // Always latest closure

useEffect(() => {
  const callback = (entry) => {
    onResizeRef.current?.(entry);  // Reads latest via ref
  };
  pool.observe(element, options, callback);
  // ...
}, [targetRef, box, root]);  // onResize NOT in deps
```

This means:
- Changing `onResize` does NOT cause re-subscription to the pool
- The callback always calls the **latest** version of `onResize`
- No need for `useCallback` wrapping by consumers
- Fully React Compiler-safe

## Memory Layout (Main Thread Mode)

| Allocation | Size | Lifetime |
|-----------|------|----------|
| WeakMap entry | ~64B | Element lifetime |
| Callback Set entry | ~32B | Hook lifetime |
| Pending queue entry | ~48B | Single frame (rAF) |
| ObserverPool instance | ~256B | Document lifetime |
| RafScheduler instance | ~128B | Pool lifetime |

**No per-element ResizeObserver instance.** No per-element closure for the observer callback. No retained `ResizeObserverEntry` objects after flush.

## Disposable Pattern (ES2026)

All core classes implement `Disposable` via `Symbol.dispose`:

```typescript
// ObserverPool
[Symbol.dispose](): void {
  this.#observer.disconnect();
  this.#scheduler.cancel();
  this.#size = 0;
}

// RafScheduler
[Symbol.dispose](): void {
  this.cancel();
}

// Factory
[Symbol.dispose](): void {
  disconnect();
}
```

This enables the `using` declaration pattern:

```typescript
{
  using pool = new ObserverPool();
  pool.observe(element, options, callback);
  // pool[Symbol.dispose]() called automatically at end of block
}
```

## Next Pages

- [[Observer Pool]] — Detailed pool implementation
- [[RAF Scheduler]] — Scheduler internals
- [[Worker Mode]] — SAB-based measurement sharing with compute workers
- [[Memory Management]] — GC, finalizers, and leak prevention
