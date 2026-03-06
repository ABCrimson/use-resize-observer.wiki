# Testing Guide

> **72 unit tests, 3 browser engines, 100% coverage target**

---

## Test Architecture

```
tests/
├── setup/
│   └── unit.ts              ← MockResizeObserver + rAF mock + React mock
├── unit/                     ← happy-dom environment
│   ├── hook.test.ts          ← useResizeObserver basics
│   ├── hook-hardening.test.ts← edge cases, box switching, cleanup
│   ├── hook-multi.test.ts    ← useResizeObserverEntries
│   ├── pool.test.ts          ← ObserverPool + getSharedPool
│   ├── scheduler.test.ts     ← RafScheduler
│   ├── factory.test.ts       ← createResizeObserver
│   ├── core.test.ts          ← createResizeObservable
│   ├── shim.test.ts          ← ResizeObserverShim + sumPrecise
│   ├── context.test.ts       ← ResizeObserverContext
│   ├── server.test.ts        ← SSR mock + isSupported
│   └── smoke.test.ts         ← entry point import verification
└── browser/                  ← Playwright (Chromium/Firefox/WebKit)
    ├── hook.test.tsx
    ├── hook-multi.test.tsx
    ├── box-models.test.tsx
    ├── pool.test.tsx
    ├── worker.test.tsx
    └── smoke.test.tsx
```

## Running Tests

```bash
# All unit tests
npm test -- --project unit

# Specific test file
npm test -- --project unit tests/unit/hook.test.ts

# Browser tests (requires Playwright)
npm run test:browser

# With coverage
npm run test:coverage

# Watch mode
npm run test:watch
```

## Test Setup (`tests/setup/unit.ts`)

### MockResizeObserver

The setup provides a full `ResizeObserver` mock:

```typescript
class MockResizeObserver implements ResizeObserver {
  static readonly instances: MockResizeObserver[] = [];     // per-test instances
  static readonly allInstances: MockResizeObserver[] = [];  // all ever-created

  observe(target: Element, options?: ResizeObserverOptions): void;
  unobserve(target: Element): void;
  disconnect(): void;

  // Test helpers:
  triggerResize(entries: ResizeObserverEntry[]): void;
  static findObserverFor(el: Element): MockResizeObserver | undefined;
  static createEntry(target: Element, width: number, height: number): ResizeObserverEntry;
}
```

### Key Helpers

| Helper | Description |
|--------|-------------|
| `MockResizeObserver.createEntry(el, w, h)` | Creates a mock `ResizeObserverEntry` |
| `MockResizeObserver.findObserverFor(el)` | Finds the observer watching a specific element |
| `observer.triggerResize(entries)` | Manually triggers the resize callback |
| `flushRaf()` | Synchronously flushes all pending `requestAnimationFrame` callbacks |

### rAF Mock

```typescript
let rafCallbacks: FrameRequestCallback[] = [];
globalThis.requestAnimationFrame = vi.fn((cb) => {
  rafCallbacks.push(cb);
  return rafCallbacks.length;
});
globalThis.cancelAnimationFrame = vi.fn((id) => {
  rafCallbacks = rafCallbacks.filter((_, i) => i + 1 !== id);
});

// Flush all pending:
(globalThis as any).flushRaf = () => {
  const cbs = [...rafCallbacks];
  rafCallbacks = [];
  for (const cb of cbs) cb(performance.now());
};
```

### React Mock

`startTransition` is mocked to execute synchronously:

```typescript
vi.mock('react', async (importOriginal) => {
  const actual = await importOriginal<typeof import('react')>();
  return {
    ...actual,
    startTransition: (fn: () => void) => fn(),
  };
});
```

## Writing Tests

### Testing Resize Observations

```typescript
it('should update dimensions on resize', () => {
  const el = document.createElement('div');
  document.body.appendChild(el);
  const externalRef = { current: el };

  const { result } = renderHook(() =>
    useResizeObserver<HTMLDivElement>({
      ref: externalRef as React.RefObject<HTMLDivElement | null>,
    }),
  );

  // Find the observer watching our element
  const observer = MockResizeObserver.findObserverFor(el);

  act(() => {
    const entry = MockResizeObserver.createEntry(el, 640, 480);
    observer!.triggerResize([entry]);
    flushRaf();  // Flush the rAF scheduler
  });

  expect(result.current.width).toBe(640);
  expect(result.current.height).toBe(480);

  document.body.removeChild(el);
});
```

### Testing Cleanup

```typescript
it('should clean up on unmount', () => {
  const el = document.createElement('div');
  document.body.appendChild(el);
  const externalRef = { current: el };

  const { unmount } = renderHook(() =>
    useResizeObserver({
      ref: externalRef as React.RefObject<HTMLDivElement | null>,
    }),
  );

  unmount();

  // After unmount, element should no longer be observed
  const observer = MockResizeObserver.findObserverFor(el);
  expect(observer).toBeUndefined();

  document.body.removeChild(el);
});
```

### Testing ES2026 `using`

```typescript
it('should support using declaration pattern', () => {
  using pool = new ObserverPool();
  const el = document.createElement('div');
  pool.observe(el, {}, vi.fn());
  expect(pool.observedCount).toBe(1);
  // pool[Symbol.dispose]() called automatically at end of block
});
```

## Vitest Configuration

```typescript
// vitest.config.ts
import react from '@vitejs/plugin-react';
import { playwright } from '@vitest/browser-playwright';
import { defineConfig } from 'vitest/config';

export default defineConfig({
  plugins: [react()],
  test: {
    projects: [
      {
        test: {
          name: 'unit',
          include: ['tests/unit/**/*.test.ts'],
          environment: 'happy-dom',
          setupFiles: ['tests/setup/unit.ts'],
        },
      },
      {
        test: {
          name: 'browser:chromium',
          include: ['tests/browser/**/*.test.tsx'],
          browser: {
            enabled: true,
            headless: true,
            provider: playwright(),
            instances: [{ browser: 'chromium' }],
          },
        },
      },
      // ... firefox, webkit
    ],
    coverage: {
      provider: 'v8',
      thresholds: { lines: 100, functions: 100, branches: 100, statements: 100 },
    },
  },
});
```

## Coverage

The project targets **100% coverage** across all metrics:

```bash
npm run test:coverage
```
