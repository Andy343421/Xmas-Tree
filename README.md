# Merry Christmas — A Tree of Characters

A single-file interactive holiday greeting built with HTML, CSS, and vanilla JavaScript (`index.html`). The scene renders a layered character Christmas tree, star, trunk, base, falling character snow, ambient background glyphs, and color-coded character bells on a soft paper-toned canvas.

## Features

- **Four Atmosphere Modes**: Switch between **閃耀 (Shine)**, **極光 (Aurora)**, **暖金 (Gold)**, and **雪夜 (Snow)**, each with tailored paper tones, foliage/trunk palettes, ornament/bell colors, and glow intensity.
- **Character-Composed Bells & Click Hook**: Six foreground bells formed from colored characters sway gently and expose a dedicated `handleBellClick(bell)` handler and `findClickedBell(x, y)` hit test for future sound or custom effects.
- **Pointer Dispersion & Spark Bursts**: Moving or dragging the pointer disperses nearby characters within a compact radius and accelerates local glyph cycling; clicking or tapping spawns character sparks (or triggers a bell when clicked directly).
- **Precomputed Glyph Ring & Cached Layers**: Uses a precomputed `glyphRing` lookup table, an offscreen character atlas (`buildAtlas`), cached static background layers (`bgBaseCache`), and a spatial grid (`buildBgGrid`) to keep animation smooth without full-screen redraw overhead.
- **Accessibility & URL Support**: Supports keyboard shortcuts, `?mode=<name>` query parameters, live region status updates (`#status`), and `prefers-reduced-motion`.

## Usage

1. Open `index.html` directly in any modern web browser (no build step or external dependencies required).
2. Optionally launch with a preset mode via URL query string, for example:
   - `?mode=shine`
   - `?mode=aurora`
   - `?mode=gold`
   - `?mode=snow`

## Controls

| Input | Action |
| --- | --- |
| **Pointer Move / Touch Drag** | Disperse nearby characters and boost local glyph rate |
| **Pointer Click / Tap** | Ring a bell if clicked, or burst character sparks |
| **Mode Buttons** | Switch directly to `閃耀`, `極光`, `暖金`, or `雪夜` |
| **`Space` / `M` / `ArrowRight`** | Cycle to the next atmosphere mode |
| **`ArrowLeft`** | Cycle to the previous atmosphere mode |
| **`1` – `4`** | Jump directly to modes 1 through 4 |

## Extending the Code

- **Bell Click Interaction**: Customize `handleBellClick(bell)` inside `index.html` to play Web Audio chimes, trigger combo effects, or update UI state when a bell is clicked.
- **Palettes & Glyphs**: Adjust `MODES` for custom color schemes or edit `GLYPHS` to change the character set used across the tree, background, snow, and bells.
