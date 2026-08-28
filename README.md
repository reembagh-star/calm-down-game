# Calm Down

Tic-tac-toe (noughts & crosses), styled as an editorial art poster. Warm ivory
ground, a thin hand-drawn hash grid, and X / O pieces rendered as chunky
translucent "glass" objects with real specular highlights and soft contact
shadows.

The whole thing is one file — `index.html` — with no dependencies, no build
step, and no framework.

## Play

Open `index.html` in any modern browser. That's it.

An internet connection is used only to load the two web fonts (Instrument Serif
and Instrument Sans) from Google Fonts.

## Features

- **Two players** on one screen, or **vs. computer**.
- Computer difficulty: **Friendly** (beatable — plays optimally about half the
  time) or **Ruthless** (full minimax; the best you can do is draw).
- Win and draw detection, with the winning line struck through.
- Score (X / draws / O) persists on your device via `localStorage`.
- Keyboard playable: Tab to a cell, arrow keys to move around the grid,
  Enter/Space to place.
- Honours `prefers-reduced-motion`.
- Responsive, single committed light theme.

## How it's built

- **Vanilla JS** in one `<script>` IIFE — game state is a 9-element array,
  the computer uses `minimax`, and a pending computer move is guarded so it
  can never land on a board from a previous round.
- **The glass pieces are pure CSS/SVG**: thick strokes filled with translucent
  gradients, an SVG `feSpecularLighting` filter for the highlight, and layered
  shadows. No images.
- **The grid** is four hairlines drawn with layered CSS gradients that overshoot
  the board edges — no bounding box.

See [`CLAUDE.md`](CLAUDE.md) for a fuller architecture walkthrough.

## License

No license specified — all rights reserved by the author.
