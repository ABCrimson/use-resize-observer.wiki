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
  readonly #queue: Map<Element, FlushEntry>;  // pending entries
  #rafId: number | null;                       // current rAF handle

  schedule(target, entry, callbacks): void;    // enqueue
  cancel(): void;                              // cancel pending rAF
  [Symbol.dispose](): void;                    // cleanup
}

interface FlushEntry {
  readonly callbacks: ReadonlySet<ResizeCallback>;
  readonly entry: ResizeObserverEntry;
}
```

## Algorithm

### `schedule(target, entry, callbacks)`

```
1. queue.set(target, { callbacks, entry })    ← last-write-wins
2. if (rafId === null)
   a. rafId = requestAnimationFrame(flush)
```

The `Map` key is the element itself. If the same element is scheduled multiple times before the flush, only the **last entry** is kept. This is the "last-write-wins" deduplication strategy.

### `#flush()`

```
1. snapshot = new Map(queue)     ← copy to avoid re-entrant mutation
2. queue.clear()                  ← ready for next frame's entries
3. startTransition(() => {
     for (const { callbacks, entry } of snapshot.values()) {
       for (const cb of callbacks) {
         cb(entry);               ← invoke all registered callbacks
       }
     }
   })
```

### Why snapshot before clear?

If a callback inside `startTransition` causes a synchronous resize (e.g., by modifying DOM layout), the ResizeObserver may fire again. By snapshotting and clearing first, new entries from re-entrant observations go into the next frame's queue instead of being lost or causing infinite loops.

### `cancel()`

```
1. if (rafId !== null)
   a. cancelAnimationFrame(rafId)
   b. rafId = null
2. queue.clear()
```

## startTransition

The flush is wrapped in `React.startTransition()` to mark resize updates as non-urgent:

```typescript
import { startTransition } from 'react';

startTransition(() => {
  for (const { callbacks, entry } of snapshot.values()) {
    for (const cb of callbacks) {
      cb(entry);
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
