# PixelReplay — 16×16 Pixel Art Studio with Time-Lapse Replay

**Script Wars 2026 · Task 02 (`pixel-replay`)**  
Pure Vanilla HTML, CSS, and JavaScript implementation of a DOM-grid pixel art studio featuring click-and-drag painting, a branching Undo/Redo stack, and an animated Time-Lapse Replay that redraws your artwork stroke by stroke.

> **Live Demo:** Enable GitHub Pages (`Settings → Pages → Deploy from branch: main / (root)`) for `https://arnav-sys-29.github.io/Pixel-Replay/`, or import this repository into Vercel.

---

## Screenshots

### Studio Canvas (16×16 Grid & Tools)
![PixelReplay Studio Canvas](screenshots/studio-canvas.png)

### Time-Lapse Replay Active (2× Speed, Controls Locked)
![PixelReplay Active Replay](screenshots/replay-active.png)

### Branching Undo / Redo State
![PixelReplay Undo and Redo State](screenshots/undo-redo-state.png)

---

## Features

- **16×16 Interactive DOM Grid**: 256 `div.pixel-cell` elements laid out with CSS Grid (`grid-template-columns: repeat(16, 1fr)`) and subtle checkerboard transparency, driven exclusively by event delegation on `#pixelGrid` (no 256 per-cell listeners).
- **Smooth Click-and-Drag Painting**: Uses Pointer Events (`pointerdown`, `pointermove`, plus `window` `pointerup`/`pointercancel`/`blur`) with `user-select: none` and `touch-action: none`. Touch/pen drags hit-test with `document.elementFromPoint` to bypass implicit pointer capture.
- **Studio Tools & Palette**: 16 curated swatches, native `<input type="color">` picker, **Brush** (`B`), **Eraser** (`E`), and iterative BFS **Fill** / Paint Bucket (`G`), plus gridline toggle and live cell coordinate readout.
- **Branching Undo / Redo Stack**: Groups continuous drag strokes, flood fills, and board clears into atomic actions. Supports `Ctrl+Z` / `Cmd+Z` and `Ctrl+Y` / `Ctrl+Shift+Z`, and automatically clears `redoStack` on any new edit after undoing.
- **Time-Lapse Replay Mode**: Rebuilds the canvas step by step from a blank DOM grid directly from `undoStack`, supporting **1×**, **2×**, and **4×** speeds (adjustable live mid-replay), `Space` / `Esc` stop shortcuts, progress bar, and full mouse + keyboard locking of editing controls while active.
- **Undoable Clear Board & `localStorage` Persistence**: Auto-saves `gridState`, `undoStack`, and `redoStack` under `pixelreplay_studio_v1` with defensive schema validation on load.
- **Export PNG**: Renders the 16×16 artwork cleanly onto a temporary 512×512 canvas (`32px` per pixel) for one-click PNG download.

---

## Data Structures & Architecture

| Variable | Type | Purpose |
|---|---|---|
| `gridState` | `(string \| null)[]` (length `256`) | Canonical color (`#RRGGBB`) or `null` (empty) for each cell at index `row * 16 + col`. |
| `undoStack` | `Action[]` | Chronological stack of committed actions; serves as the **single source of truth** for both Undo and Time-Lapse Replay. |
| `redoStack` | `Action[]` | Actions popped by `undo()`; cleared (`redoStack = []`) whenever `recordAction()` commits a new edit. |
| `currentStrokeMap` | `Map<number, Change>` | Temporary per-drag buffer keyed by cell index so revisiting a cell inside one stroke deduplicates changes and keeps its original `prevColor`. |
| `replayQueue` | `{ index: number, color: string \| null }[]` | Flattened playback queue derived from `undoStack` inside `startReplay()`. |

Each committed **Action** object in `undoStack` / `redoStack` has the shape:

```js
{
  type: 'brush' | 'eraser' | 'fill' | 'clear',
  changes: [
    { index: 0, prevColor: null, nextColor: '#1F4FE0' },
    // ...one entry per unique cell modified in that action
  ]
}
```

---

## `05_README_QUESTIONS.MD` Answers

### Question 01
> *When I drag across 5 cells in one go, what exact data are you pushing to `undoStack`? And if my mouse moves over the same cell twice during that drag, how do you make sure you don't overwrite its original color?*

