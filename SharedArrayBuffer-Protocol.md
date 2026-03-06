# SharedArrayBuffer Protocol

> **Binary protocol** — the wire format for zero-copy measurement sharing

---

## Overview

Worker mode uses a `SharedArrayBuffer` as a zero-copy data channel. The main-thread `ResizeObserver` writes measurements directly to the SAB, and any thread (main or compute workers) can read them without serialization.

## Buffer Layout (v0.5.0)

The SAB uses a two-region layout to prevent dirty flag / data collisions:

```
SharedArrayBuffer (3,072 bytes total)

Region 1: Dirty Flags (bytes 0-1023)
  Int32Array view - 1 flag per slot (4 bytes each)
  256 slots x 4 bytes = 1,024 bytes
  Values: 0 = clean, 1 = dirty (new data written)

Region 2: Data Slots (bytes 1024-3071)
  Float16Array view - 4 values per slot (8 bytes each)
  256 slots x 8 bytes = 2,048 bytes

Slot N dirty flag: Int32Array offset N (byte N*4)
Slot N data:       Float16Array at byte DATA_OFFSET + N*8
```

## Slot Structure

Each data slot stores 4 `Float16` values (2 bytes each = 8 bytes total):

| Offset | Type | Field | Source |
|--------|------|-------|--------|
| 0 | Float16 | `inlineSize` | `contentBoxSize[0].inlineSize` |
| 2 | Float16 | `blockSize` | `contentBoxSize[0].blockSize` |
| 4 | Float16 | `borderInlineSize` | `borderBoxSize[0].inlineSize` |
| 6 | Float16 | `borderBlockSize` | `borderBoxSize[0].blockSize` |

## Constants

```typescript
export const SLOT_BYTES = 8;                    // 4 x Float16 (2 bytes each)
export const MAX_ELEMENTS = 256;                // Max simultaneous observations
export const DIRTY_REGION_BYTES = 1024;         // MAX_ELEMENTS x 4 (Int32)
export const DATA_OFFSET = 1024;                // Start of data region
export const SAB_SIZE = 3072;                   // DATA_OFFSET + SLOT_BYTES x MAX_ELEMENTS
```

## Write Path (Main Thread Observer -> SAB)

```typescript
export const writeSlot = (
  sab: SharedArrayBuffer,
  slotId: number,
  entry: ResizeObserverEntry,
): void => {
  // Write data to the data region (offset by DATA_OFFSET)
  const view = new Float16Array(sab, DATA_OFFSET + slotId * SLOT_BYTES, 4);
  view[0] = entry.contentBoxSize[0]?.inlineSize ?? 0;
  view[1] = entry.contentBoxSize[0]?.blockSize ?? 0;
  view[2] = entry.borderBoxSize[0]?.inlineSize ?? 0;
  view[3] = entry.borderBoxSize[0]?.blockSize ?? 0;

  // Set dirty flag in the flags region
  const int32View = new Int32Array(sab);
  Atomics.store(int32View, slotId, 1);
};
```

## Read Path (Any Thread <- SAB)

```typescript
export const readSlot = (
  sab: SharedArrayBuffer,
  slotId: number,
): { width, height, borderWidth, borderHeight } => {
  // Clear dirty flag
  const int32View = new Int32Array(sab);
  Atomics.store(int32View, slotId, 0);

  // Read data from the data region
  const view = new Float16Array(sab, DATA_OFFSET + slotId * SLOT_BYTES, 4);
  return {
    width: view[0] ?? 0,
    height: view[1] ?? 0,
    borderWidth: view[2] ?? 0,
    borderHeight: view[3] ?? 0,
  };
};
```

## Dirty Flag Protocol

The dirty flag region uses `Int32Array` (separate from `Float16Array` data) to avoid view overlap:

| Value | Meaning |
|-------|---------|
| `0` | Slot has not been updated since last read |
| `1` | Observer wrote new data — consumer should read |

The rAF poll loop checks `Atomics.load(int32View, slotId)` each frame and only calls `readSlot()` + `setState()` when the flag is `1`.

## Slot Allocation

A simple bitmap tracks which slots are in use:

```typescript
const slotBitmap = new Int32Array(MAX_ELEMENTS);  // 0 = free, 1 = allocated

export const allocateSlot = (bitmap: Int32Array): number => {
  const index = bitmap.indexOf(0);
  if (index === -1) return -1;
  bitmap[index] = 1;
  return index;
};

export const releaseSlot = (bitmap: Int32Array, slotId: number): void => {
  if (slotId >= 0 && slotId < MAX_ELEMENTS) {
    bitmap[slotId] = 0;
  }
};
```

## Cross-Thread Signaling

### Dirty Flag + rAF Poll

The main-thread observer sets the dirty flag via `Atomics.store()` after writing data. The hook's rAF poll loop checks the flag each frame — skipping unchanged frames entirely. Compute workers can independently poll at their own cadence.

### rAF Poll Loop

```typescript
const poll = (): void => {
  if (cancelled) return;
  if (Atomics.load(int32View, slotId) === 1) {
    const slot = readSlot(sab, slotId);
    const useBorder = boxRef.current === 'border-box';
    const w = useBorder ? slot.borderWidth : slot.width;
    const h = useBorder ? slot.borderHeight : slot.height;
    setState({ width: w, height: h });
    onResizeRef.current?.({ width: w, height: h });
  }
  rafId = requestAnimationFrame(poll);
};
```

## Source Code

- [`src/worker/protocol.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/worker/protocol.ts)
