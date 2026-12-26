# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Tetris in vanilla JavaScript with HTML5 Canvas and CSS. No dependencies, `package.json`, bundler or transpiler; keep it that way unless asked. The README and in-game messages are in Spanish (HUD labels such as `SCORE` and `NEXT` are in English).

## Commands

There is no build step, linter or test suite. Verify changes by playing the game in a browser.

```bash
start index.html              # open directly (Windows)
python -m http.server 8000    # or serve at http://localhost:8000
node --check game.js          # syntax check only, if Node is installed
```

## Architecture

`game.js` is loaded as a classic script at the end of `<body>` and calls `init()` on load. It looks up DOM elements by id from `index.html`, and all game state is in module-level `let` variables that `init()` resets (it is also the restart handler).

- **Color index is the piece identity.** A piece type (1–7) is used as the index into `PIECES` and `COLORS`, and as the non-zero cell values inside each shape matrix and `board`. Adding or reordering pieces means updating all of these, plus the hardcoded `7` in `randomPiece()`.
- **Two paths move the piece:** the `requestAnimationFrame` loop (gravity) and the `keydown` handler. Both end in `lockPiece()` → `merge()` → `clearLines()` → `spawn()`, and `spawn()` calls `endGame()` when the new piece collides.
- **Rendering is split.** `draw()` repaints the board every frame, `drawNext()` runs only from `spawn()`, and the HUD changes only when `updateHUD()` is called.
- **Sizes are duplicated.** `COLS × BLOCK` and `ROWS × BLOCK` must match the `width`/`height` of `<canvas id="board">`. The preview canvas assumes a 4×4 grid of 30px cells, independent of `BLOCK`.
- **Speed formula** lives in `clearLines()`; the initial `dropInterval` is set in `init()`.
