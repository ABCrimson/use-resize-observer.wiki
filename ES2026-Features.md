# ES2026 Features

> **Cutting-edge JavaScript** — this library uses the latest language features

---

## Feature Matrix

| Feature | Spec | Where Used | Fallback |
|---------|------|------------|----------|
| `using` / `Symbol.dispose` | Explicit Resource Management | Pool, Scheduler, Factory | Manual `.disconnect()` |
| `Promise.try()` | ES2026 | `getSharedPool()`, `ensureWorker()` | — |
| `Promise.withResolvers()` | ES2024 | Worker init | — |
| `Error.isError()` | ES2026 | Worker error handling | `instanceof Error` |
| `Float16Array` | ES2026 | Worker protocol | — |
| `Math.sumPrecise()` | ES2026 | Shim sub-pixel normalization | Iterative sum |
| `satisfies` | TS 4.9+ | Worker messages, shim entries | — |
| `FinalizationRegistry` | ES2022 | Pool GC cleanup | — |
| `WeakMap` | ES2015 | Pool registry | — |
| `Atomics.notify()` | ES2017 | Worker signaling | — |

---

## `using` / `Symbol.dispose`

**Explicit Resource Management** (TC39 Stage 4, ES2026) provides deterministic cleanup via the `using` keyword:

```typescript
// Before: manual cleanup
const pool = new ObserverPool();
try {
  pool.observe(element, options, callback);
} finally {
  pool[Symbol.dispose]();  // must remember to call
}

// After: automatic cleanup
{
  using pool = new ObserverPool();
  pool.observe(element, options, callback);
  // pool[Symbol.dispose]() called automatically at end of block
}
```

### Implementation

```typescript
class ObserverPool implements Disposable {
  [Symbol.dispose](): void {
    this.#observer.disconnect();
    this.#scheduler.cancel();
    this.#size = 0;
  }
}
```

All three core classes implement `Disposable`: `ObserverPool`, `RafScheduler`, and the factory returned by `createResizeObserver`.

---

## `Promise.try()`

Wraps synchronous code in a promise context. If the code throws, the error becomes a rejected promise instead of an uncaught exception:

```typescript
// In getSharedPool():
Promise.try(() => {
  if (typeof globalThis.ResizeObserver === 'undefined') {
    throw new Error('ResizeObserver is not available.');
  }
}).catch((error: unknown) => {
  console.error(error);  // Graceful error handling
});
```

**Why not try/catch?** `Promise.try()` integrates with the microtask queue, making error handling consistent with async contexts. It also avoids the performance penalty of try/catch in V8's optimizing compiler.

---

## `Promise.withResolvers()`

Creates a promise with externalized resolve/reject functions:

```typescript
// In ensureWorker():
const { promise, resolve, reject } = Promise.withResolvers<void>();

worker.addEventListener('message', (event) => {
  if (event.data.op === 'ready') resolve();
});

worker.addEventListener('error', (event) => {
  reject(new Error(event.message));
});

return promise;
```

**Why not `new Promise()`?** `Promise.withResolvers()` is cleaner when resolve/reject need to be called from event handlers outside the executor scope.

---

## `Error.isError()`

Robust error discrimination that works across realms (iframes, workers):

```typescript
// In ensureWorker() catch:
.catch((error: unknown) => {
  reject(Error.isError(error) ? error : new Error(String(error)));
});
```

**Why not `instanceof Error`?** `instanceof` fails across realms — an `Error` from a Worker iframe is not `instanceof Error` in the main window. `Error.isError()` works correctly across all contexts.

---

## `Float16Array`

Half-precision floating point array for compact measurement storage:

```typescript
// In writeSlot():
const view = new Float16Array(sab, slotId * SLOT_BYTES, 4);
view[0] = entry.contentBoxSize[0]?.inlineSize ?? 0;
view[1] = entry.contentBoxSize[0]?.blockSize ?? 0;
```

| Comparison | Float16 | Float32 |
|-----------|---------|---------|
| Size | 2 bytes | 4 bytes |
| Precision | ~3.3 digits | ~7.2 digits |
| Max value | 65,504 | 3.4×10³⁸ |
| Memory/slot | 8 bytes | 16 bytes |

3.3 digits of precision means sub-pixel accuracy up to ~2,048 CSS pixels. Sufficient for virtually all UI elements.

---

## `Math.sumPrecise()`

Compensated summation that avoids floating-point accumulation errors:

```typescript
// In shim:
export const sumPrecise = (values: number[]): number => {
  if (typeof Math.sumPrecise === 'function') {
    return Math.sumPrecise(values);
  }
  let sum = 0;
  for (const v of values) sum += v;
  return sum;
};
```

Used in the polyfill shim for sub-pixel coordinate normalization.

---

## `satisfies`

TypeScript's `satisfies` operator validates types without widening:

```typescript
// Worker messages are type-checked at construction
sharedWorker.postMessage({
  op: 'init',
  sab: sharedSab,
} satisfies WorkerMessage);
```

This catches typos in `op` and missing fields at compile time while preserving the literal type for narrowing.

---

## Type Augmentations

Since TypeScript's lib files don't yet include all ES2026 APIs, the library provides type declarations in `src/env.d.ts`:

```typescript
interface Math {
  sumPrecise(values: Iterable<number>): number;
}

interface ErrorConstructor {
  isError(value: unknown): value is Error;
}
```

These augment the global types so the library compiles without errors while using cutting-edge APIs.
