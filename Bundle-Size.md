# Bundle Size

> **~1.1 kB gzip main entry** — enforced by size-limit in CI

---

## Current Sizes

| Entry | Min+Gzip | Limit | Headroom |
|-------|----------|-------|----------|
| **Main** (`useResizeObserver` + pool + scheduler) | 1.12 kB | 1.2 kB | 80 B |
| **Worker** (`useResizeObserverWorker` + protocol) | 1.17 kB | 1.5 kB | 330 B |
| **Shim** (ResizeObserver polyfill) | 527 B | 1.5 kB | 973 B |
| **Server** (SSR mock) | 115 B | 300 B | 185 B |
| **Core** (EventTarget observable) | 329 B | 500 B | 171 B |

## How It's Measured

[size-limit](https://github.com/ai/size-limit) with the `@size-limit/preset-small-lib` preset:

```json
// .size-limit.json
[
  { "path": "dist/index.js", "limit": "1.2 kB", "gzip": true, "import": "{ useResizeObserver }" },
  { "path": "dist/worker.js", "limit": "1.5 kB", "gzip": true },
  { "path": "dist/shim.js", "limit": "1.5 kB", "gzip": true },
  { "path": "dist/server.js", "limit": "300 B", "gzip": true },
  { "path": "dist/core.js", "limit": "500 B", "gzip": true }
]
```

The main entry is measured as a named `{ useResizeObserver }` import, so the figure reflects what a tree-shaking consumer actually ships.

```bash
npm run size
```

## Tree Shaking

With `"sideEffects": ["./dist/shim.js"]` (everything side-effect-free except the shim), bundlers can eliminate unused exports:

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

These are inlined together by the bundler since they're tightly coupled. The 1.12 kB total is the cost of the full pool architecture — a worthwhile trade for the performance characteristics.
