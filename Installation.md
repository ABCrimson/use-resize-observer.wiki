# Installation

## npm

```bash
npm install @crimson_dev/use-resize-observer
```

## pnpm

```bash
pnpm add @crimson_dev/use-resize-observer
```

## yarn

```bash
yarn add @crimson_dev/use-resize-observer
```

## bun

```bash
bun add @crimson_dev/use-resize-observer
```

## Requirements

| Requirement | Minimum Version | Notes |
|-------------|----------------|-------|
| **Node.js** | 25.0.0 | Required for ES2026 features |
| **React** | 19.3.0 | Uses `startTransition`, automatic batching |
| **TypeScript** | 6.0 | Recommended; 5.x works but loses `isolatedDeclarations` |
| **Browser** | Chrome 120+, Firefox 120+, Safari 17.4+ | Or use `/shim` for older browsers |

## Peer Dependencies

The only peer dependency is `react >= 19.3.0`. No other runtime dependencies are required.

```json
{
  "peerDependencies": {
    "react": ">=19.3.0"
  }
}
```

## TypeScript Configuration

For the best experience, ensure your `tsconfig.json` includes:

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "verbatimModuleSyntax": true,
    "isolatedDeclarations": true,
    "strict": true
  }
}
```

## Verifying Installation

```tsx
import { useResizeObserver } from '@crimson_dev/use-resize-observer';

// If this compiles and renders, installation is correct
const Test = () => {
  const { ref, width, height } = useResizeObserver<HTMLDivElement>();
  return <div ref={ref}>{width} × {height}</div>;
};
```

## CDN Usage

For prototyping, you can use esm.sh:

```html
<script type="module">
  import { useResizeObserver } from 'https://esm.sh/@crimson_dev/use-resize-observer';
</script>
```

> **Note:** CDN usage is not recommended for production. Use a bundler for optimal tree-shaking.
