# createResizeObserver

> **Framework-agnostic imperative factory** — use without React

```typescript
import { createResizeObserver } from '@crimson_dev/use-resize-observer';
```

---

## Signature

```typescript
function createResizeObserver(
  options?: CreateResizeObserverOptions
): ResizeObserverFactory & Disposable
```

## Options

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `box` | `ResizeObserverBoxOptions` | `'content-box'` | Box model for observation |
| `root` | `Document \| ShadowRoot` | `globalThis.document` | Pool scope |

## Return Value

```typescript
interface ResizeObserverFactory {
  observe(target: Element, callback: ResizeCallback): void;
  unobserve(target: Element, callback: ResizeCallback): void;
  disconnect(): void;
}

// Also implements Disposable:
// [Symbol.dispose](): void
```

---

## Usage

### Basic

```typescript
const observer = createResizeObserver({ box: 'border-box' });

observer.observe(document.getElementById('panel')!, (entry) => {
  console.log(`${entry.contentRect.width} × ${entry.contentRect.height}`);
});

// Later:
observer.disconnect();
```

### ES2026 `using` Declaration

```typescript
{
  using observer = createResizeObserver();

  observer.observe(element, (entry) => {
    console.log('Resized!', entry.contentRect);
  });

  // observer[Symbol.dispose]() called automatically
  // All observations disconnected
}
```

### Multiple Callbacks Per Element

```typescript
const observer = createResizeObserver();

const logCallback = (entry: ResizeObserverEntry) => console.log(entry);
const analyticsCallback = (entry: ResizeObserverEntry) => track(entry);

observer.observe(element, logCallback);
observer.observe(element, analyticsCallback);

// Remove just one callback:
observer.unobserve(element, logCallback);
// analyticsCallback still fires

// Remove everything:
observer.disconnect();
```

### Vanilla JS / Web Components

```javascript
import { createResizeObserver } from '@crimson_dev/use-resize-observer';

class ResizableElement extends HTMLElement {
  #observer = createResizeObserver();

  connectedCallback() {
    this.#observer.observe(this, (entry) => {
      this.style.setProperty('--width', `${entry.contentRect.width}px`);
    });
  }

  disconnectedCallback() {
    this.#observer.disconnect();
  }
}

customElements.define('resizable-element', ResizableElement);
```

## Pool Sharing

The factory uses the **same shared pool** as the React hooks. If your app uses both React hooks and the factory, they share a single `ResizeObserver` instance per document root.

## Source Code

📄 [`src/factory.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/factory.ts)
