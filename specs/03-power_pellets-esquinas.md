# SPEC 03 — Power pellets en las cuatro esquinas

> **Status:** Implemented
> **Depends on:** SPEC 02
> **Date:** 2026-12-15
> **Objective:** Add four power pellets in the maze corners that award +50 points, render larger in a contrasting color, and count toward winning.

## Scope

**In:**

- In `src/js/maze.js`, extend `parseTile` to recognize the power pellet character `'o'` (and optionally `'O'`) as tile value `4`, and update the file comment to document the new tile.
- In `src/js/maze.js`, set exactly four corner walkable cells to power pellets by editing `MAZE_STR`: `(1,1)`, `(26,1)`, `(1,29)`, and `(26,29)` (0-based columns `x`, rows `y`), keeping each row 28 characters and 31 rows total.
- In `src/js/game.js`, count initial food as any tile with value `2` or `4` when computing `dotsRemaining` in `createGame()`.
- In `src/js/game.js`, when Pac-Man eats on an aligned cell: if tile is `2` set to `0`, add `10` to score, decrement `dotsRemaining`; if tile is `4` set to `0`, add `50` to score, decrement `dotsRemaining`. Win condition remains `dotsRemaining <= 0`.
- In `src/js/render.js`, draw power pellets (tile `4`) as larger filled circles in a contrasting color (not yellow) that is easy to spot (for example white `#ffffff`), while normal dots (`2`) keep the existing small dot style.

**Out of scope (for future specs):**

- Frightened ghosts, eating ghosts, ghost point chains, or any powered-timer behavior for Pac-Man.
- Changes to ghost speeds, movement AI, release timing/order, or pen logic beyond existing behavior.
- Sounds, animations beyond the specified pellet rendering, or new HUD elements.
- Changing score values for normal dots, lives, win/lose rules, tunnel behavior, or maze layout outside the four listed corner cells.
- Any mobile/responsive redesign or new levels.

## Data model

This feature reuses the existing runtime model (`game.grid`, `game.pacman`, `game.ghosts`, `game.state`, `game.score`, `game.lives`, `game.dotsRemaining`) and introduces one new tile value.

```js
// src/js/maze.js (parseTile)
function parseTile(ch) {
  if (ch === "#") return 1; // wall
  if (ch === ".") return 2; // dot
  if (ch === "-") return 3; // door (blocks Pac-Man)
  if (ch === "o" || ch === "O") return 4; // power pellet
  return 0; // space = walkable empty
}
```

```text
// src/js/maze.js (MAZE_STR edits, conceptual)
Row 1 (y=1):  "#o............##............o#"  (changes at x=1 and x=26)
Row 29 (y=29):"#o..........................o#" (changes at x=1 and x=26)
```

Conventions:

- Tile values in `game.grid`: `1` wall, `2` dot, `0` walkable empty, `3` door, `4` power pellet.
- `dotsRemaining` counts all tiles equal to `2` or `4` present after initializing the grid for a new game (and after clearing Pac-Man’s start cell as done today).
- Power pellet eat gives `+50`; normal dot eat gives `+10` (unchanged).

## Implementation plan

1. Update `src/js/maze.js`: adjust the top comment to include power pellet (`'o'` → `4`), add the `'o'`/`'O'` branch in `parseTile`, then change `MAZE_STR` row `1` and row `29` so columns `x=1` and `x=26` are `'o'` (all other characters unchanged; keep 28 chars per row, 31 rows). Manual check: open `src/index.html`, confirm no console errors and the board renders.
2. Update `src/js/game.js` in `createGame()`: count food as `v === 2 || v === 4` when computing `dotsRemaining` (replacing the current `v === 2`-only count). In the aligned-cell eating logic, add a branch for `grid[p.y][p.x] === 4`: set to `0`, `score += 50`, `dotsRemaining--` (keep existing behavior for `2` and keep win check `dotsRemaining <= 0`). Manual check: start a game, verify `dotsRemaining` includes 4 more food items than before in practice (total dots + 4 pellets) via play or quick console inspection if desired.
3. Update `src/js/render.js`: in the drawing path for food, draw `grid[y][x] === 4` as a larger filled circle (for example radius larger than the normal dot, e.g. ~6 pixels) using a contrasting color such as `#ffffff` (do not use yellow). Keep drawing `grid[y][x] === 2` with the existing small dot style. Manual check: see four large contrasting pellets in the four corners.
4. Manual verification (end-to-end): play a short run confirming normal dots still give `+10`, power pellets give `+50`, eating all food (dots + pellets) triggers the win overlay, collisions/lives/tunnel/ghost behavior are unchanged, and the browser console stays error-free.

## Acceptance criteria

- [ ] Opening `src/index.html` loads the game without console errors.
- [ ] Exactly four power pellets are visible, one at each of `(1,1)`, `(26,1)`, `(1,29)`, and `(26,29)` in maze coordinates.
- [ ] Power pellets are rendered larger than normal dots and use a contrasting color that is easy to distinguish from normal dots.
- [ ] Eating a normal dot (`2`) increases score by `10` and decreases remaining food count by `1` (same as before).
- [ ] Eating a power pellet (`4`) increases score by `50` and decreases remaining food count by `1`.
- [ ] `dotsRemaining` (food count) includes normal dots and the four power pellets; the win state is reached only after all food is eaten.
- [ ] Pac-Man controls, ghost behavior, tunnel wrapping, lives, collision reset, and Start/GANASTE/PERDISTE overlays behave the same as before this change.

## Decisions

- **Yes:** Use tile character `'o'` (also accept `'O'`) parsed to value `4` in `parseTile`. Reason: clear, minimal change consistent with existing single-character mapping.
- **Yes:** Place the four power pellets at `(1,1)`, `(26,1)`, `(1,29)`, `(26,29)`. Reason: matches the agreed corner walkable cells on this `MAZE_STR`.
- **Yes:** Power pellets award `+50` and count toward `dotsRemaining`/win. Reason: matches the agreed Option A rules.
- **Yes:** Render power pellets as a static larger filled circle in a contrasting color (for example `#ffffff`), not yellow and no pulse animation in this spec. Reason: easy to spot with minimal complexity.
- **No:** Frightened ghosts or Pac-Man power-timer state. Reason: explicitly out of scope for this spec (Option A).
- **No:** Any maze changes outside the four specified cells. Reason: keep scope narrow and verifiable.

## Risks

| Risk                                                                                       | Mitigation                                                                                                                                                            |
| ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dotsRemaining` not updated to include value `4`, causing wrong win timing or wrong totals | Update the initial count and both eat branches in `game.js`; verify by playing until win and by spot-checking behavior after eating pellets.                          |
| Power pellet placed on a non-walkable or unexpected tile by editing `MAZE_STR` incorrectly | Only change the four documented positions in rows `1` and `29`; keep row length and row count unchanged; manually confirm positions in-game.                          |
| Visual choice (color/size) feels unclear in practice                                       | Use a clearly contrasting color (e.g. white) and a noticeably larger radius than normal dots; adjust in a follow-up if needed (out of scope to iterate heavily here). |

## What is not in this spec

- Frightened mode, eating ghosts, powered timers, or related scoring chains.
- Changes to ghost AI, speeds, release schedule, or the pen behavior defined in prior specs.
- Sound effects, extra animations, or HUD redesign.
- Any changes outside `src/js/maze.js`, `src/js/game.js`, and `src/js/render.js` except documentation/comments inside those files as needed.
- Additional maze edits beyond the four corner power pellet cells listed above.

Each of those, if done, should be defined in its own spec.
