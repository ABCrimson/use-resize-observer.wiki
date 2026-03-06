# Worker Mode

> **Off-main-thread observation** via `SharedArrayBuffer` + `Float16Array` + `Atomics`

```typescript
import { useResizeObserverWorker } from '@crimson_dev/use-resize-observer/worker';
```

---

## When to Use

Worker mode is beneficial when:

| Scenario | Recommendation |
|----------|---------------|
| < 50 observed elements | Use main-thread hook |
| ≥ 50 simultaneously resizing elements | **Worker mode** |
| Resize triggers expensive computation | **Worker mode** |
| Animations during resize (drag, panel resize) | **Worker mode** |
| Lowest possible input latency required | **Worker mode** |

## Architecture

```
┌──────────────────────────────────┐
│           Main Thread            │
│                                  │
│  useResizeObserverWorker()       │
│        │                         │
│        ▼                         │
│  ensureWorker()                  │
│        │                         │
│   ┌────▼────────────────┐        │
│   │  SharedArrayBuffer  │◄───────┤
│   │  Float16Array view  │        │
│   └────┬────────────────┘        │
│        │ rAF poll loop           │
│        ▼                         │
│  readSlot() → setState()         │
└──────────────────────────────────┘
        ▲ Atomics.notify()
        │
┌───────┴──────────────────────────┐
│          Worker Thread           │
│                                  │
│  ResizeObserver (in worker)      │
│        │                         │
│        ▼                         │
│  writeSlot() → Float16Array      │
│  Atomics.notify()                │
└──────────────────────────────────┘
```

## SharedArrayBuffer Protocol

### Memory Layout

Each observed element occupies an 8-byte slot:

```
Slot Layout (8 bytes per element):
┌──────────────┬──────────────┬──────────────┬──────────────┐
│ Offset 0-1   │ Offset 2-3   │ Offset 4-5   │ Offset 6-7   │
│ Float16      │ Float16      │ Float16      │ Float16      │
│ inlineSize   │ blockSize    │ borderInline │ borderBlock  │
│ (contentBox) │ (contentBox) │ (borderBox)  │ (borderBox)  │
└──────────────┴──────────────┴──────────────┴──────────────┘
```

### Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `SLOT_BYTES` | 8 | Bytes per element slot |
| `MAX_ELEMENTS` | 256 | Maximum simultaneous observations |
| `SAB_SIZE` | 2,048 | Total buffer size (8 × 256) |

### Write Operation (Worker Thread)

```typescript
export const writeSlot = (
  sab: SharedArrayBuffer,
  slotId: number,
  entry: ResizeObserverEntry,
): void => {
  const view = new Float16Array(sab, slotId * SLOT_BYTES, 4);
  view[0] = entry.contentBoxSize[0]?.inlineSize ?? 0;
  view[1] = entry.contentBoxSize[0]?.blockSize ?? 0;
  view[2] = entry.borderBoxSize[0]?.inlineSize ?? 0;
  view[3] = entry.borderBoxSize[0]?.blockSize ?? 0;
  Atomics.notify(new Int32Array(sab), slotId, 1);
};
```

### Read Operation (Main Thread)

```typescript
export const readSlot = (
  sab: SharedArrayBuffer,
  slotId: number,
): { width, height, borderWidth, borderHeight } => {
  const view = new Float16Array(sab, slotId * SLOT_BYTES, 4);
  return {
    width: view[0] ?? 0,
    height: view[1] ?? 0,
    borderWidth: view[2] ?? 0,
    borderHeight: view[3] ?? 0,
  };
};
```

## Float16Array (ES2026)

Worker mode uses `Float16Array` for compact storage:

| Property | Float16 | Float32 | Float64 |
|----------|---------|---------|---------|
| Bytes per value | 2 | 4 | 8 |
| Precision | ~3 digits | ~7 digits | ~15 digits |
| Range | ±65,504 | ±3.4×10³⁸ | ±1.8×10³⁰⁸ |
| Memory per slot | 8 bytes | 16 bytes | 32 bytes |

Float16 is sufficient for CSS pixel measurements (sub-pixel accuracy up to ~2,048px).

## Required Headers (COOP/COEP)

`SharedArrayBuffer` requires `crossOriginIsolated === true`:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

### Server Examples

**Vite:**
```typescript
export default defineConfig({
  server: {
    headers: {
      'Cross-Origin-Opener-Policy': 'same-origin',
      'Cross-Origin-Embedder-Policy': 'require-corp',
    },
  },
});
```

**Next.js:**
```typescript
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
```

**Nginx:**
```nginx
add_header Cross-Origin-Opener-Policy same-origin;
add_header Cross-Origin-Embedder-Policy require-corp;
```

**Vercel (`vercel.json`):**
```json
{
  "headers": [{
    "source": "/(.*)",
    "headers": [
      { "key": "Cross-Origin-Opener-Policy", "value": "same-origin" },
      { "key": "Cross-Origin-Embedder-Policy", "value": "require-corp" }
    ]
  }]
}
```

## Worker Protocol Messages

```typescript
type WorkerMessage =
  | { op: 'init';      sab: SharedArrayBuffer }   // Main → Worker
  | { op: 'observe';   slotId: number; elementId: string }
  | { op: 'unobserve'; slotId: number }
  | { op: 'terminate' }
  | { op: 'ready' }                                // Worker → Main
  | { op: 'error';     message: string }
```

## Slot Allocation

Slots are tracked via a bitmap (`Int32Array`):

```
allocateSlot(bitmap): Scans for first 0 → sets to 1 → returns index
releaseSlot(bitmap, id): Sets bitmap[id] to 0
```

## Worker Lifecycle

```
1. First useResizeObserverWorker mounts
   → ensureWorker() called
   → SharedArrayBuffer allocated
   → Worker spawned
   → Worker sends { op: 'ready' }

2. Elements observe/unobserve
   → Slots allocated/released
   → Worker notified via postMessage

3. Last hook unmounts
   → activeObserverCount reaches 0
   → terminateWorkerIfIdle()
   → Worker terminated
   → SharedArrayBuffer released

4. If a new hook mounts later
   → Fresh worker spawned (lazy init)
```

## Error Recovery

If the Worker crashes:

```
1. Worker 'error' event fires
2. sharedWorker set to null
3. initPromise reset
4. workerReady set to false
5. Next observe() call → fresh ensureWorker()
6. New Worker + new SAB allocated
7. Observations resume seamlessly
```

## Performance Comparison

| Metric | Main Thread | Worker Mode |
|--------|------------|-------------|
| Measurement latency | < 1ms | 16-33ms (1-2 frames) |
| Main thread work per resize | ~0.05ms | ~0.01ms (SAB read) |
| Memory per element | ~96B | ~104B + 8B SAB slot |
| Maximum elements | Unlimited | 256 (configurable) |
| Jank during heavy resize | Possible | **Eliminated** |

## Source Code

📄 [`src/worker/hook.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/worker/hook.ts)
📄 [`src/worker/protocol.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/worker/protocol.ts)
