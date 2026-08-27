# Shim Entry

> **ResizeObserver polyfill** — the `/shim` entry point for legacy browsers

```typescript
import '@crimson_dev/use-resize-observer/shim';
```

---

## What It Does

The shim provides a `ResizeObserver` polyfill for environments without native support. Import it **before** the main hook:

```typescript
import '@crimson_dev/use-resize-observer/shim';
import { useResizeObserver } from '@crimson_dev/use-resize-observer';
```

## Implementation

The polyfill uses `requestAnimationFrame` polling to detect size changes:

```
1. observe(element) → add to targets Set
2. Start rAF polling loop
3. Each frame: getBoundingClientRect() for each target
4. Compare with last known size
5. If changed → invoke callback with mock ResizeObserverEntry
6. unobserve(element) → remove from targets
7. When targets empty → stop polling
```

## Exported Utilities

### `ResizeObserverShim`

The polyfill class itself, if you need it directly:

```typescript
import { ResizeObserverShim } from '@crimson_dev/use-resize-observer/shim';

const observer = new ResizeObserverShim((entries) => {
  for (const entry of entries) {
    console.log(entry.contentRect.width, entry.contentRect.height);
  }
});
```

### `sumPrecise(values)`

ES2026 `Math.sumPrecise()` with fallback:

```typescript
import { sumPrecise } from '@crimson_dev/use-resize-observer/shim';

sumPrecise([0.1, 0.2, 0.3]); // Uses Math.sumPrecise() if available
```

## Mock Entry Format

The polyfill generates entries matching the native `ResizeObserverEntry` interface:

```typescript
{
  target: Element,
  contentRect: DOMRectReadOnly,        // from getBoundingClientRect()
  borderBoxSize: [{ inlineSize, blockSize }],
  contentBoxSize: [{ inlineSize, blockSize }],
  devicePixelContentBoxSize: [{ inlineSize: w*dpr, blockSize: h*dpr }],
} satisfies ResizeObserverEntry
```

## Auto-Installation

The shim auto-installs on import if `globalThis.ResizeObserver` is undefined:

```typescript
if (typeof globalThis.ResizeObserver === 'undefined') {
  Object.defineProperty(globalThis, 'ResizeObserver', {
    value: ResizeObserverShim,
    writable: true,
    configurable: true,
  });
}
```

Using `Object.defineProperty` (instead of direct assignment) satisfies TypeScript's `noPropertyAccessFromIndexSignature`.

## Size

527 bytes min+gzip.

## Source Code

📄 [`src/shim.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/shim.ts)
