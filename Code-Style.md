# Code Style

> **Biome 2.5.10 + TypeScript 6 strict conventions**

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

### Enabled Rules

Recommended rules plus targeted per-category escalations (from `biome.json`):

```json
{
  "linter": {
    "rules": {
      "recommended": true,
      "correctness": {
        "noUnusedVariables": "error",
        "noUnusedImports": "error",
        "useExhaustiveDependencies": "warn"
      },
      "style": { "useConst": "error", "useTemplate": "error" },
      "performance": { "noDelete": "error", "noAccumulatingSpread": "error" },
      "suspicious": { "noExplicitAny": "error", "noDoubleEquals": "error" },
      "complexity": {
        "noExcessiveCognitiveComplexity": {
          "level": "warn",
          "options": { "maxAllowedComplexity": 10 }
        }
      }
    }
  }
}
```

### Overrides

Test files may use `any`; config files may default-export:

```json
{
  "overrides": [
    {
      "includes": ["**/*.test.ts", "**/*.test.tsx", "**/*.spec.ts"],
      "linter": { "rules": { "suspicious": { "noExplicitAny": "off" } } }
    },
    {
      "includes": ["*.config.ts", "*.config.js"],
      "linter": { "rules": { "style": { "noDefaultExport": "off" } } }
    }
  ]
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
// ✅ Type-checked without widening (src/worker/protocol.ts)
export const SlotOffset = {
  InlineSize: 0,
  BlockSize: 1,
  BorderInline: 2,
  BorderBlock: 3,
} as const satisfies Record<string, number>;
```

### Explicit Return Types

Required by `isolatedDeclarations`:

```typescript
// ✅ Explicit
export const createScheduler = (): RafScheduler => new RafScheduler();

// ❌ Fails: implicit return type
export const createScheduler = () => new RafScheduler();
```
