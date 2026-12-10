# AGENTS.md

## Project

- Vanilla JS + HTML + CSS Pac-Man. No build, no dependencies, no tests, no `package.json`.
- Run it by opening `src/index.html` directly in the browser; no server required.
- The repo's purpose is to learn Spec-Driven Development: features are designed as specs before coding.

## Spec-Driven workflow (SDD)

- Skills installed in `.agents/skills/` (`spec`, `spec-impl`), versioned by `skills-lock.json` (from `Klerith/fernando-skills`; don't edit them by hand).
- Flow: `/spec <description>` → creates `specs/NN-slug.md` in `Draft` state → the human moves it to `Approved` → `/spec-impl NN-slug` implements step by step on branch `spec-NN-slug`.
- Workflow config lives in `specs/.spec-config.yml` (`AutoCreateBranch`, `AutoCommitSteps`); don't overwrite it if it exists.
- Never mark a spec as `Approved` on your own; that's the human's decision.
- Don't implement anything outside the active spec's scope: note it for a future spec.

## Architecture and conventions

- Classic (non-module) scripts sharing globals via `window`, loaded in a fixed order in `src/index.html`: `maze.js` → `game.js` → `render.js` → `main.js`. If you move or rename one, update the order and the globals it consumes.
- `main.js` is the real entrypoint (loop, keyboard, overlay). `game.js` holds state and rules; `render.js` only draws from `game.grid`; `maze.js` is data.
- `MAZE` is immutable and measures 28×31. `createGame()` copies the matrix per game; never mutate `MAZE` directly.
- Tiles: `1` wall, `2` dot, `0` walkable empty, `3` door (blocks Pac-Man, not ghosts).
- Cell coordinates `(x,y)`, origin top-left. Actor positions are **floats in cell units**, not pixels.
- Rendering uses `TILE = 20`: the canvas must be 28×20 = 560 × 31×20 = 620, and `#game-wrap` in `style.css` must match. Keep all three in sync.
- Movement: actors only turn or decide when aligned to a cell center. Speeds (1/8 and 1/10 cell/frame) are chosen to align every 8/10 frames; changing them can break `aligned()`, snapping, and Pac-Man's buffered turn.
- Tunnel on row 14 (`TUNNEL_ROW`); `canMove` and `wrapTunnel` depend on that constant.
- When editing `MAZE_STR`: each string must be exactly 28 characters and there must be 31 rows.

## Verification

- No lint, tests, or typecheck. Verify by opening `src/index.html` and playing: arrows move Pac-Man, each dot scores 10, a collision costs a life, the tunnel connects both sides, and the win/lose overlays restart the game.
- The browser console must stay error-free.
- Before finishing a feature, also confirm it shows up on screen; the JS not throwing is not enough.
