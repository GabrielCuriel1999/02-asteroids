# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

No build step, linter, tests, `package.json` or dependencies. Open `index.html` directly in a browser, or serve it:

```bash
npx serve .   # http://localhost:3000
```

Verify changes by playing the game in the browser.

## Architecture

An Asteroids game on an 800×600 HTML5 canvas. All logic is in `game.js`, loaded by `index.html` as a classic script (not a module).

- **Loop:** `loop` → `update(dt)` → `draw()` via `requestAnimationFrame`. `dt` is in seconds, capped at 0.05. Movement and timers scale by `dt`; ship drag (`DRAG`) is applied per frame, so it depends on frame rate.
- **State machine:** `state` is `'playing' | 'dead' | 'gameover'`, and `update` returns early for the last two. Each branch updates only some entities (`dead` moves particles and asteroids, `gameover` only particles), so a new entity type must be added to each branch where it should keep moving, as well as to `draw`, `initGame` and `nextLevel`.
- **Entities:** `Bullet`, `Asteroid`, `Ship` and `Particle` each have `update(dt)` and `draw()`. They are removed by setting `dead = true` and filtering the array. Asteroid fragments are collected in `newAsteroids` and appended after the collision pass, so they cannot be hit in the frame they spawn.
- **Space is toroidal:** positions go through `wrap()` (particles excepted). Collision uses plain `dist()`, so it does not detect hits across an edge.
- **Asteroid sizes:** 1–3, indexing the parallel arrays `RADII`, `SPEEDS` and `POINTS` (index 0 is unused).
- **Input:** `keys` holds held keys (movement); `pressed(code)` consumes a single press (shoot, restart). A new key that scrolls the page also needs adding to the `preventDefault` list.

## Conventions

Code comments, on-screen text and the README are in Spanish.

The README mentions power-ups and a "shooting star" asteroid type; neither exists in `game.js`.
