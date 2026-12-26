# Emberfall Vale

A hand-drawn top-down **open-world adventure** in a single HTML file — no
libraries, no network requests, no image assets. Every tree, roof, wave and
lamp-glow is drawn with canvas code at runtime.

You are the new Keeper of a 5200×3800 vale: Emberfall Castle, Windmill Hill,
the Star Observatory, Sunspire Lighthouse on the coast, the Temple of Tides,
Port Lumen harbour and Ember Village, joined by dirt roads and a stone bridge
over the river.

## How to play

Open `game/index.html` in a desktop browser (or serve the folder), press
**Enter**, and follow the golden route.

| Input | Action |
|---|---|
| WASD / arrows | walk (or drive) |
| Shift | sprint (stamina) |
| E | talk to NPCs · enter / leave the steam buggy |
| Space / J | sword swing (slimes drop gold) |
| M | full map of the vale |
| Mouse click | walk to a point |
| P / Esc | pause |

## What's in the world

- **Quest chain** — six linked quests with a dotted golden route, an
  objective beacon, off-screen arrow and distance readout in the tracker.
- **Steam buggy** — parked in Ember Village; drive it across the bridge and
  the whole vale, trailing steam.
- **Living world** — eight named NPCs who wander and talk, hopping slimes,
  birds, chimney smoke, animated river and sea, swaying trees and grass.
- **Day/night + weather** — dawn, dusk, starry nights with lit windows and
  lamps, the lighthouse beam sweeping the coast, and rain fronts that drift
  through.
- **Collectibles & growth** — 30 star shards, gold, XP and levels, hearts,
  landmark discovery banners.
- **Maps** — a live minimap (landmarks, route, hero) and a full-screen map.

## Layout

- `game/index.html` — the entire game (static, offline).
- `main.ts` — hands the entry in: copies `game/` and `screenshots/` to the
  output folder and writes `dossier.json` with the vendored library.
- `vendor/makefun-game.ts` — the make.fun game library, copied byte-for-byte
  from the competition kit.
- `screenshots/` — four real renders (`?shot=1` … `?shot=4` stage them).
- `shots.json` — the screenshot staging queries.
