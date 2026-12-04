# Repository guidance

## Running and checking changes

This is a vanilla JavaScript, HTML5 Canvas, and CSS game. Preserve its dependency-free, directly runnable setup.

Run commands from the repository root:

```sh
open index.html                 # Open directly on macOS
python3 -m http.server 8000     # Serve at http://localhost:8000
```

Validate gameplay changes in the browser. For a focused check, exercise the affected mechanic: wall-adjacent rotation, consecutive line clears, ghost/hard-drop landing, level progression, pause/resume, or game-over/restart. Controls are Left/Right to move, Up or X to rotate clockwise, Down for soft drop, Space for hard drop, and P to pause/resume.

## Architecture

- `index.html` supplies the board and preview canvases, HUD, controls, and a shared pause/game-over overlay. It loads `game.js` as a classic script after the DOM; the script binds elements and calls `init()` immediately.
- `game.js` owns all mutable game state, mechanics, input handling, and Canvas 2D rendering. There are no modules or separate model/view classes.
- `init()` resets state, seeds the next piece, calls `spawn()`, and schedules `loop()` with `requestAnimationFrame`. The loop accumulates elapsed milliseconds in `dropAccum` and advances gravity at `dropInterval`.
- Both gravity and player drops eventually use `lockPiece()`: `merge()` fixes the active piece into the board, `clearLines()` removes completed rows and adjusts progression, and `spawn()` promotes `next` to `current` and refreshes the preview. A collision on spawn triggers game over.
- `draw()` renders the grid, settled board, ghost, and active piece; `drawNext()` renders the separate preview. HUD text is refreshed explicitly through `updateHUD()`, not by the render loop.
- `style.css` provides the dark arcade layout and overlay visibility. The overlay is positioned relative to `.wrapper`, covering both the board and side panel.

## Cross-file conventions and invariants

- The board is a `ROWS` by `COLS` matrix indexed as `board[y][x]`. Zero means empty; values 1 through 7 index both `PIECES` and `COLORS`. Piece shapes contain these same color indices, not booleans. Keep both lookup tables aligned.
- Pieces have `{ type, shape, x, y }`. `PIECES` holds square templates; `randomPiece()` clones each row so active shapes do not mutate the templates. Rotation returns a new matrix.
- Reuse `collide()` for movement, gravity, rotation, spawning, and landing calculations. It allows occupied cells above the board (`y < 0`) but rejects side/bottom bounds and settled cells. Rotation tries horizontal kicks in the order `[0, -1, 1, -2, 2]`.
- `ghostY()` determines both the ghost position and hard-drop destination. Keep these paths consistent.
- Canvas intrinsic dimensions in `index.html` must match `COLS * BLOCK` by `ROWS * BLOCK` in `game.js` (currently 300 by 600). The preview uses a separate 4-by-4 layout with its own 30-pixel cell size and a 120-by-120 canvas.
- DOM IDs are the interface between HTML and JavaScript. Keep element bindings and CSS selectors in sync when changing markup. Pause/game-over visibility uses the `hidden` class on `#overlay`.
- Animation ownership is shared by `init()`, `loop()`, `togglePause()`, and `endGame()` through `animId`. Preserve cancellation/restart coordination and reset `lastTime` when resuming so paused time does not count toward gravity.
- Line-clear points use `[0, 100, 300, 500, 800]` multiplied by the level before progression. Level is `Math.floor(lines / 10) + 1`; gravity interval is `Math.max(100, 1000 - (level - 1) * 90)` milliseconds. Soft drop awards one point per row; hard drop awards two.
- The document language, README, and action/status copy are Spanish, while arcade labels such as SCORE, NEXT, and GAME OVER are English. Preserve this existing language split.
