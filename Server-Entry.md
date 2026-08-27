# Server Entry

> **SSR/RSC safe utilities** — the `/server` entry point

```typescript
import {
  createServerResizeObserverMock,
  isResizeObserverSupported,
} from '@crimson_dev/use-resize-observer/server';
```

---

## `createServerResizeObserverMock<T>()`

Returns a type-safe mock result matching the hook's return type:

```typescript
const mock = createServerResizeObserverMock<HTMLDivElement>();
// {
//   ref: { current: null },
//   width: undefined,
//   height: undefined,
//   entry: undefined,
// }
```

Use this in SSR contexts where the real hook can't run:

```tsx
function ServerSafeComponent() {
  const isServer = typeof window === 'undefined';
  const result = isServer
    ? createServerResizeObserverMock<HTMLDivElement>()
    : useResizeObserver<HTMLDivElement>();

  return <div ref={result.ref}>{result.width ?? 'Loading...'}</div>;
}
```

## `isResizeObserverSupported()`

```typescript
const supported: boolean = isResizeObserverSupported();
// true in browsers, false on server
```

Safe to call in any environment — returns `false` without throwing.

## Size

The server entry is only **115 bytes** min+gzip — the smallest entry point.

## Source Code

📄 [`src/server.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/server.ts)
