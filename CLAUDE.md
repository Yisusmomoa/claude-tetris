# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

Vanilla JS + HTML5 Canvas Tetris. No dependencies, `package.json`, build, linter or tests.

- Open directly: `start index.html`
- Or serve: `python -m http.server 8000` / `npx serve .`

Verify changes by playing in the browser.

## Architecture

All logic lives in `game.js`: a classic script (not a module) using global mutable state, which calls `init()` on load. It grabs DOM elements from `index.html` by ID, so IDs must stay in sync between the two.

- **Color index is the piece identity.** `COLORS`, `PIECES` and `randomPiece()` (hardcoded `7`) are aligned by index 1–7. Nonzero cells in shapes and in `board` hold that index; `0` is empty. Adding a piece means updating all three.
- **Piece lifecycle:** `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. A collision at spawn calls `endGame()`. Gravity (`loop`), `softDrop` and `hardDrop` all lock through this path.
- **Rendering:** `loop` (via `requestAnimationFrame`) redraws the whole board every frame. The next-piece preview is redrawn only in `spawn()`, and the HUD only when `updateHUD()` is called.
- **Pause and game over** share the `#overlay` element. Both depend on `animId` to stop and restart the loop.

## Conventions

- User-facing text and `README.md` are in Spanish (the HUD labels are in English).
- Changing `COLS`, `ROWS` or `BLOCK` also requires resizing `<canvas id="board">` in `index.html` (`COLS × BLOCK` by `ROWS × BLOCK`). `drawNext()` has its own cell size and assumes a 4×4 preview grid.
- `README.md` documents controls, scoring, speed formula and tunable constants; update it when changing them.
