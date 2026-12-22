# PROJECT: UNKNOWN

An atmospheric 3D browser-game prototype. You are stranded on a mysterious night-lit island with an ancient, sealed portal. Recover three glowing crystal fragments to awaken the portal and escape.

Built as a single self-contained `index.html` using Three.js loaded from a free jsDelivr CDN via an import map — no build step, no paid services, and no external asset files. Tuned for Safari on iPhone as well as desktop browsers.

## Overview

- A mysterious island surrounded by an animated ocean, with a sandy beach ring and a grassy plateau.
- Lush procedural vegetation: pine trees, bushes, grass tufts, and scattered beach rocks.
- Ancient ruins: a broken pillar circle, fallen stone blocks, and an entrance arch around the portal.
- A sealed portal that stays dark until all three crystal fragments are collected.
- A third-person player avatar (hooded explorer with a lantern) with jump physics and a follow camera.
- Three collectible glowing crystal fragments with halo + point-light glow and bobbing animation.
- A HUD showing the fragment counter (starts at `0 / 3`), objective text, and toast messages.
- Portal activation and a victory state once all three fragments are collected and you step into the portal.
- Generated WebAudio sound effects (no audio files).

## How to Play

1. Explore the island on foot.
2. Collect all **3** glowing crystal fragments — the HUD counter updates as you find them.
3. When you have all three, the **portal activates** and glows.
4. Step into the activated portal to win.

## Controls

### Desktop (keyboard)

| Action | Keys |
| --- | --- |
| Move | `W` `A` `S` `D` or Arrow keys |
| Jump | `Space` |
| Run | Hold `Shift` |

### Mobile / Touch (Safari on iPhone)

| Action | Control |
| --- | --- |
| Move | On-screen virtual joystick (bottom-left) |
| Jump | `JUMP` button (bottom-right) |
| Run | Hold `RUN` button (bottom-right) |

Touch controls appear automatically on touch devices. The layout is fully responsive and handles window resizing and device rotation.

## Tech

- **Three.js** `0.160.0` via jsDelivr CDN, loaded with an ES module import map:
  - `three` -> `https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js`
- Single-file prototype (`index.html`) — no bundler, no server required.
- Responsive renderer with `resize` / `orientationchange` / `visualViewport` handling and capped device pixel ratio for performance on mobile.

## Run Locally

Because the game uses ES modules and an import map, serve the file over HTTP(S) rather than opening it from the filesystem:

```bash
# from the repository root
python3 -m http.server 8000
# then open http://localhost:8000/
```

Or simply view it via GitHub Pages once enabled.

## Status

Playable first 3D prototype. Feel free to extend the island, add more fragments, or refine the portal effects.
