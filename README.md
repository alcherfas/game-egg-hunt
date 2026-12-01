# Egg Catch

A retro LCD handheld game: four hens lay eggs that roll down ramps, and you swing the wolf's basket to the right corner to catch them.

**Play:** https://alcherfas.github.io/game-egg-hunt/

## Install on your phone

- **iPhone / iPad (Safari):** open the link → Share → **Add to Home Screen**
- **Android (Chrome):** open the link → ⋮ → **Install app** (or **Add to Home screen**)

It opens full screen in landscape and works offline after the first visit.

## Controls

- Tap the four corner buttons ↖ ↙ ↗ ↘
- Keyboard: `Q` `A` `P` `L` or the arrow keys

## Rules

- Each caught egg scores 1 point; the game speeds up as you score
- A dropped egg is a miss — 3 misses and the game is over
- Reaching 200 and 500 points clears your misses

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole game (HTML, CSS, JS in one file) |
| `manifest.webmanifest` | App name, icons, full-screen landscape settings |
| `sw.js` | Service worker that caches the game for offline play |
| `icons/` | Home-screen and app icons |

When you change the game, bump `CACHE` in `sw.js` (e.g. `egg-catch-v2`) so installed copies pick up the update.

## Hosting

Served by GitHub Pages from the `main` branch root (Settings → Pages → Deploy from a branch → `main` / `/ (root)`).
