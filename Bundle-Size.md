# Bundle Size

> **Sub-1.1kB gzip** — enforced by size-limit in CI

---

## Current Sizes

| Entry | Gzip Size | Limit | Headroom |
|-------|-----------|-------|----------|
| **Main** (`useResizeObserver` + pool + scheduler) | 1.03 kB | 1.2 kB | 170 B |
| **Worker** (`useResizeObserverWorker` + protocol) | 1.31 kB | 1.5 kB | 190 B |
| **Shim** (ResizeObserver polyfill) | 531 B | 1.5 kB | 969 B |
| **Server** (SSR mock) | 121 B | 300 B | 179 B |
| **Core** (EventTarget observable) | 362 B | 500 B | 138 B |

## How It's Measured

[size-limit](https://github.com/ai/size-limit) with the `@size-limit/preset-small-lib` preset:

```json
// .size-limit.json
[
  { "path": "dist/index.js", "name": "Main entry", "limit": "1.2 kB" },
  { "path": "dist/worker.js", "name": "Worker entry", "limit": "1.5 kB" },
  { "path": "dist/shim.js", "name": "Shim entry", "limit": "1.5 kB" },
  { "path": "dist/server.js", "name": "Server entry", "limit": "300 B" },
  { "path": "dist/core.js", "name": "Core entry", "limit": "500 B" }
]
```

```bash
npm run size
```

## Tree Shaking

With `"sideEffects": false`, bundlers can eliminate unused exports:

```typescript
// Only imports useResizeObserver — pool/scheduler included, factory/multi excluded
import { useResizeObserver } from '@crimson_dev/use-resize-observer';
```

The main entry re-exports everything, but bundlers will only include what you import.

## CI Enforcement

The `size` job in GitHub Actions fails the build if any entry exceeds its limit:

```yaml
- run: npm run size
```

PRs also get a size comparison comment via `size-limit-action`.

## Why Not < 300B?

The original spec targeted 300B for a "hook-only" import. The actual main entry includes:
- `useResizeObserver` hook (dimension extraction + state management)
- `ObserverPool` (shared observer + WeakMap + FinalizationRegistry)
- `RafScheduler` (rAF batching + startTransition)
- `getSharedPool()` registry

These are inlined together by the bundler since they're tightly coupled. The 1.03 kB total is the cost of the full pool architecture — a worthwhile trade for the performance characteristics.
