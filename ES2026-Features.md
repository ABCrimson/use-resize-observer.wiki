# ES2026 Features

> **Cutting-edge JavaScript** — this library uses the latest language features

---

## Feature Matrix

| Feature | Spec | Where Used | Fallback |
|---------|------|------------|----------|
| `using` / `Symbol.dispose` | Explicit Resource Management | Pool, Scheduler, Factory, Core observable | Manual `.disconnect()` |
| `Error.isError()` | ES2026 | Worker-mode init error normalization | `instanceof Error` |
| `Float16Array` | ES2026 | Worker protocol | — |
| `Math.sumPrecise()` | ES2026 | Shim sub-pixel normalization | Iterative sum |
| `satisfies` | TS 4.9+ | Shim entries, worker protocol constants | — |
| `FinalizationRegistry` | ES2022 | Pool GC counter correction | — |
| `WeakMap` | ES2015 | Pool registry | — |
| `Atomics.store/load/notify` | ES2017 | SAB dirty-flag protocol | — |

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

## `Error.isError()`

Robust error discrimination that works across realms (iframes, workers):

```typescript
// In useResizeObserverWorker's init catch:
} catch (error: unknown) {
  console.error(
    '[@crimson_dev/use-resize-observer/worker] Init failed:',
    Error.isError(error) ? error : new Error(String(error)),
  );
  return;
}
```

**Why not `instanceof Error`?** `instanceof` fails across realms — an `Error` from another realm is not `instanceof Error` in the main window. `Error.isError()` works correctly across all contexts.

---

## `Float16Array`

Half-precision floating point array for compact measurement storage:

```typescript
// In writeSlot() — data region starts after the Int32 dirty-flag region:
const view = new Float16Array(sab, DATA_OFFSET + slotId * SLOT_BYTES, 4);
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
// Protocol constants keep literal types while being checked (src/worker/protocol.ts)
export const SlotOffset = {
  InlineSize: 0,
  BlockSize: 1,
  BorderInline: 2,
  BorderBlock: 3,
} as const satisfies Record<string, number>;

// The shim's synthetic entries are checked against the DOM type (src/shim.ts)
entries.push({ target, contentRect: rect, /* ... */ } satisfies ResizeObserverEntry);
```

This catches typos and missing fields at compile time while preserving literal types for narrowing.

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
