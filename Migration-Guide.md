# Migration Guide

> **Migrating from other resize observer libraries**

---

## From `use-resize-observer@9`

### API Comparison

| Feature | `use-resize-observer@9` | `@crimson_dev/use-resize-observer` |
|---------|------------------------|-------------------------------------|
| Import | `import useResizeObserver from 'use-resize-observer'` | `import { useResizeObserver } from '@crimson_dev/use-resize-observer'` |
| Default export | Yes | No (named export) |
| `ref` return | `ref` | `ref` (same) |
| `width`/`height` | `number \| undefined` | `number \| undefined` (same) |
| `entry` | Not exposed | `entry: ResizeObserverEntry \| undefined` |
| `onResize` | Not supported | Supported (stable identity) |
| `box` | Not supported | `'content-box' \| 'border-box' \| 'device-pixel-content-box'` |
| `root` | Not supported | `Document \| ShadowRoot` |
| React | 16.8+ | **19.3+** |
| Module | CJS + ESM | **ESM only** |

### Migration Steps

**1. Update import:**

```diff
- import useResizeObserver from 'use-resize-observer';
+ import { useResizeObserver } from '@crimson_dev/use-resize-observer';
```

**2. Named export:**

The default export is gone. Always use named import.

**3. React version:**

Requires React 19.3.0+. If you're on React 18, stay on `use-resize-observer@9`.

**4. ESM only:**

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
