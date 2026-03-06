# SharedArrayBuffer Protocol

> **Binary protocol** — the wire format between main thread and Worker

---

## Overview

The Worker mode uses a `SharedArrayBuffer` as a zero-copy communication channel between the main thread and the Worker thread. No `postMessage` serialization for measurement data.

## Buffer Layout

```
SharedArrayBuffer (2,048 bytes total)
┌────────────────────────────────────────────────┐
│ Slot 0 (8 bytes)                                │
│ ┌──────┬──────┬──────┬──────┐                  │
│ │ F16  │ F16  │ F16  │ F16  │                  │
│ │inline│block │border│border│                  │
│ │Size  │Size  │Inline│Block │                  │
│ └──────┴──────┴──────┴──────┘                  │
├────────────────────────────────────────────────┤
│ Slot 1 (8 bytes)                                │
│ ┌──────┬──────┬──────┬──────┐                  │
│ │ F16  │ F16  │ F16  │ F16  │                  │
│ └──────┴──────┴──────┴──────┘                  │
├────────────────────────────────────────────────┤
│ ...                                             │
├────────────────────────────────────────────────┤
│ Slot 255 (8 bytes)                              │
│ ┌──────┬──────┬──────┬──────┐                  │
│ │ F16  │ F16  │ F16  │ F16  │                  │
│ └──────┴──────┴──────┴──────┘                  │
└────────────────────────────────────────────────┘
```

## Slot Structure

Each slot stores 4 `Float16` values (2 bytes each = 8 bytes total):

| Offset | Type | Field | Source |
|--------|------|-------|--------|
| 0 | Float16 | `inlineSize` | `contentBoxSize[0].inlineSize` |
| 2 | Float16 | `blockSize` | `contentBoxSize[0].blockSize` |
| 4 | Float16 | `borderInlineSize` | `borderBoxSize[0].inlineSize` |
| 6 | Float16 | `borderBlockSize` | `borderBoxSize[0].blockSize` |

## Constants

```typescript
export const SLOT_BYTES = 8;          // 4 × Float16 (2 bytes each)
export const MAX_ELEMENTS = 256;       // Max simultaneous observations
export const SAB_SIZE = 2048;          // SLOT_BYTES × MAX_ELEMENTS
```

## Write Path (Worker → SAB)

```typescript
export const writeSlot = (
  sab: SharedArrayBuffer,
  slotId: number,
  entry: ResizeObserverEntry,
): void => {
  // Create a Float16Array view into the slot
  const view = new Float16Array(sab, slotId * SLOT_BYTES, 4);

  // Write measurements
  view[0] = entry.contentBoxSize[0]?.inlineSize ?? 0;  // inlineSize
  view[1] = entry.contentBoxSize[0]?.blockSize ?? 0;    // blockSize
  view[2] = entry.borderBoxSize[0]?.inlineSize ?? 0;    // borderInline
  view[3] = entry.borderBoxSize[0]?.blockSize ?? 0;     // borderBlock

  // Signal main thread
  Atomics.notify(new Int32Array(sab), slotId, 1);
};
```

## Read Path (Main Thread ← SAB)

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

## Slot Allocation

A simple bitmap tracks which slots are in use:

```typescript
const slotBitmap = new Int32Array(MAX_ELEMENTS);  // 0 = free, 1 = allocated

export const allocateSlot = (bitmap: Int32Array): number => {
  for (let i = 0; i < MAX_ELEMENTS; i++) {
    if (bitmap[i] === 0) {
      bitmap[i] = 1;
      return i;
    }
  }
  return -1;  // All slots in use
};

export const releaseSlot = (bitmap: Int32Array, slotId: number): void => {
  if (slotId >= 0 && slotId < MAX_ELEMENTS) {
    bitmap[slotId] = 0;
  }
};
```

## Cross-Thread Signaling

### `Atomics.notify()`

After writing to a slot, the Worker calls `Atomics.notify()` to wake the main thread's poll loop. This is more efficient than `postMessage` for high-frequency updates.

### rAF Poll Loop

The main thread uses `requestAnimationFrame` to read slot values:

```typescript
const poll = () => {
  if (cancelled || !sharedSab) return;
  const { width, height } = readSlot(sharedSab, slotId);
  setWidth(width);
  setHeight(height);
  rafId = requestAnimationFrame(poll);
};
```

## Source Code

📄 [`src/worker/protocol.ts`](https://github.com/ABCrimson/use-resize-observer/blob/main/src/worker/protocol.ts)
