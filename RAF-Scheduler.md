# RAF Scheduler

> **Internal class** — batches resize callbacks into a single animation frame

```typescript
// Internal — not exported publicly
import { RafScheduler } from './scheduler.js';
```

---

## Overview

The `RafScheduler` solves the fundamental problem with `ResizeObserver` callbacks: they fire synchronously during layout, potentially dozens of times per frame. Calling `setState` directly would cause layout thrashing.

## Solution

```
ResizeObserver fires    →  entries queued in Map
(may fire 100x/frame)     (last-write-wins per element)
                                    │
                           ┌────────▼────────┐
                           │  requestAnimation│
                           │  Frame           │
                           │  (single rAF)    │
                           └────────┬────────┘
                                    │
                           ┌────────▼────────┐
                           │ startTransition  │
                           │ (non-urgent)     │
                           │ flush all entries│
                           └────────┬────────┘
                                    │
                              1 React render
```

## Class Structure

```typescript
class RafScheduler implements Disposable {
  readonly #buffers: readonly [Map<Element, FlushEntry>, Map<Element, FlushEntry>];
  #active: 0 | 1;                              // which buffer receives writes
  #rafId: number | null;                       // current rAF handle

  schedule(target, entry, callbacks): void;    // enqueue into the active buffer
  cancel(): void;                              // cancel pending rAF, clear both buffers
  [Symbol.dispose](): void;                    // cleanup
}

interface FlushEntry {
  readonly callbacks: ResizeCallback | ReadonlySet<ResizeCallback>;
  readonly entry: ResizeObserverEntry;
}
```

`callbacks` mirrors the pool's single-callback fast path: a lone callback is stored directly, a `Set` only when multiple callbacks observe the same element.

## Algorithm

### `schedule(target, entry, callbacks)`

```
1. buffers[active].set(target, { callbacks, entry })   ← last-write-wins
2. if (rafId === null)
   a. rafId = requestAnimationFrame(flush)
```

The `Map` key is the element itself. If the same element is scheduled multiple times before the flush, only the **last entry** is kept. This is the "last-write-wins" deduplication strategy.

### `#flush()`

```
1. flushing = buffers[active]     ← grab the filled buffer
2. active ^= 1                    ← XOR swap: writes now target the other buffer
3. startTransition(() => {
     for (const { callbacks, entry } of flushing.values()) {
       if (typeof callbacks === 'function') callbacks(entry);  ← fast path
       else for (const cb of callbacks) cb(entry);
     }
   })
4. flushing.clear()               ← empty, ready to become the active buffer again
```

### Why double-buffered?

If a callback inside `startTransition` causes a synchronous resize (e.g., by modifying DOM layout), the ResizeObserver may fire again mid-flush. Because the active buffer was swapped **before** invoking callbacks, re-entrant observations land in the *other* buffer for the next frame instead of being lost or causing infinite loops. Unlike a snapshot-copy approach, the swap is O(1) and allocates nothing — the two `Map`s are reused for the lifetime of the scheduler.

### `cancel()`

```
1. if (rafId !== null)
   a. cancelAnimationFrame(rafId)
   b. rafId = null
2. clear both buffers
```

## startTransition

The flush is wrapped in `React.startTransition()` to mark resize updates as non-urgent:

```typescript
import { startTransition } from 'react';

startTransition(() => {
  for (const { callbacks, entry } of flushing.values()) {
    if (typeof callbacks === 'function') {
      // Fast path: single callback — no iterator overhead
      callbacks(entry);
    } else {
      for (const cb of callbacks) {
        cb(entry);
      }
    }
  }
});
```

Benefits:
- **Interruptible** — user input takes priority over resize updates
- **Batched** — React combines all setState calls into one render
- **Non-blocking** — large resize cascades don't block the main thread

## Performance

| Scenario | Without Scheduler | With Scheduler |
|----------|-------------------|----------------|
| 1 element resizes | 1 setState, 1 render | 1 setState, 1 render |
| 10 elements resize | 10 setState, 10 renders | 10 setState, **1 render** |
| 100 elements resize | 100 setState, 100 renders | 100 setState, **1 render** |
| Same element 5x/frame | 5 setState, 5 renders | 1 setState, **1 render** |

## Disposable

```typescript
[Symbol.dispose](): void {
  this.cancel();
}
```

Used with `using`:
```typescript
{
  using scheduler = createScheduler();
  scheduler.schedule(el, entry, callbacks);
  // scheduler[Symbol.dispose]() called → pending rAF cancelled
}
```

## Source Code

📄 [`src/scheduler.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/scheduler.ts)
