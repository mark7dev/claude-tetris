# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No dependencies, no build, no tests, no linter. README and UI strings are in Spanish.

## Run

Open `index.html` directly, or serve statically: `python3 -m http.server 8000` then visit `http://localhost:8000`.

## Architecture

Three files: `index.html` (canvas `#board` 300x600, HUD, `#next-canvas`, `#overlay`), `style.css`, `game.js` (all logic).

`game.js` details that span the file:

- **Global mutable state** declared on one `let` line (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `animId`, ...), reset in `init()`. Restart button calls `init()`.
- **Board/pieces**: board is `ROWS x COLS` matrix of `0` or color index 1-7. `PIECES` and `COLORS` are indexed by the same 1-7 type id (index 0 is `null`). A new piece type needs entries in both, plus a change to `Math.random()*7` in `randomPiece`.
- **Game loop**: `loop(ts)` via `requestAnimationFrame`. Gravity accumulates `dt` into `dropAccum` vs `dropInterval`. Pause/game over cancel `animId`. Unpause restarts the loop with a fresh `lastTime`.
- **Piece lifecycle**: `lockPiece()` = `merge()` -> `clearLines()` -> `spawn()`. `spawn()` promotes `next`, and calls `endGame()` if the new piece collides.
- **Scoring/speed** lives in `clearLines` (`LINE_SCORES[cleared] * level`, level = `floor(lines/10)+1`, `dropInterval = max(100, 1000-(level-1)*90)`). Soft drop +1/row and hard drop +2/cell are in `softDrop`/`hardDrop`.
- **Rotation**: `rotateCW` returns a new matrix. `tryRotate` tries x-kicks `[0,-1,1,-2,2]` and silently drops the rotation if all collide.
- **Rendering**: `draw()` redraws everything each frame (grid, board, ghost at alpha 0.2 via `ghostY()`, current piece). `drawNext()` only runs on `spawn()`. Block appearance comes from the `SKINS` object (`retro`/`neon`/`pastel`/`pixel`: `colors`, `grid`, `drawBlock`); `drawBlock()` delegates to the active skin inside `save()/restore()` so shadowBlur/alpha never leak. Skin persists in localStorage `tetris-skin`, applied via `applySkin()` (sets `data-skin` on `<html>`; neon forces black canvas bg in CSS). Changing skin calls `draw()` + `drawNext()`.
- **Input**: single `keydown` listener using `e.code`. `P` toggles pause. Other keys are ignored while paused or game over.

DOM element ids in `index.html` are looked up by `game.js` at load. Renaming an id breaks it.
