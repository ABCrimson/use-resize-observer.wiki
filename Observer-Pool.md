# Observer Pool

> **Internal class** — the core infrastructure enabling shared observation

```typescript
// Internal — not exported publicly
import { ObserverPool } from './pool.js';
```

---

## Overview

`ObserverPool` is the central data structure that multiplexes many element observations through a single `ResizeObserver` instance. It is the key to the library's performance characteristics.

## Class Diagram

```
┌──────────────────────────────────────────┐
│              ObserverPool                │
│           implements Disposable          │
├──────────────────────────────────────────┤
│ - #scheduler: RafScheduler               │
│ - #registry: WeakMap<E, CB | Set<CB>>    │
│ - #finalizer: FinalizationRegistry<void> │
│ - #observer: ResizeObserver              │
│ - #size: number                          │
├──────────────────────────────────────────┤
│ + observe(target, options, cb)           │
│ + unobserve(target, cb)                  │
│ + get observedCount(): number            │
│ + [Symbol.dispose](): void               │
└──────────────────────────────────────────┘
```

## Internal State

### `#registry: WeakMap<Element, ResizeCallback | Set<ResizeCallback>>`

The registry maps each observed element to its callback — stored **directly** when there is only one (the common case, avoiding a Set allocation), promoted to a `Set` when a second callback observes the same element:

```
WeakMap {
  <div#sidebar> → Set { callback1, callback2 },  ← multi-callback: Set
  <div#main>    → callback3,                     ← single-callback fast path
  <canvas>      → callback4,                     ← single-callback fast path
}
```

Using `WeakMap` ensures that:
- Detached elements don't prevent garbage collection
- No manual cleanup is needed for removed DOM nodes
- Memory is proportional to live elements only

### `#finalizer: FinalizationRegistry<void>`

When an element is garbage collected without being explicitly unobserved, the finalizer corrects the `#size` counter:

```typescript
readonly #finalizer = new FinalizationRegistry<void>(() => {
  // Element was GC'd — the browser's ResizeObserver internally stops
  // observing garbage-collected targets. We only need to correct the
  // size counter. WeakMap entries auto-clean on GC.
  this.#size--;
});
```

Registration happens in `observe()`:
```typescript
this.#finalizer.register(target, undefined, target);
```

The third argument (`target`) is the unregistration token — used in `unobserve()` to cancel the finalizer when cleanup is explicit. No `WeakRef` is held: a GC'd element cannot (and need not) be `unobserve()`d — the browser drops it on its own.

### `#observer: ResizeObserver`

A single `ResizeObserver` instance. Its callback dispatches entries to the scheduler, handling both the single-callback fast path and the Set case:

```typescript
this.#observer = new ResolvedCtor((entries) => {
  for (const entry of entries) {
    const slot = this.#registry.get(entry.target);
    // Fast path: single callback stored directly, Set for multi
    if (slot !== undefined && (typeof slot === 'function' || slot.size > 0)) {
      this.#scheduler.schedule(entry.target, entry, slot);
    }
  }
});
```

## Methods

### `observe(target, options, callback)`

```
1. Look up target in the WeakMap
2. If new target:
   a. Store the callback DIRECTLY (no Set allocation)
   b. Register with FinalizationRegistry
   c. Increment #size
3. If target already has a single callback (and it differs):
   a. Promote to Set { existing, new }
4. If target already has a Set:
   a. Add callback to the Set
5. ALWAYS call ResizeObserver.observe(target, options)
   (re-observing updates box options for already-observed targets)
```

### `unobserve(target, callback)`

```
1. Look up target in the WeakMap; not found → return (no-op)
2. Single callback stored:
   a. If it matches → delete WeakMap entry, unregister finalizer,
      ResizeObserver.unobserve(target), decrement #size
3. Set stored:
   a. Remove callback from the Set
   b. Set empty → full cleanup as above
   c. Set has exactly 1 left → demote back to a directly-stored callback
      (reclaims the Set's memory)
```

### `[Symbol.dispose]()`

```
1. Disconnect the ResizeObserver (unobserves all)
2. Cancel the scheduler (clear queue, cancel rAF)
3. Reset #size to 0
```

## Pool Registry

Pools are stored in a module-level `WeakMap`:

```typescript
const poolRegistry = new WeakMap<Document | ShadowRoot, ObserverPool>();
```

The `getSharedPool()` function manages pool creation:

```typescript
export const getSharedPool = (
  root: Document | ShadowRoot,
  Ctor?: typeof ResizeObserver,
): ObserverPool => {
  // Custom constructor (via ResizeObserverContext): dedicated, non-shared pool
  if (Ctor !== undefined) {
    return new ObserverPool(undefined, Ctor);
  }

  const existing = poolRegistry.get(root);
  if (existing) return existing;

  if (typeof globalThis.ResizeObserver === 'undefined') {
    console.error(
      new Error(
        `[@crimson_dev/use-resize-observer] ResizeObserver is not available. Import the /shim entry or use the /server entry for SSR.`,
      ),
    );
  }

  const pool = new ObserverPool();
  poolRegistry.set(root, pool);
  return pool;
};
```

Notes:
- When a **custom constructor** is injected via `ResizeObserverContext`, a dedicated (non-shared) pool is created — intentional isolation for testing and SSR provider scopes.
- If `ResizeObserver` is missing, a descriptive error is logged (pointing to `/shim` and `/server`) and the pool is still created — it will fail at observe time, keeping the synchronous return path.

## Performance Characteristics

| Operation | Complexity | Notes |
|-----------|-----------|-------|
| `observe` | O(1) amortized | WeakMap get/set; Set allocated only for a 2nd callback on the same element |
| `unobserve` | O(1) | WeakMap get + delete (or Set delete + possible demotion) |
| `observedCount` | O(1) | Cached in `#size` |
| Memory per element | ~64–96 bytes | WeakMap entry + finalizer registration (+ Set only in multi-callback case) |

## Source Code

📄 [`src/pool.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/pool.ts)
