# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-file vanilla web game: `tictactoe.html`. No build step, no dependencies, no package manager. Open directly in a browser.

```
open tictactoe.html
```

## Architecture

Everything lives in one HTML file — styles in `<style>`, markup in `<body>`, logic in `<script>`.

**Game state** (module-level variables):
- `board` — flat 9-element array (`null | 'X' | 'O'`)
- `current` — whose turn it is (`'X'` or `'O'`)
- `gameOver` — boolean gate that blocks clicks after a result
- `vsComputer` — toggles AI mode; X is always human, O is always AI
- `scores` — `{ X, O, D }` persisted across rounds

**Key functions:**
- `init()` — resets board/state, leaves scores intact
- `checkWinner(b)` — checks all 8 win lines; returns `{ winner, line }` or `{ winner: 'D' }` for draw, or `null`
- `render(idx, player)` — writes symbol into DOM cell and applies CSS class
- `endGame(result)` — marks game over, highlights winning cells, updates scoreboard
- `minimax(b, isMax)` — recursive minimax; O maximises, X minimises; returns numeric score
- `computerMove()` — runs minimax over all empty cells, picks best move, fires after 250 ms delay

**CSS conventions:** dark theme (`#0f0f1a` background), purple (`#a78bfa`) for X, blue (`#60a5fa`) for O, green (`#68d391`) for win highlight. State classes on `.cell`: `taken`, `x`, `o`, `highlight`.
