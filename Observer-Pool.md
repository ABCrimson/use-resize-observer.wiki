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
┌─────────────────────────────────────┐
│           ObserverPool              │
│         implements Disposable       │
├─────────────────────────────────────┤
│ - #scheduler: RafScheduler          │
│ - #registry: WeakMap<E, Set<CB>>    │
│ - #finalizer: FinalizationRegistry  │
│ - #observer: ResizeObserver         │
│ - #size: number                     │
├─────────────────────────────────────┤
│ + observe(target, options, cb)      │
│ + unobserve(target, cb)             │
│ + get observedCount(): number       │
│ + [Symbol.dispose](): void          │
└─────────────────────────────────────┘
```

## Internal State

### `#registry: WeakMap<Element, Set<ResizeCallback>>`

The registry maps each observed element to its set of callbacks:

```
WeakMap {
  <div#sidebar> → Set { callback1, callback2 },
  <div#main>    → Set { callback3 },
  <canvas>      → Set { callback4 },
}
```

Using `WeakMap` ensures that:
- Detached elements don't prevent garbage collection
- No manual cleanup is needed for removed DOM nodes
- Memory is proportional to live elements only

### `#finalizer: FinalizationRegistry`

When an element is garbage collected without being explicitly unobserved, the finalizer decrements `#size`:

```typescript
readonly #finalizer = new FinalizationRegistry<WeakRef<Element>>((ref) => {
  const el = ref.deref();
  if (el) {
    this.#observer.unobserve(el);
    this.#size--;
  }
});
```

Registration happens in `observe()`:
```typescript
this.#finalizer.register(target, new WeakRef(target), target);
```

The third argument (`target`) is the unregistration token — used in `unobserve()` to cancel the finalizer when cleanup is explicit.

### `#observer: ResizeObserver`

A single `ResizeObserver` instance. Its callback dispatches entries to the scheduler:

```typescript
this.#observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const callbacks = this.#registry.get(entry.target);
    if (callbacks?.size) {
      this.#scheduler.schedule(entry.target, entry, callbacks);
    }
  }
});
```

## Methods

### `observe(target, options, callback)`

```
1. Get or create callback Set for target
2. If new target:
   a. Create new Set
   b. Store in WeakMap
   c. Register with FinalizationRegistry
   d. Call ResizeObserver.observe(target, options)
   e. Increment #size
3. Add callback to Set
```

### `unobserve(target, callback)`

```
1. Get callback Set for target
2. If not found → return (no-op)
3. Remove callback from Set
4. If Set is now empty:
   a. Delete WeakMap entry
   b. Unregister from FinalizationRegistry
   c. Call ResizeObserver.unobserve(target)
   d. Decrement #size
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
export const getSharedPool = (root: Document | ShadowRoot): ObserverPool => {
  const existing = poolRegistry.get(root);
  if (existing) return existing;

  // Promise.try() (ES2026) — wraps creation in microtask-aware context
  Promise.try(() => {
    if (typeof globalThis.ResizeObserver === 'undefined') {
      throw new Error('ResizeObserver is not available.');
    }
  }).catch((error: unknown) => {
    console.error(error);
  });

  const pool = new ObserverPool();
  poolRegistry.set(root, pool);
  return pool;
};
```

### Why `Promise.try()`?

`Promise.try()` (ES2026) wraps the `ResizeObserver` availability check in a microtask context. If `ResizeObserver` is unavailable:
- The error is caught and logged to console
- The pool is still created (will fail when ResizeObserver is used)
- The synchronous return path is preserved

This avoids try/catch overhead in the hot path while still providing diagnostic errors.

## Performance Characteristics

| Operation | Complexity | Notes |
|-----------|-----------|-------|
| `observe` | O(1) amortized | WeakMap get/set + Set add |
| `unobserve` | O(1) | WeakMap get + Set delete |
| `observedCount` | O(1) | Cached in `#size` |
| Memory per element | ~96 bytes | WeakMap entry + Set entry + finalizer registration |

## Source Code

📄 [`src/pool.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/pool.ts)
