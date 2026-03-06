# TypeScript 6 Configuration

> **Strictest possible TypeScript setup** — `isolatedDeclarations`, `erasableSyntaxOnly`, `exactOptionalPropertyTypes`

---

## tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "lib": ["ESNext", "DOM", "DOM.Iterable"],
    "strict": true,
    "isolatedDeclarations": true,
    "erasableSyntaxOnly": true,
    "verbatimModuleSyntax": true,
    "exactOptionalPropertyTypes": true,
    "noUncheckedIndexedAccess": true,
    "noPropertyAccessFromIndexSignature": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "dist",
    "rootDir": "src",
    "jsx": "react-jsx"
  }
}
```

## Key Flags Explained

### `isolatedDeclarations: true`

Every exported function/variable must have **explicit type annotations**. This enables:
- Parallel `.d.ts` generation (tsdown/Rolldown)
- Faster builds (no type inference across module boundaries)
- Better documentation (types are self-documenting)

```typescript
// ✅ Explicit return type
export const createScheduler = (): RafScheduler => new RafScheduler();

// ❌ Would fail: implicit return type
export const createScheduler = () => new RafScheduler();
```

### `erasableSyntaxOnly: true`

All TypeScript-specific syntax must be strippable by simply removing it:
- No `enum` (use `as const` objects instead)
- No `namespace`
- No constructor parameter properties
- No `import x = require()`

This means Node 25's `--experimental-strip-types` can run the source directly.

### `verbatimModuleSyntax: true`

All imports/exports must use `import type` for type-only imports:

```typescript
// ✅ Correct
import type { ResizeCallback } from './types.js';

// ❌ Would fail: type imported as value
import { ResizeCallback } from './types.js';
```

### `exactOptionalPropertyTypes: true`

Optional properties cannot be explicitly set to `undefined`:

```typescript
interface Options {
  box?: 'content-box' | 'border-box';
}

// ✅ Correct
const opts: Options = {};

// ❌ Would fail
const opts: Options = { box: undefined };
```

### `noUncheckedIndexedAccess: true`

Array/object index access includes `| undefined`:

```typescript
const arr = [1, 2, 3];
const val = arr[0]; // type: number | undefined (not just number)
```

This is why the library uses `?? 0` for safe array access:
```typescript
const size = entry.contentBoxSize[0];
return { width: size?.inlineSize ?? 0, height: size?.blockSize ?? 0 };
```

## Dual Type-Check

The project verifies against both compilers:

```bash
npm run typecheck      # TypeScript 6.0 (tsc)
npm run typecheck:ts7  # TypeScript 7.0 native preview (tsgo)
```

## lib Array

```json
"lib": ["ESNext", "DOM", "DOM.Iterable"]
```

**Note:** `WebWorker` is intentionally excluded. Including both `DOM` and `WebWorker` causes `TS6200: duplicate identifier` errors for shared types like `EventTarget`. Worker-specific types are augmented in `src/env.d.ts`.
