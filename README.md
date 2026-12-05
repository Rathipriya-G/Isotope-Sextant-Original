# G0743: Isotope Sextant

A two-sector, single-screen 2D alignment horror game built with HTML5 Canvas, CSS and vanilla JavaScript.

## Play
Open [the GitHub Pages game](https://rathipriya-g.github.io/Isotope-Sextant-Original/) after Pages is enabled for the `main` branch (root).

## Objective
Align your sextant bearing with the horizon mirror to reveal a safe lane, then reach the exit before the containment rig fails.

## Controls
- **WASD / Arrow keys:** move
- **Mouse:** aim sextant
- **Q / E:** rotate bearing
- **Space:** high-speed dash (drains both battery cells)
- **Escape:** pause

## Sectors
1. **Training Ring:** one mirror, slower shoals and forgiving timing.
2. **Split Horizon:** faster moving shoals, denser decay trails, reduced battery margin and tighter alignment timing.

## Run locally
No build step or dependencies are required. Open `index.html` in a modern browser or serve this folder with a static HTTP server.

## Project structure
- `index.html` — game shell and HUD
- `style.css` — responsive containment-console interface
- `game.js` — Canvas rendering, input, collision, batteries, alignment and level state
- `docs/` — design and QA notes

## License
MIT. See [LICENSE](LICENSE).