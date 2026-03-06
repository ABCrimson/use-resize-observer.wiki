# Next.js Integration

> **App Router + Pages Router** — SSR/RSC safe

---

## App Router (Recommended)

### Client Component

```tsx
// app/components/ResizablePanel.tsx
'use client';

import { useResizeObserver } from '@crimson_dev/use-resize-observer';

export function ResizablePanel() {
  const { ref, width, height } = useResizeObserver<HTMLDivElement>();

  return (
    <div ref={ref} className="panel">
      {width !== undefined
        ? `${Math.round(width)} × ${Math.round(height!)}`
        : 'Measuring...'}
    </div>
  );
}
```

### Server Component

```tsx
// app/page.tsx — Server Component (default)
import { ResizablePanel } from './components/ResizablePanel';

export default function Page() {
  return (
    <main>
      <h1>Dashboard</h1>
      <ResizablePanel />
    </main>
  );
}
```

The `'use client'` directive in the hook's source creates the client boundary automatically.

## Pages Router

```tsx
// pages/dashboard.tsx
import { useResizeObserver } from '@crimson_dev/use-resize-observer';

export default function Dashboard() {
  const { ref, width, height } = useResizeObserver<HTMLDivElement>();

  return (
    <div ref={ref}>
      {width !== undefined ? `${width} × ${height}` : 'SSR render'}
    </div>
  );
}
```

During SSR, `width` and `height` are `undefined`. After hydration, they populate with measured values.

## Worker Mode + Next.js

Add COOP/COEP headers:

```typescript
// next.config.ts
const nextConfig = {
  async headers() {
    return [{
      source: '/(.*)',
      headers: [
        { key: 'Cross-Origin-Opener-Policy', value: 'same-origin' },
        { key: 'Cross-Origin-Embedder-Policy', value: 'require-corp' },
      ],
    }];
  },
};
export default nextConfig;
```

Then use the worker hook in a client component:

```tsx
'use client';
import { useResizeObserverWorker } from '@crimson_dev/use-resize-observer/worker';
```

## Responsive Layout Pattern

```tsx
'use client';

import { useResizeObserver } from '@crimson_dev/use-resize-observer';

export function ResponsiveGrid({ children }: { children: React.ReactNode }) {
  const { ref, width } = useResizeObserver<HTMLDivElement>();

  const columns = width
    ? width >= 1200 ? 4
    : width >= 768 ? 3
    : width >= 480 ? 2
    : 1
    : 1; // SSR default

  return (
    <div
      ref={ref}
      style={{
        display: 'grid',
        gridTemplateColumns: `repeat(${columns}, 1fr)`,
        gap: 16,
      }}
    >
      {children}
    </div>
  );
}
```
