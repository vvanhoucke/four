# Drop Four

A whimsical, pastel-styled four-in-a-row strategy game built as a single self-contained HTML5 Canvas app with zero external dependencies.

**Play online:** https://vvanhoucke.github.io/four/

## Features

- **Local 2-Player & AI Pals:** Play head-to-head on one device or challenge three built-in AI levels:
  - 🐰 **Easy** — Casual play with basic threat awareness
  - 🦊 **Medium** — Tactical search (depth 4 minimax)
  - 🦄 **Master** — Expert search (depth 7 minimax with alpha-beta pruning)
- **Scoreboard & Trophies:** Track head-to-head win rates and unlock 10 achievement badges.
- **Zero Dependencies:** Pure HTML, CSS, Canvas 2D, and Web Audio API synthesized sound effects.

## Controls

| Input | Action |
| --- | --- |
| `←` / `→` or `A` / `D` or Mouse | Choose column |
| `Space` / `Enter` or Click | Drop disc / Rematch (swaps sides) |
| `R` | New game (player setup) |
| `S` | Scoreboard & Trophies |
| `M` | Mute / Unmute sound |

## Privacy & Local State

All player names, match history, and trophies are stored strictly locally in your browser's `localStorage` (`drop-four-data-v1`). No data is ever sent to a server or shared between browsers.

## Running Locally

Open `index.html` directly in any modern web browser—no build step or server required.

## License

MIT — see [LICENSE](LICENSE).
