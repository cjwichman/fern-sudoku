# Fern Sudoku

Ad-free sudoku in soft greens. Single file (`index.html`), no build step, no dependencies.

## Game

- Styles: Classic 9x9, Jigsaw (irregular regions), Diagonal (both diagonals are units), Mini 6x6.
- Difficulty is set by `CLUE_SHARE` (share of cells left as givens). Easy and Medium are dug only while the grid stays solvable by naked and hidden singles. Hard is dug to a unique solution with no logic restriction.
- Every variant is a list of units (rows, columns, regions, optional diagonals). One solver and one generator handle all of them.
- Jigsaw regions start as 3x3 boxes and trade border cells between adjacent regions, keeping each region connected.
- Three mistakes opens a prompt to continue or start over. The game does not end.
- Hints are unlimited and are counted on the leaderboard entry.

## Storage (localStorage)

- `fern-sudoku-v1`: game in progress.
- `fern-sudoku-prefs`: last selected style and difficulty.
- `fern-sudoku-best`: top 10 times per style and difficulty, with mistakes, hints, and date.

## Departures from the retro-space suite

- System rounded font, not Chewy.
- No sound.

## Icons

`icon.svg` is the source. `icon-32.png`, `icon-192.png`, `apple-touch-icon.png` (180 px), and `favicon.ico` are rendered from it.
