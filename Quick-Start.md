# Quick Start

## Basic Usage

The simplest way to observe element resizes:

```tsx
import { useResizeObserver } from '@crimson_dev/use-resize-observer';

function ResponsiveCard() {
  const { ref, width, height } = useResizeObserver<HTMLDivElement>();

  return (
    <div ref={ref} style={{ padding: 16, border: '1px solid #ccc' }}>
      {width !== undefined
        ? `${Math.round(width)} × ${Math.round(height!)}`
        : 'Measuring...'}
    </div>
  );
}
```

### What happens:

1. `useResizeObserver` creates an internal ref and returns it
2. You attach the ref to the element you want to observe
3. On mount, the hook registers the element with the shared observer pool
4. When the element resizes, `width` and `height` update reactively
5. On unmount, the observation is automatically cleaned up

## With an External Ref

If you already have a ref (e.g., for imperative DOM access), pass it as an option:

```tsx
import { useRef } from 'react';
import { useResizeObserver } from '@crimson_dev/use-resize-observer';

function MyComponent() {
  const myRef = useRef<HTMLDivElement>(null);
  const { width, height } = useResizeObserver({ ref: myRef });

  // myRef can also be used for other DOM operations
  const scrollToTop = () => myRef.current?.scrollTo(0, 0);

  return (
    <div ref={myRef}>
      Size: {width} × {height}
      <button onClick={scrollToTop}>Scroll to top</button>
    </div>
  );
}
```

## With a Callback

For imperative handling (e.g., canvas rendering, analytics):

```tsx
import { useResizeObserver } from '@crimson_dev/use-resize-observer';

function CanvasComponent() {
  const { ref } = useResizeObserver<HTMLCanvasElement>({
    onResize: (entry) => {
      const canvas = entry.target as HTMLCanvasElement;
      const ctx = canvas.getContext('2d');
      // Resize canvas buffer to match CSS size
      canvas.width = entry.contentRect.width * devicePixelRatio;
      canvas.height = entry.contentRect.height * devicePixelRatio;
      // Redraw...
    },
  });

  return <canvas ref={ref} style={{ width: '100%', height: 400 }} />;
}
```

> **Note:** The `onResize` callback does NOT need `useCallback`. Its identity is stable via an internal ref pattern — the hook always calls the latest version.

## Box Model Selection

Choose which CSS box model dimensions to report:

```tsx
// Content box (default) — excludes padding and border
const { width, height } = useResizeObserver({ box: 'content-box' });

// Border box — includes padding and border
const { width, height } = useResizeObserver({ box: 'border-box' });

// Device pixel content box — physical pixels (for canvas/WebGL)
const { width, height } = useResizeObserver({ box: 'device-pixel-content-box' });
```

## Multiple Elements

Observe several elements at once:

```tsx
import { useRef } from 'react';
import { useResizeObserverEntries } from '@crimson_dev/use-resize-observer';

function Dashboard() {
  const panel1 = useRef<HTMLDivElement>(null);
  const panel2 = useRef<HTMLDivElement>(null);
  const panel3 = useRef<HTMLDivElement>(null);

  const entries = useResizeObserverEntries([panel1, panel2, panel3]);

  return (
    <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr 1fr', gap: 8 }}>
      <div ref={panel1}>
        Panel 1: {entries.get(panel1.current!)?.width ?? '...'}px
      </div>
      <div ref={panel2}>
        Panel 2: {entries.get(panel2.current!)?.width ?? '...'}px
      </div>
      <div ref={panel3}>
        Panel 3: {entries.get(panel3.current!)?.width ?? '...'}px
      </div>
    </div>
  );
}
```

## Framework-Agnostic Usage

For non-React code (vanilla JS, Svelte, Vue, etc.):

```typescript
import { createResizeObserver } from '@crimson_dev/use-resize-observer';

// ES2026 using declaration — auto-cleanup
{
  using observer = createResizeObserver({ box: 'border-box' });

  observer.observe(document.getElementById('my-element')!, (entry) => {
    console.log(`Resized: ${entry.contentRect.width}×${entry.contentRect.height}`);
  });

  // observer.disconnect() called automatically at end of block
}
```

## Next Steps

- [[useResizeObserver]] — Full API reference
- [[Architecture Overview]] — How the shared pool works under the hood
- [[Worker Mode]] — SharedArrayBuffer measurement sharing with compute workers
