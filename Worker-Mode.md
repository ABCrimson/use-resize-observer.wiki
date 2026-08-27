# Worker Mode

> **Main-thread observation** with `SharedArrayBuffer` for zero-copy data sharing with compute workers (WebGL, WASM)

```typescript
import { useResizeObserverWorker } from '@crimson_dev/use-resize-observer/worker';
```

---

## When to Use

Worker mode is beneficial when you need to share live element dimensions with compute workers:

| Scenario | Recommendation |
|----------|---------------|
| Standard resize observation | Use main-thread hook |
| Sharing dimensions with WebGL worker | **Worker mode** |
| Sharing dimensions with WASM compute | **Worker mode** |
| Zero-copy cross-thread data sharing | **Worker mode** |
| Canvas rendering synced to element size | **Worker mode** |

## Architecture

`ResizeObserver` is a DOM API and can only run on the main thread. Worker mode runs a main-thread `ResizeObserver` that writes measurements directly to a `SharedArrayBuffer` via `Float16Array` + `Atomics`. Compute workers can read the SAB for zero-copy access to live element dimensions.

```
+----------------------------------+
|           Main Thread            |
|                                  |
|  useResizeObserverWorker()       |
|        |                         |
|        v                         |
|  ensureSharedState()             |
|        |                         |
|   +----v----------------+        |
|   |  ResizeObserver      |       |
|   |  (main thread)       |       |
|   +----+-----------------+       |
|        | writeSlot()             |
|   +----v----------------+        |
|   |  SharedArrayBuffer  |<-------|
|   |  Float16Array view  |        |
|   +----+-----------------+       |
|        | rAF poll loop           |
|        v                         |
|  readSlot() -> setState()        |
+----------------------------------+
        ^ (optional) compute
        | workers read SAB
+-------+--------------------------+
|     Compute Workers (optional)   |
|                                  |
|  readSlot() -> WebGL / WASM      |
|  Zero-copy access to dimensions  |
+----------------------------------+
```

## SharedArrayBuffer Protocol

### Memory Layout (v0.5.0)

The SAB uses a two-region layout to prevent dirty flag / data collisions:

```
SharedArrayBuffer (3,072 bytes total)

Region 1: Dirty Flags (bytes 0-1023)
  Int32Array view - 256 x 4 bytes
  Each slot: 0 = clean, 1 = dirty (new data written)

Region 2: Data Slots (bytes 1024-3071)
  Float16Array view - 256 x 8 bytes
  Each slot: [inlineSize, blockSize, borderInline, borderBlock]
```

### Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `SLOT_BYTES` | 8 | Bytes per data slot |
| `MAX_ELEMENTS` | 256 | Maximum simultaneous observations |
| `DIRTY_REGION_BYTES` | 1,024 | Dirty flag region (256 x 4) |
| `DATA_OFFSET` | 1,024 | Start of data region |
| `SAB_SIZE` | 3,072 | Total buffer size |

### Write Operation (Main Thread Observer)

```typescript
export const writeSlot = (
  sab: SharedArrayBuffer,
  slotId: number,
  entry: ResizeObserverEntry,
): void => {
  const view = new Float16Array(sab, DATA_OFFSET + slotId * SLOT_BYTES, 4);
  view[0] = entry.contentBoxSize[0]?.inlineSize ?? 0;
  view[1] = entry.contentBoxSize[0]?.blockSize ?? 0;
  view[2] = entry.borderBoxSize[0]?.inlineSize ?? 0;
  view[3] = entry.borderBoxSize[0]?.blockSize ?? 0;
  const int32View = new Int32Array(sab);
  Atomics.store(int32View, slotId, 1);
  Atomics.notify(int32View, slotId, 1);
};
```

### Read Operation (Poll Loop / Compute Workers)

```typescript
export const readSlot = (
  sab: SharedArrayBuffer,
  slotId: number,
): { width, height, borderWidth, borderHeight } => {
  const int32View = new Int32Array(sab);
  Atomics.store(int32View, slotId, 0);
  const view = new Float16Array(sab, DATA_OFFSET + slotId * SLOT_BYTES, 4);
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
| Range | +/-65,504 | +/-3.4e38 | +/-1.8e308 |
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

## Slot Allocation

Slots are tracked via a bitmap (`Int32Array`):

```
allocateSlot(bitmap): Uses indexOf(0) to find first free slot -> sets to 1 -> returns index
releaseSlot(bitmap, id): Sets bitmap[id] to 0
```

## Hook Lifecycle

```
1. First useResizeObserverWorker mounts
   -> ensureSharedState() called
   -> SharedArrayBuffer allocated (3,072 bytes)
   -> Main-thread ResizeObserver created
   -> Slot allocated from bitmap

2. Elements observe/unobserve
   -> Slots allocated/released via bitmap
   -> ResizeObserver.observe/unobserve on main thread
   -> Observer callback writes to SAB via writeSlot()

3. Per-hook rAF poll loop
   -> Reads dirty flag (Int32Array)
   -> If dirty: readSlot() -> setState()
   -> Skips unchanged frames entirely

4. Last hook unmounts
   -> activeObserverCount reaches 0
   -> cleanupIfIdle()
   -> ResizeObserver disconnected
   -> SharedArrayBuffer released

5. If a new hook mounts later
   -> Fresh SAB + observer created (lazy init)
```

## Error Recovery

If the SAB initialization fails:

```
1. ensureSharedState() throws (e.g., crossOriginIsolated is false)
2. Error logged to console
3. Hook returns undefined dimensions
4. No SAB or observer allocated
```

## Performance Comparison

| Metric | Main Thread Hook | Worker Mode (SAB) |
|--------|-----------------|-------------------|
| Measurement latency | < 1ms | < 1ms (same thread) |
| Main thread work per resize | ~0.05ms | ~0.01ms (SAB read) |
| Memory per element | ~96B | ~104B + 8B SAB slot |
| Maximum elements | Unlimited | 256 (`MAX_ELEMENTS`) |
| Cross-thread sharing | Not possible | **Zero-copy via SAB** |

## Source Code

- [`src/worker/hook.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/worker/hook.ts)
- [`src/worker/protocol.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/worker/protocol.ts)
