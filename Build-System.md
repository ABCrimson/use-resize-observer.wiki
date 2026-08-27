# Build System

> **tsdown (Rolldown) + ESM-only output**

---

## Overview

| Tool | Version | Role |
|------|---------|------|
| tsdown | 0.23.0-rc.0 | Build tool (wraps Rolldown) |
| Rolldown | 1.x | Rust-based bundler (Vite's future default) |
| TypeScript | 6.0.3 | Type checking + `.d.ts` generation |

## Build Command

```bash
npm run build
# Outputs to dist/
```

## Output Structure

```
dist/
├── index.js           ← Main entry (hook + pool + scheduler)
├── index.d.ts         ← Type declarations
├── index.js.map       ← Source maps
├── worker.js          ← Worker entry
├── worker.d.ts
├── core.js            ← Core entry (EventTarget observable)
├── core.d.ts
├── server.js          ← Server entry (SSR mock)
├── server.d.ts
├── shim.js            ← Polyfill shim
├── shim.d.ts
└── chunks/            ← Shared chunks + type declarations
    ├── extract-*.js   ← Code shared between entries
    └── types-*.d.ts   ← Shared type declarations
```

> tsdown 0.23: code splitting is always on for ESM output; chunk naming is configured through the rolldown `outputOptions.chunkFileNames` passthrough (`chunks/[name]-[hash].js`).

## Package Exports

```json
{
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    },
    "./worker": {
      "types": "./dist/worker.d.ts",
      "import": "./dist/worker.js"
    },
    "./core": { ... },
    "./server": { ... },
    "./shim": { ... },
    "./package.json": "./package.json"
  }
}
```

## Key Configuration

### `sideEffects`

Aggressive tree-shaking, with the shim's install side effect declared explicitly:

```json
{ "sideEffects": ["./dist/shim.js"] }
```

Every entry except `/shim` is side-effect-free. The shim installs `globalThis.ResizeObserver` at import time, so it is listed in the `sideEffects` array to stop bundlers from tree-shaking it away.

### ESM Only

No CommonJS output. The `"type": "module"` field in `package.json` ensures Node resolves `.js` as ESM.

### publint

```bash
npx publint
```

Verifies that the package exports are correctly configured and accessible by all major bundlers.

## Bundle Sizes

| Entry | Min+Gzip | Limit |
|-------|----------|-------|
| Main | 1.12 kB | 1.2 kB |
| Worker | 1.17 kB | 1.5 kB |
| Shim | 527 B | 1.5 kB |
| Server | 115 B | 300 B |
| Core | 329 B | 500 B |

Sizes are measured by size-limit (minified + gzipped); the main entry is measured as `import { useResizeObserver }` to reflect tree-shaken consumer cost.

Enforced by [size-limit](https://github.com/ai/size-limit):

```bash
npm run size
```
