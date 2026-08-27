# Testing Guide

> **159 unit tests, a React Compiler project, 3 browser engines — ~98% coverage**

---

## Test Architecture

```
tests/
├── setup/
│   └── unit.ts              ← MockResizeObserver + rAF mock + React mock
├── unit/                     ← happy-dom environment (159 tests)
│   ├── hook.test.ts          ← useResizeObserver basics
│   ├── hook-hardening.test.ts← edge cases, box switching, cleanup
│   ├── hook-multi.test.ts    ← useResizeObserverEntries
│   ├── pool.test.ts          ← ObserverPool + getSharedPool
│   ├── scheduler.test.ts     ← RafScheduler
│   ├── factory.test.ts       ← createResizeObserver
│   ├── core.test.ts          ← createResizeObservable
│   ├── extract.test.ts       ← extractBoxSize / extractDimensions
│   ├── shim.test.ts          ← ResizeObserverShim + sumPrecise
│   ├── context.test.ts       ← ResizeObserverContext
│   ├── server.test.ts        ← SSR mock + isSupported
│   ├── worker-protocol.test.ts ← SAB slot read/write/allocate
│   ├── integration.test.ts   ← cross-module flows
│   ├── memory.test.ts        ← GC / cleanup behavior
│   ├── stress.test.ts        ← many-element stress runs
│   └── smoke.test.ts         ← entry point import verification
├── compiler/                 ← happy-dom + babel-plugin-react-compiler
│   └── hook.test.tsx         ← hook under React Compiler transformation
├── browser/                  ← Playwright (Chromium/Firefox/WebKit)
│   ├── hook.test.tsx
│   ├── hook-multi.test.tsx
│   ├── box-models.test.tsx
│   ├── pool.test.tsx
│   ├── worker.test.tsx
│   └── smoke.test.tsx
├── comparison/               ← upstream use-resize-observer comparison suite
└── e2e/                      ← visualizer E2E specs (todo placeholders)
```

## Running Tests

```bash
# All unit tests
npm test -- --project unit

# Specific test file
npm test -- --project unit tests/unit/hook.test.ts

# React Compiler compatibility tests
npm test -- --project compiler

# Browser tests (requires Playwright)
npm run test:browser

# With coverage (V8 coverage cannot run with the browser projects)
npm run test:coverage -- --project unit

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
    globals: true,
    // Vitest 5: persist transformed modules across runs
    fsModuleCache: true,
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
        plugins: [react({ babel: { plugins: ['babel-plugin-react-compiler'] } })],
        test: {
          name: 'compiler',
          include: ['tests/compiler/**/*.test.tsx'],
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
      include: ['src/**/*.ts'],
      exclude: ['src/**/*.d.ts', 'src/worker/**', 'src/shim/**', 'src/index.ts', 'src/types.ts'],
      thresholds: { lines: 95, functions: 95, branches: 85, statements: 95 },
    },
  },
});
```

## Coverage

Thresholds are **95% lines / 95% functions / 95% statements / 85% branches**. Current: ~98% lines and 100% functions — the only uncovered lines are the untestable `FinalizationRegistry` GC callback in `pool.ts`:

```bash
npm run test:coverage -- --project unit
```