During a drag across 5 cells, [`paintCellInStroke`](index.html#L975-L995) buffers each cell in `currentStrokeMap` (a `Map` keyed by cell `index`). On pointer release, [`finalizeStroke`](index.html#L997-L1008) calls [`recordAction`](index.html#L937-L942) and pushes **one single action object** onto `undoStack`:

```js
{
  type: 'brush', // or 'eraser'
  changes: [
    { index: 0, prevColor: null, nextColor: '#1F4FE0' },
    { index: 1, prevColor: null, nextColor: '#1F4FE0' },
    { index: 2, prevColor: null, nextColor: '#1F4FE0' },
    { index: 3, prevColor: null, nextColor: '#1F4FE0' },
    { index: 4, prevColor: null, nextColor: '#1F4FE0' }
  ]
}
```

Revisiting a cell twice during the same drag is handled by two layers inside [`paintCellInStroke`](index.html#L975-L995):

1. **Same-color short circuit**: If `gridState[index] === nextColor`, the function returns immediately (no redundant work or entry).
2. **`currentStrokeMap.has(index)` guard**: Even if `paintCellInStroke` updates an already-visited cell, it only inserts `{ index, prevColor: gridState[index], nextColor }` the **first time** that `index` appears in the stroke. On any revisit, it only updates `entry.nextColor`, leaving `entry.prevColor` untouched so `undo()` always restores the cell's true pre-stroke color.

```js
function paintCellInStroke(index) {
  const nextColor = activeTool === 'eraser' ? null : activeColor;
  if (gridState[index] === nextColor) {
    return;
  }

  // Preserve original prevColor if pointer revisits the same cell in one drag
  if (!currentStrokeMap.has(index)) {
    currentStrokeMap.set(index, {
      index,
      prevColor: gridState[index],
      nextColor
    });
  } else {
    const entry = currentStrokeMap.get(index);
    entry.nextColor = nextColor;
  }

  gridState[index] = nextColor;
  renderCell(index, nextColor);
}
```

### Question 02
> *For the replay feature, are you reading from `undoStack` or a separate log? Show me what happens in your code if I change the speed or hit Clear Board while a replay is running.*

Replay reads **directly from `undoStack`** — there is no separate log. In [`startReplay`](index.html#L1145-L1173), it flattens `undoStack[i].changes` in chronological order into `replayQueue`, then clears only the visual DOM cells (`renderCell(i, null)`) while keeping `gridState` and `undoStack` completely intact.

**Changing speed during a running replay** ([`setReplaySpeed`](index.html#L1220-L1226) + [`scheduleNextReplayStep`](index.html#L1175-L1178)):
- `setReplaySpeed(speed)` updates `replaySpeed` (`1`, `2`, or `4`) and refreshes `aria-checked` on the speed segmented buttons.
- Because each step is scheduled dynamically via `window.setTimeout` inside `scheduleNextReplayStep()` (not a fixed `setInterval`), the very next step immediately uses `Math.max(8, Math.round(BASE_REPLAY_MS / replaySpeed))` (`48ms` at 1×, `24ms` at 2×, `12ms` at 4×).

```js
function scheduleNextReplayStep() {
  const delay = Math.max(8, Math.round(BASE_REPLAY_MS / replaySpeed));
  replayTimerId = window.setTimeout(runReplayStep, delay);
}

function setReplaySpeed(speed) {
  replaySpeed = speed;
  dom.speedButtons.forEach((btn) => {
    btn.setAttribute('aria-checked', String(Number(btn.dataset.speed) === speed));
  });
}
```

**Hitting Clear Board while a replay is running** ([`handleClearBoard`](index.html#L1231-L1256) + [`stopReplay`](index.html#L1203-L1218)):
- `handleClearBoard()` checks `if (isReplaying)` and calls `stopReplay({ restoreBoard: false })`, which cancels the pending `replayTimerId` via `window.clearTimeout`, resets `isReplaying = false`, clears `replayQueue` and `replayIndex`, and unlocks controls without flashing the old board back onto the screen.
- Because `gridState` was never wiped during replay, `handleClearBoard()` still knows every cell that was painted, collects them into `changes`, clears both `gridState` and the DOM, and pushes an undoable `{ type: 'clear', changes }` action to `undoStack` — so pressing `Undo` right after restores the entire artwork!

```js
function handleClearBoard() {
  if (isDrawing) finalizeStroke();
  if (isReplaying) {
    stopReplay({ restoreBoard: false });
  }

  const changes = [];
  for (let i = 0; i < CELL_COUNT; i++) {
    if (gridState[i] !== null) {
      changes.push({
        index: i,
        prevColor: gridState[i],
        nextColor: null
      });
      gridState[i] = null;
      renderCell(i, null);
    }
  }

  if (changes.length > 0) {
    recordAction({ type: 'clear', changes });
  } else {
    renderFullGrid();
    updateUI();
  }
}
```

---

## `USER_STORIES.CHK` Status

- [x] Render a 16×16 interactive pixel grid using CSS Grid and Vanilla JS event delegation.
- [x] Support both click and click-and-drag painting smoothly, stopping cleanly if the pointer is released outside the grid (plus touch/pen `elementFromPoint` and `blur`/`buttons === 0` guards).
- [x] Provide a color palette, custom `<input type="color">` picker, and an Eraser tool.
- [x] Implement working Undo and Redo buttons (plus `Ctrl+Z` / `Ctrl+Y` / `Cmd+Shift+Z` shortcuts).
- [x] Clear the Redo stack automatically whenever the user paints a new pixel after undoing.
- [x] Record every paint action in order and implement a Replay button that animates the artwork from a blank grid.
- [x] Support at least 2 replay speeds (`1x`, `2x`, and `4x`) and prevent editing (mouse and keyboard) while replay is active.
- [x] Persist the current artwork and history in `localStorage` across page reloads and include a Clear Board button.
- [x] *(Optional)* Paint Bucket (Flood Fill) tool **and** Export to PNG button included.
- [x] Valid HTML, CSS, and JS with zero console errors.
- [x] Documented Undo/Redo and Replay data structures, `05_README_QUESTIONS.MD` answers, and screenshots (add your live URL after enabling GitHub Pages or Vercel).

---

## Running Locally

Open `index.html` directly in any modern browser — no build step, bundler, or external JavaScript dependencies required.
