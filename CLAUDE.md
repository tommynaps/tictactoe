# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A standalone browser-based Tic-Tac-Toe game. No build step, no dependencies, no server — just open `tictactoe.html` directly in a browser.

## Running the game

Double-click `tictactoe.html`, or serve it locally:

```bash
# Python (if available)
python -m http.server 8080

# Node (if available)
npx serve .
```

## Architecture

Everything lives in a single file: `tictactoe.html`. It is structured in three sections:

- **`<style>`** — all CSS inline; dark theme using a slate/blue palette (`#0f172a` background, `#38bdf8` for X, `#f472b6` for O)
- **`<body>`** — static HTML with 9 `.cell` divs (`data-index` 0–8), a scoreboard, a status line, and two buttons
- **`<script>`** — vanilla JS with no framework

### Game logic (in `<script>`)

| Symbol | Purpose |
|---|---|
| `board` | `Array(9)` of `null \| 'X' \| 'O'` — source of truth for cell state |
| `current` | Whose turn it is (`'X'` or `'O'`) |
| `gameOver` | Guards `handleClick` after a terminal state |
| `scores` | `{ X, O, ties }` — persists across rounds |
| `WINS` | 8 winning index triples, checked after every move |

Key functions:
- `checkWinner()` — iterates `WINS`; returns `{ winner, line }` on win, `{ winner: null }` on draw, or `null` if game continues
- `handleClick(e)` — main game loop: place mark → check result → update DOM or advance turn
- `restart()` — clears board state and DOM classes, keeps `current` player and scores
- `resetAll()` — full reset including scores and `current = 'X'`

## Git workflow

**After completing every task or meaningful change, commit and push to GitHub.** Never leave work uncommitted at the end of a session. This ensures the project history is always recoverable and any change can be reverted.

```bash
git add <files>
git commit -m "Short imperative summary

Optional body explaining why."
git push
```

Commit message rules:
- First line: short imperative phrase (e.g. `Add AI opponent with minimax`, `Fix win detection on diagonal`)
- Keep first line under 72 characters
- Add a blank line + body only when the why isn't obvious from the title

Remote: `https://github.com/tommynaps/tictactoe`
