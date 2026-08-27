# useResizeObserver

> **Primary React hook** — the main public API surface

```typescript
import { useResizeObserver } from '@crimson_dev/use-resize-observer';
```

---

## Signature

```typescript
function useResizeObserver<T extends Element = Element>(
  options?: UseResizeObserverOptions<T>
): UseResizeObserverResult<T>
```

## Options

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `ref` | `RefObject<T \| null>` | — | External ref to observe. If omitted, an internal ref is created and returned. |
| `box` | `'content-box' \| 'border-box' \| 'device-pixel-content-box'` | `'content-box'` | Which CSS box model dimensions to report. Changing this re-observes the element. |
| `root` | `Document \| ShadowRoot` | `element.ownerDocument` | The document root scoping the observer pool. Use for Shadow DOM. |
| `onResize` | `(entry: ResizeObserverEntry) => void` | — | Imperative callback. Identity is stable via ref pattern — **do NOT wrap in `useCallback`**. |

## Return Value

```typescript
interface UseResizeObserverResult<T extends Element> {
  ref: RefObject<T | null>;              // Attach to target element
  width: number | undefined;             // Inline size (undefined until first observation)
  height: number | undefined;            // Block size (undefined until first observation)
  entry: ResizeObserverEntry | undefined; // Raw entry (undefined until first observation)
}
```

| Return | Type | Description |
|--------|------|-------------|
| `ref` | `RefObject<T \| null>` | The ref to attach to your element. Same as `options.ref` if provided, otherwise an internal ref. |
| `width` | `number \| undefined` | Inline size of the observed box model. `undefined` before first measurement. |
| `height` | `number \| undefined` | Block size of the observed box model. `undefined` before first measurement. |
| `entry` | `ResizeObserverEntry \| undefined` | The full `ResizeObserverEntry` from the browser. Access `contentRect`, `borderBoxSize`, etc. |

---

## Usage Patterns

### 1. Basic — Observe with Internal Ref

```tsx
function Card() {
  const { ref, width, height } = useResizeObserver<HTMLDivElement>();

  return (
    <div ref={ref} className="card">
      {width !== undefined ? (
        <span>{Math.round(width)} × {Math.round(height!)}</span>
      ) : (
        <span>Measuring...</span>
      )}
    </div>
  );
}
```

### 2. External Ref — Share with Other Hooks

```tsx
function InteractivePanel() {
  const panelRef = useRef<HTMLDivElement>(null);
  const { width, height } = useResizeObserver({ ref: panelRef });

  // panelRef can also be used with other hooks or imperative access
  useEffect(() => {
    panelRef.current?.focus();
  }, []);

  return <div ref={panelRef} tabIndex={0}>{width} × {height}</div>;
}
```

### 3. Border Box — Include Padding and Border

```tsx
function PaddedContainer() {
  const { ref, width, height } = useResizeObserver<HTMLDivElement>({
    box: 'border-box',
  });

  return (
    <div ref={ref} style={{ padding: 20, border: '2px solid red' }}>
      Border box: {width} × {height}
    </div>
  );
}
```

### 4. Device Pixel Content Box — Physical Pixels

```tsx
function HiDpiCanvas() {
  const { ref, width, height } = useResizeObserver<HTMLCanvasElement>({
    box: 'device-pixel-content-box',
    onResize: (entry) => {
      const canvas = entry.target as HTMLCanvasElement;
      const dpcbs = entry.devicePixelContentBoxSize[0];
      canvas.width = dpcbs?.inlineSize ?? 0;
      canvas.height = dpcbs?.blockSize ?? 0;
    },
  });

  return <canvas ref={ref} style={{ width: '100%', height: 400 }} />;
}
```

### 5. Imperative Callback — No `useCallback` Needed

```tsx
function TrackedComponent() {
  const [resizeCount, setResizeCount] = useState(0);

  const { ref } = useResizeObserver<HTMLDivElement>({
    onResize: (entry) => {
      // This closure always reads the latest resizeCount
      setResizeCount((c) => c + 1);
      analytics.track('resize', {
        width: entry.contentRect.width,
        height: entry.contentRect.height,
      });
    },
  });

  return <div ref={ref}>Resized {resizeCount} times</div>;
}
```

> **Why no `useCallback`?** The hook stores `onResize` in a ref internally (`onResizeRef.current = onResize`). The actual callback passed to the pool reads `onResizeRef.current`, so it always calls the latest version without causing re-subscription.

### 6. Shadow DOM — Custom Root

```tsx
function ShadowComponent() {
  const hostRef = useRef<HTMLDivElement>(null);
  const [shadow, setShadow] = useState<ShadowRoot | null>(null);

  useEffect(() => {
    if (hostRef.current && !hostRef.current.shadowRoot) {
      setShadow(hostRef.current.attachShadow({ mode: 'open' }));
    }
  }, []);

  return (
    <div ref={hostRef}>
      {shadow && <ShadowContent root={shadow} />}
    </div>
  );
}

function ShadowContent({ root }: { root: ShadowRoot }) {
  const { ref, width } = useResizeObserver<HTMLDivElement>({ root });
  return <div ref={ref}>Shadow width: {width}</div>;
}
```

### 7. Conditional Observation

```tsx
function ConditionalObserver({ enabled }: { enabled: boolean }) {
  const { ref, width } = useResizeObserver<HTMLDivElement>();

  // The hook observes as soon as the ref is attached to a mounted element.
  // To disable observation, simply don't attach the ref:
  return (
    <div ref={enabled ? ref : undefined}>
      {enabled ? `Width: ${width}` : 'Not observing'}
    </div>
  );
}
```

---

## Lifecycle

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Component    │     │  useEffect   │     │  ObserverPool│
│  renders      │────▶│  runs        │────▶│  .observe()  │
│  ref attached │     │  ref.current │     │  WeakMap+Set │
└──────────────┘     │  exists      │     │  RO.observe()│
                     └──────────────┘     └──────────────┘

     Element resizes
         │
         ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  ResizeObs   │     │  RafScheduler│     │  startTrans  │
│  callback    │────▶│  queue.set() │────▶│  setState()  │
│  fires       │     │  rAF flush   │     │  1 render    │
└──────────────┘     └──────────────┘     └──────────────┘

     Component unmounts
         │
         ▼
┌──────────────┐     ┌──────────────┐
│  useEffect   │     │  ObserverPool│
│  cleanup     │────▶│  .unobserve()│
│  fires       │     │  cleanup     │
└──────────────┘     └──────────────┘
```

## Dependency Array

The hook's `useEffect` depends on:

| Dependency | Re-subscribes on change? | Why |
|------------|-------------------------|-----|
| `targetRef` | Yes | Different element to observe |
| `box` | Yes | Different box model → re-observe with new options |
| `root` | Yes | Different document root → different pool |
| injected `ResizeObserver` constructor | Yes | New `ResizeObserverContext` value → different (dedicated) pool |
| `onResize` | **No** | Captured via ref pattern (stable identity) |

---

## TypeScript Generics

The type parameter `T` constrains the ref type:

```typescript
// HTMLDivElement
const { ref } = useResizeObserver<HTMLDivElement>();
// ref: RefObject<HTMLDivElement | null>

// SVGSVGElement
const { ref } = useResizeObserver<SVGSVGElement>();
// ref: RefObject<SVGSVGElement | null>

// Any Element (default)
const { ref } = useResizeObserver();
// ref: RefObject<Element | null>
```

## Source Code

📄 [`src/hook.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/hook.ts)
