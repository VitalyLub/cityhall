# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static single-page web app that lets users design color patterns for the Tel Aviv City Hall building facade. Users paint a 12x20 grid with basic colors and see a live preview of the building photo with those colors overlaid on the window panels. Designed for GitHub Pages hosting (no backend, no build step).

## Architecture

Everything lives in a single `index.html` (inline CSS + JS). The only other asset is the building photo (`Tel_Aviv_City_Hall_-_Lebanon_Flag.jpg`, 3155x2105px).

Key components in the JS:
- **Grid state**: `grid[row][col]` — 12x20 array of hex color strings (or null for off)
- **Canvas preview**: Draws the building photo then overlays colored rectangles using `screen` blend mode (simulates additive light). Grid position on the image is defined by `GRID_BOUNDS` (fraction-based coordinates calibrated from image analysis).
- **URL sharing**: Grid state encoded as a 240-char string (1 char per cell) in the URL hash using `PALETTE[].char` mapping. Decoded on page load via `loadFromHash()`.
- **Pointer events**: Click-and-drag painting using `pointerdown`/`pointermove`/`pointerup` for unified mouse+touch support.

## Development

Open `index.html` directly in a browser — no server or build tools needed:
```
open index.html
```

## Key Constants

- `GRID_BOUNDS` — fractional coordinates mapping the 12x20 grid onto the building facade in the photo. These were calibrated via image analysis scripts. Changing the image requires recalibrating these values.
- `CELL_INSET` — gap between overlay rectangles (simulates structural frames between panels).
- `PALETTE` — the 10 available colors, each with a `char` used for URL encoding.

## Deployment

Push to GitHub and enable GitHub Pages (Settings > Pages > main branch, root directory). No build step required.
