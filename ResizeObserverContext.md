# ResizeObserverContext

> **React Context for dependency injection** — useful for testing and polyfills

```typescript
import { ResizeObserverContext } from '@crimson_dev/use-resize-observer';
```

---

## Overview

`ResizeObserverContext` provides a way to inject a custom `ResizeObserver` constructor into the component tree without modifying `globalThis`.

## Use Cases

### 1. Testing

Inject a mock `ResizeObserver` for deterministic tests:

```tsx
import { ResizeObserverContext } from '@crimson_dev/use-resize-observer';

const MockResizeObserver = class {
  observe() {}
  unobserve() {}
  disconnect() {}
} as unknown as typeof ResizeObserver;

function TestWrapper({ children }: { children: React.ReactNode }) {
  return (
    // React 19: render the Context itself as the provider
    <ResizeObserverContext value={MockResizeObserver}>
      {children}
    </ResizeObserverContext>
  );
}

// In tests:
render(
  <TestWrapper>
    <MyComponent />
  </TestWrapper>
);
```

### 2. Polyfill Injection

Inject a polyfill without modifying `globalThis`:

```tsx
import { ResizeObserverContext } from '@crimson_dev/use-resize-observer';
import { ResizeObserverShim } from '@crimson_dev/use-resize-observer/shim';

function App() {
  return (
    <ResizeObserverContext value={ResizeObserverShim as unknown as typeof ResizeObserver}>
      <Dashboard />
    </ResizeObserverContext>
  );
}
```

## API

### `ResizeObserverContext`

```typescript
const ResizeObserverContext: React.Context<typeof ResizeObserver | null>
```

- Default value: `null` (falls back to `globalThis.ResizeObserver`)
- Display name: `'ResizeObserverContext'`

### `useResizeObserverConstructor()` (Internal)

```typescript
const useResizeObserverConstructor = (): typeof ResizeObserver
```

Returns the injected constructor or `globalThis.ResizeObserver`.

## Source Code

📄 [`src/context.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/context.ts)
