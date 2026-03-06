# useResizeObserverEntries

> **Multi-element observation hook** — observe N elements with 1 hook call

```typescript
import { useResizeObserverEntries } from '@crimson_dev/use-resize-observer';
```

---

## Signature

```typescript
function useResizeObserverEntries(
  refs: ReadonlyArray<RefObject<Element | null>>,
  options?: UseResizeObserverEntriesOptions
): Map<Element, ResizeEntry>
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `refs` | `ReadonlyArray<RefObject<Element \| null>>` | — | Array of refs pointing to elements to observe |
| `options.box` | `'content-box' \| 'border-box' \| 'device-pixel-content-box'` | `'content-box'` | Box model for dimension extraction |
| `options.root` | `Document \| ShadowRoot` | `element.ownerDocument` | Pool scope |

## Return Value

```typescript
interface ResizeEntry {
  readonly width: number;
  readonly height: number;
  readonly entry: ResizeObserverEntry;
}

// Return type:
Map<Element, ResizeEntry>
```

The map is keyed by the observed DOM element. Look up entries using `ref.current`:

```typescript
const size = entries.get(myRef.current!);
// size?.width, size?.height, size?.entry
```

---

## Usage

### Basic Multi-Element

```tsx
function Dashboard() {
  const sidebar = useRef<HTMLDivElement>(null);
  const main = useRef<HTMLDivElement>(null);
  const footer = useRef<HTMLDivElement>(null);

  const entries = useResizeObserverEntries([sidebar, main, footer]);

  const sidebarWidth = entries.get(sidebar.current!)?.width;
  const mainWidth = entries.get(main.current!)?.width;

  return (
    <div style={{ display: 'flex' }}>
      <aside ref={sidebar}>Sidebar: {sidebarWidth}px</aside>
      <main ref={main}>Main: {mainWidth}px</main>
      <footer ref={footer}>Footer</footer>
    </div>
  );
}
```

### Dynamic Element List

```tsx
function DynamicGrid({ items }: { items: string[] }) {
  const refs = useRef<Map<string, RefObject<HTMLDivElement>>>(new Map());

  // Create refs for each item
  const refArray = items.map((item) => {
    if (!refs.current.has(item)) {
      refs.current.set(item, { current: null });
    }
    return refs.current.get(item)!;
  });

  const entries = useResizeObserverEntries(refArray);

  return (
    <div style={{ display: 'flex', flexWrap: 'wrap', gap: 8 }}>
      {items.map((item, i) => (
        <div key={item} ref={refArray[i]} style={{ flex: '1 1 200px' }}>
          {item}: {entries.get(refArray[i]!.current!)?.width ?? '...'}px
        </div>
      ))}
    </div>
  );
}
```

## How It Differs From Multiple `useResizeObserver` Calls

| Approach | Observers | Re-renders | Memory |
|----------|-----------|------------|--------|
| N × `useResizeObserver()` | 1 (shared pool) | N setState calls batched | N hooks |
| 1 × `useResizeObserverEntries()` | 1 (shared pool) | 1 Map setState | 1 hook |

Both approaches use the same shared pool. The difference is that `useResizeObserverEntries` manages a single `Map` state, producing fewer intermediate re-renders when many elements resize simultaneously.

## Source Code

📄 [`src/hook-multi.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/hook-multi.ts)
