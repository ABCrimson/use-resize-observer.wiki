# Migration Guide

> **Migrating from other resize observer libraries**

---

## From upstream `use-resize-observer` (v10)

### API Comparison

| Feature | `use-resize-observer@10` | `@crimson_dev/use-resize-observer` |
|---------|--------------------------|-------------------------------------|
| Import | `import { useResizeObserver } from 'use-resize-observer'` | `import { useResizeObserver } from '@crimson_dev/use-resize-observer'` |
| Export style | Named export | Named export (same) |
| `ref` return | Ref callback | `RefObject<T \| null>` |
| `width`/`height` | Rounded (`Math.round` default, customizable `round`) | Raw floats, `number \| undefined` |
| `entry` return | Not returned (only in `onResize` payload) | `entry: ResizeObserverEntry \| undefined` |
| `onResize` arg | `{ width, height, entry }` | Raw `ResizeObserverEntry` (stable identity) |
| `box` | All three box models | All three box models (same) |
| `root` | Not supported | `Document \| ShadowRoot` |
| Observer model | 1 per hook | Shared pool + rAF batching |
| React | 18.2+ | **19.3+** |
| Module | CJS + ESM dual | **ESM only** |

### Migration Steps

**1. Update import** (upstream v10 already uses a named export, so only the package name changes):

```diff
- import { useResizeObserver } from 'use-resize-observer';
+ import { useResizeObserver } from '@crimson_dev/use-resize-observer';
```

Coming from **v9** (default export), also switch to the named import.

**2. Callback signature:**

Upstream's `onResize` receives `{ width, height, entry }`; this library passes the raw `ResizeObserverEntry` — read sizes from `entry.contentBoxSize` / `entry.borderBoxSize`.

**3. Rounding:**

Upstream rounds by default (customizable `round` option). This library returns raw floats and has no `round` option — round at the call site if you need integers.

**4. React version:**

Requires React 19.3.0+. If you're on React 18, stay on upstream `use-resize-observer@10` (React 18.2+); for React 16/17, upstream v9.

**5. ESM only:**

If your bundler needs CJS, you'll need a transform. Most modern bundlers (Vite, Next.js, Remix) handle ESM natively.

---

## From `react-resize-detector`

```diff
- import { useResizeDetector } from 'react-resize-detector';
+ import { useResizeObserver } from '@crimson_dev/use-resize-observer';

function Component() {
-   const { width, height, ref } = useResizeDetector();
+   const { ref, width, height } = useResizeObserver<HTMLDivElement>();

  return <div ref={ref}>{width} × {height}</div>;
}
```

Key differences:
- No `targetRef` — just `ref`
- No `refreshMode`/`refreshRate` — batching is automatic via rAF
- No `skipOnMount` — check `width === undefined` for initial state
- No `handleWidth`/`handleHeight` — both are always tracked

---

## From `@react-hook/resize-observer`

```diff
- import useResizeObserver from '@react-hook/resize-observer';
+ import { useResizeObserver } from '@crimson_dev/use-resize-observer';

function Component() {
  const ref = useRef<HTMLDivElement>(null);
-   const size = useResizeObserver(ref);
+   const { width, height } = useResizeObserver({ ref });

-   return <div ref={ref}>{size?.width} × {size?.height}</div>;
+   return <div ref={ref}>{width} × {height}</div>;
}
```

---

## From Raw `ResizeObserver`

```diff
function Component() {
  const ref = useRef<HTMLDivElement>(null);
- const [size, setSize] = useState({ width: 0, height: 0 });
-
- useEffect(() => {
-   if (!ref.current) return;
-   const observer = new ResizeObserver((entries) => {
-     const entry = entries[0];
-     setSize({
-       width: entry.contentRect.width,
-       height: entry.contentRect.height,
-     });
-   });
-   observer.observe(ref.current);
-   return () => observer.disconnect();
- }, []);

+ const { ref, width, height } = useResizeObserver<HTMLDivElement>();

  return <div ref={ref}>{width} × {height}</div>;
}
```

Benefits of migrating:
- Shared observer pool (not 1 observer per component)
- rAF batching (not synchronous setState in layout callback)
- startTransition wrapping (non-urgent updates)
- Automatic GC cleanup via FinalizationRegistry
- Box model selection
- TypeScript 6 strict types
