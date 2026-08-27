# createResizeObservable

> **EventTarget-based observable** — the `/core` entry point for any framework

```typescript
import { createResizeObservable } from '@crimson_dev/use-resize-observer/core';
```

---

## Signature

```typescript
function createResizeObservable(
  target: Element,
  options?: CreateResizeObservableOptions
): ResizeObservable
```

## Options

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `box` | `ResizeObserverBoxOptions` | `'content-box'` | Box model for observation |

## Return Value

```typescript
interface ResizeObservable extends EventTarget, Disposable {
  disconnect(): void;
}
```

The returned object is a standard `EventTarget` that dispatches `ResizeEvent` custom events.

## Event Detail

```typescript
interface ResizeEventDetail {
  readonly width: number;   // inlineSize from selected box
  readonly height: number;  // blockSize from selected box
  readonly entry: ResizeObserverEntry; // full raw entry
}

class ResizeEvent extends CustomEvent<ResizeEventDetail> {
  // event.type === 'resize'
  // event.detail.width, event.detail.height, event.detail.entry
}
```

---

## Usage

### Basic

```typescript
const observable = createResizeObservable(element);

observable.addEventListener('resize', (event) => {
  const { width, height } = (event as CustomEvent<ResizeEventDetail>).detail;
  console.log(`${width} × ${height}`);
});

// Later:
observable.disconnect();
```

### ES2026 `using`

```typescript
{
  using observable = createResizeObservable(element, { box: 'border-box' });

  observable.addEventListener('resize', handleResize);
  // Auto-disconnected at end of block
}
```

### Vue 3 Composable

```typescript
// useResize.ts
import { createResizeObservable } from '@crimson_dev/use-resize-observer/core';
import { onMounted, onUnmounted, ref, type Ref } from 'vue';

export function useResize(target: Ref<HTMLElement | null>) {
  const width = ref(0);
  const height = ref(0);
  let observable: ReturnType<typeof createResizeObservable> | null = null;

  onMounted(() => {
    if (!target.value) return;
    observable = createResizeObservable(target.value);
    observable.addEventListener('resize', ((e: CustomEvent) => {
      width.value = e.detail.width;
      height.value = e.detail.height;
    }) as EventListener);
  });

  onUnmounted(() => observable?.disconnect());

  return { width, height };
}
```

### Svelte 5

```svelte
<script lang="ts">
  import { createResizeObservable } from '@crimson_dev/use-resize-observer/core';

  let container: HTMLDivElement;
  let width = $state(0);
  let height = $state(0);

  $effect(() => {
    const observable = createResizeObservable(container);
    observable.addEventListener('resize', ((e: CustomEvent) => {
      width = e.detail.width;
      height = e.detail.height;
    }) as EventListener);
    return () => observable.disconnect();
  });
</script>

<div bind:this={container}>
  {width} × {height}
</div>
```

## Why EventTarget?

The `/core` entry uses `EventTarget` instead of a callback pattern because:

1. **Standard API** — works identically in browsers, Deno, Node 25+
2. **Multiple listeners** — `addEventListener` natively supports multiple handlers
3. **Once/signal** — built-in support for `{ once: true }` and `AbortSignal`
4. **Framework-agnostic** — any framework can consume `EventTarget`

## Size

This entry is only **329 bytes** min+gzip because it creates its own `ResizeObserver` directly (no pool overhead needed for single-element observation).

## Source Code

📄 [`src/core.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/core.ts)
