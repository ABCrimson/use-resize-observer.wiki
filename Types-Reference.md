# Types Reference

> **All exported TypeScript types** — complete type catalog

```typescript
import type {
  ResizeCallback,
  ResizeObserverBoxOptions,
  UseResizeObserverOptions,
  UseResizeObserverResult,
  CreateResizeObserverOptions,
  ResizeObserverFactory,
} from '@crimson_dev/use-resize-observer';
```

---

## Core Types

### `ResizeCallback`

```typescript
type ResizeCallback = (entry: ResizeObserverEntry) => void;
```

Callback invoked with a `ResizeObserverEntry` on each resize observation.

### `ResizeObserverBoxOptions`

```typescript
type ResizeObserverBoxOptions =
  | 'border-box'
  | 'content-box'
  | 'device-pixel-content-box';
```

Maps to the native `ResizeObserver` box model options:

| Value | Includes | Use Case |
|-------|----------|----------|
| `'content-box'` | Content area only | Default, most common |
| `'border-box'` | Content + padding + border | Layout calculations |
| `'device-pixel-content-box'` | Physical pixels | Canvas, WebGL |

---

## Hook Types

### `UseResizeObserverOptions<T>`

```typescript
interface UseResizeObserverOptions<T extends Element = Element> {
  ref?: RefObject<T | null>;
  box?: ResizeObserverBoxOptions;    // default: 'content-box'
  root?: Document | ShadowRoot;      // default: element.ownerDocument
  onResize?: (entry: ResizeObserverEntry) => void;
}
```

### `UseResizeObserverResult<T>`

```typescript
interface UseResizeObserverResult<T extends Element = Element> {
  ref: RefObject<T | null>;
  width: number | undefined;
  height: number | undefined;
  entry: ResizeObserverEntry | undefined;
}
```

---

## Multi-Element Types

### `ResizeEntry`

```typescript
interface ResizeEntry {
  readonly width: number;
  readonly height: number;
  readonly entry: ResizeObserverEntry;
}
```

### `UseResizeObserverEntriesOptions`

```typescript
interface UseResizeObserverEntriesOptions {
  box?: ResizeObserverBoxOptions;
  root?: Document | ShadowRoot;
}
```

---

## Factory Types

### `CreateResizeObserverOptions`

```typescript
interface CreateResizeObserverOptions {
  box?: ResizeObserverBoxOptions;
  root?: Document | ShadowRoot;
}
```

### `ResizeObserverFactory`

```typescript
interface ResizeObserverFactory {
  observe(target: Element, callback: ResizeCallback): void;
  unobserve(target: Element, callback: ResizeCallback): void;
  disconnect(): void;
}
```

The factory returned by `createResizeObserver()` also implements `Disposable`:
```typescript
ResizeObserverFactory & Disposable
```

---

## Core Entry Types

### `ResizeEventDetail`

```typescript
interface ResizeEventDetail {
  readonly width: number;
  readonly height: number;
  readonly entry: ResizeObserverEntry;
}
```

### `ResizeEvent`

```typescript
class ResizeEvent extends CustomEvent<ResizeEventDetail> {
  constructor(detail: ResizeEventDetail);
  // event.type === 'resize'
}
```

### `ResizeObservable`

```typescript
interface ResizeObservable extends EventTarget, Disposable {
  disconnect(): void;
}
```

---

## Worker Types

### `UseResizeObserverWorkerOptions<T>`

```typescript
interface UseResizeObserverWorkerOptions<T extends Element = Element> {
  ref?: RefObject<T | null>;
  box?: ResizeObserverBoxOptions;
  onResize?: (dimensions: { readonly width: number; readonly height: number }) => void;
}
```

### `WorkerMessage`

```typescript
type WorkerMessage =
  | { readonly op: 'init'; readonly sab: SharedArrayBuffer }
  | { readonly op: 'observe'; readonly slotId: number }
  | { readonly op: 'unobserve'; readonly slotId: number }
  | { readonly op: 'terminate' }
  | { readonly op: 'ready' }
  | { readonly op: 'error'; readonly message: string };
```

### `SlotOffsetKey`

```typescript
type SlotOffsetKey = 'InlineSize' | 'BlockSize' | 'BorderInline' | 'BorderBlock';
```

---

## Constants

| Export | Type | Value | Entry |
|--------|------|-------|-------|
| `SLOT_BYTES` | `number` | `8` | `/worker` |
| `MAX_ELEMENTS` | `number` | `256` | `/worker` |
| `DIRTY_REGION_BYTES` | `number` | `1024` | `/worker` |
| `DATA_OFFSET` | `number` | `1024` | `/worker` |
| `SAB_SIZE` | `number` | `3072` | `/worker` |
