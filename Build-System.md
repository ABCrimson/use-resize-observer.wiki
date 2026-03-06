# Build System

> **tsdown (Rolldown) + ESM-only output**

---

## Overview

| Tool | Version | Role |
|------|---------|------|
| tsdown | 0.21.0-beta.5 | Build tool (wraps Rolldown) |
| Rolldown | 1.x | Rust-based bundler (Vite's future default) |
| TypeScript | 6.0 | Type checking + `.d.ts` generation |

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
└── types-*.d.ts       ← Shared type declarations
```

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

### `sideEffects: false`

Enables aggressive tree-shaking by bundlers:

```json
{ "sideEffects": false }
```

Exception: `/shim` entry has a side effect (installs `globalThis.ResizeObserver`). Bundlers handle this correctly because the side effect only runs at import time.

### ESM Only

No CommonJS output. The `"type": "module"` field in `package.json` ensures Node resolves `.js` as ESM.

### publint

```bash
npx publint
```

Verifies that the package exports are correctly configured and accessible by all major bundlers.

## Bundle Sizes

| Entry | Raw | Gzip | Limit |
|-------|-----|------|-------|
| Main | 3.2 kB | 1.03 kB | 1.2 kB |
| Worker | 4.1 kB | 1.31 kB | 1.5 kB |
| Shim | 1.8 kB | 531 B | 1.5 kB |
| Server | 289 B | 121 B | 300 B |
| Core | 982 B | 362 B | 500 B |

Enforced by [size-limit](https://github.com/ai/size-limit):

```bash
npm run size
```
