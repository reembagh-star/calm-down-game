# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file browser game: **"Calm Down"**, tic-tac-toe (noughts & crosses) styled as an editorial art poster with translucent "glass" pieces. Everything lives in `index.html` — markup, `<style>`, and one `<script>` IIFE. No dependencies, no framework, no build step, no test suite.

## Running / verifying changes

- **Run:** open `index.html` directly in a browser. There is nothing to build or serve.
- **No lint or tests exist.** "Testing" a change means playing through it in a browser: place a mark, let the computer respond, force a win and a draw, hit New round mid–computer-move, reload to confirm scores persist.
- Fonts (Instrument Serif / Instrument Sans) load from Google Fonts, so rendering needs a network connection.

## Published Artifact

This game is also maintained as a Claude Code Artifact at a fixed URL: `https://claude.ai/code/artifact/22efdb36-3e96-4cba-b9a1-9328dc11b11d`. `index.html` in this repo is the source of truth. To update the live Artifact after editing, publish `index.html` **passing that exact URL** (otherwise a new Artifact is created). Keep `<title>` (`Calm Down`) and the favicon stable across republishes.

## Git / GitHub workflow (requested by the user)

- Remote: `origin` → `git@github.com:reembagh-star/calm-down-game.git`, branch `main` (SSH auth; no `gh` CLI on this machine).
- After each change: commit locally with a clean, specific message, then `git push`. `main` on GitHub should always mirror the working version so any commit is a safe revert point.
- `git push` may be blocked by the harness permission classifier. If so, ask the user to allow `Bash(git push:*)` in settings or to run the push themselves — do not work around it.

## Architecture

### JS ↔ CSS contract

The script and stylesheet are coupled through a fixed set of ids/classes/attributes. Changing markup or selectors on either side can silently break the other:

- `#board` is empty in the HTML; `buildCells()` injects nine `<button class="cell" role="gridcell">`. CSS lays them out as a 3×3 grid; `.grid` (a sibling) draws the four hash lines via layered gradients that overshoot the board edge.
- Mode/difficulty selectors are deliberately scoped to `button[data-mode]` / `button[data-diff]`. **Do not broaden them to `[data-mode]`** — `#game` also carries `data-mode` (for the `.card[data-mode="cpu"] .cpu-only` rule that reveals the difficulty toggle). A past bug attached a reset handler to `#game` this way, so every board click reset the game.
- State the script writes for CSS to react to: `#game` `data-mode`; `#board` `data-turn` (`X`/`O`, drives the `--ghost-x` / `--ghost-o` hover-hint background images); `#board` class `is-locked`; `is-active` + `aria-pressed` on the toggle buttons; class `cell--win` on winning cells; class `show` on `#winline`.
- Pieces: `makeMark()` builds `span.mark.mark--x|.mark--o > <svg viewBox="0 0 100 100"> > <line>×2 | <circle>` with `createElementNS` (never `innerHTML`). The **glass look is entirely CSS/SVG**: thick strokes filled by `url(#glass-x)` / `url(#glass-o)` gradients plus `filter: url(#glass-3d)` (an `feSpecularLighting` filter) on `.mark svg`, with layered drop-shadows and a radial contact shadow. Those gradients and the filter are defined in the hidden `<svg class="defs">` near the end of the body. Shape geometry (the `24,24→76,76` lines, `r="28"` circle) is fixed in JS; restyling means editing CSS/defs, not the shapes.
- `animateMark()` draws pieces on with `getTotalLength()` + `stroke-dashoffset`. It sets the final visible state (offset `0`) **synchronously** so an interrupted transition can never leave a piece invisible — preserve that property. `reduceMotion` (a `matchMedia` check) short-circuits it, mirrored by the CSS `@media (prefers-reduced-motion: reduce)` block.
- `drawWinLine()` writes coordinates into `#winline`'s `<line>`; the viewBox is `0 0 300 300` and cell centers are `(col*100+50, row*100+50)`.

### Game logic (`index.html` `<script>`)

- `board`: 9-element array of `null | "X" | "O"`. `current` alternates each move. `place(i, mark)` is the one mutation path — it guards against occupied cells, updates state, runs `evaluate()`, flips `current`, re-renders, then calls `maybeCpu()`.
- `evaluate()` checks the eight `LINES` for a winner; a full board with no winner is a draw.
- **Modes:** `mode` is `"human"` (local two-player) or `"cpu"` (computer plays **O**). `difficulty` is `"friendly"` (≈50% random move, else optimal) or `"ruthless"` (full `minimax`, unbeatable).
- **Computer move:** `maybeCpu()` schedules the O move on a `setTimeout`. It is guarded two ways — `cpuTimer` (cleared in `newRound()`) and `cpuGen` (a counter bumped every round; the timeout callback bails if `cpuGen` changed). Both exist so a pending move from a finished round cannot land on a new board. Keep both when touching this.
- **New round** (`#next` and the mode buttons) always restarts with the player as **X**: they set `startingPlayer = "X"` then call `newRound(true)`. `newRound(first)`'s `first` flag only controls whether `startingPlayer` toggles — nothing currently passes `false`.
- **Scores** persist to `localStorage` under key `nc.scores.v1` as `{x, o, draw}`; all access is wrapped in try/catch. `#reset` zeroes them without touching the board.

### Design intent

Warm ivory ground, thin near-black hash grid, translucent glass X (red) and O (amber) with specular highlights and soft contact shadows, oversized Instrument Serif wordmark, Instrument Sans for labels/buttons. It is a **single committed light theme** (`color-scheme: light`, no dark-mode blocks) — an intentional choice, not an omission. Keep redesigns coherent with this "art poster turned into a game" direction and keep the palette restrained.
