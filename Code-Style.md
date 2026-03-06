# Code Style

> **Biome 2.4.5 + TypeScript 6 strict conventions**

---

## Formatting

Biome handles all formatting. No Prettier configuration needed.

```bash
# Check
npm run lint

# Auto-fix
npm run format
```

### Key Rules

| Rule | Setting |
|------|---------|
| Indent | 2 spaces |
| Quotes | Single |
| Semicolons | Always |
| Trailing commas | All |
| Line width | 100 |

## Linting

### Enabled Rule Categories

```json
{
  "linter": {
    "rules": {
      "recommended": true,
      "correctness": { "all": true },
      "performance": { "all": true },
      "style": { "all": true },
      "suspicious": { "all": true },
      "complexity": { "all": true },
      "security": { "all": true },
      "nursery": {
        "noSecrets": "error"
      }
    }
  }
}
```

### Overrides

Test files relax some rules:

```json
{
  "overrides": [{
    "includes": ["**/*.test.ts", "**/*.test.tsx"],
    "linter": {
      "rules": {
        "style": {
          "noNonNullAssertion": "warn"
        }
      }
    }
  }]
}
```

## Naming Conventions

| Entity | Convention | Example |
|--------|-----------|---------|
| Files | `kebab-case` | `hook-multi.ts` |
| Functions/hooks | `camelCase` | `useResizeObserver` |
| Classes | `PascalCase` | `ObserverPool` |
| Constants | `UPPER_SNAKE` | `MAX_ELEMENTS` |
| Types/Interfaces | `PascalCase` | `ResizeCallback` |
| Private fields | `#prefix` | `#scheduler` |
| Internal exports | `@internal` JSDoc | `/** @internal */` |

## Import Organization

Biome auto-sorts imports:

```typescript
// 1. External packages (alphabetical)
import type { RefObject } from 'react';
import { useEffect, useRef, useState } from 'react';

// 2. Internal modules (alphabetical)
import { getSharedPool } from './pool.js';
import type { ResizeCallback, ResizeObserverBoxOptions } from './types.js';
```

## Patterns

### Private Fields (Not Symbols)

```typescript
// ✅ ES2022 private fields
class ObserverPool {
  readonly #scheduler: RafScheduler;
  #size = 0;
}

// ❌ Avoid: TypeScript private keyword
class ObserverPool {
  private scheduler: RafScheduler;
}
```

### `as const` Over `enum`

```typescript
// ✅ Correct
export const SlotOffset = {
  InlineSize: 0,
  BlockSize: 1,
} as const;

// ❌ Avoid: enum
export enum SlotOffset {
  InlineSize = 0,
  BlockSize = 1,
}
```

### `satisfies` For Validation

```typescript
// ✅ Type-checked without widening
worker.postMessage({
  op: 'init',
  sab: sharedSab,
} satisfies WorkerMessage);
```

### Explicit Return Types

Required by `isolatedDeclarations`:

```typescript
// ✅ Explicit
export const createScheduler = (): RafScheduler => new RafScheduler();

// ❌ Fails: implicit return type
export const createScheduler = () => new RafScheduler();
```
