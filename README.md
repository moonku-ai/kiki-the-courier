# Kiki the Courier — Meshy Z-Axis Awards (Gaming)

A 3D flying delivery game. You are Kiki, a little robot-bird courier: collect all
8 glowing parcels across the floating islands, dodge the storm clouds, and deliver
everything to the lighthouse before the 90-second timer runs out.

## Run it

```sh
cd ~/workspace/meshy-z-axis/game
python3 -m http.server 8123
# open http://localhost:8123/index.html
```

Needs internet for the three.js CDN (import map). No build step.

## Files

- `index.html` — the whole game (three.js r187, single file).
- `assets/` — Meshy-generated 3D models (see below). Loaded by the GLB loader
  in the `ASSETS` section of index.html; if a file is missing or fails to load,
  the procedural stand-in stays — the game never breaks.
- `cover-16x9.png` — 1280×720 gameplay screenshot for the submission form
  (142 KB, staged with all four Meshy models visible).
- `shots/` — playtest screenshots.
- `test-index.html` + `test-vendor/` — LOCAL TEST ONLY: same game with three.js
  vendored locally (the VM's Chromium cannot reach the CDN through the egress
  proxy). Never submit this copy; the real `index.html` uses the CDN import map.
  Keep the two files in sync — they differ only in the import map.

## Meshy 3D assets (all CC BY 4.0 — attribute Meshy in the entry description)

Generated on meshy.ai (account amsalpranata): reference image (Nano Banana Pro)
→ image-to-3D, Meshy 6 Lite geometry + texture/PBR, ~29 credits per model.

| File | Model | Size | Triangles |
|---|---|---|---|
| `assets/hero.glb` | Kiki, the robot-bird courier (blue/white, big blue eyes, orange beak, brown backpack) | 9.5 MB | 153,658 |
| `assets/parcel.glb` | Glowing golden winged delivery parcel ("DELIVERY") — the collectible | 7.6 MB | 82,466 |
| `assets/lighthouse.glb` | White lighthouse tower on a rocky floating island — the delivery goal | 9.8 MB | 132,652 |
| `assets/storm.glb` | Purple storm cloud with yellow eyes, teeth + lightning bolt — the enemy | 9.3 MB | 169,082 |

Loader notes (verified visually 30 Nov 2026):

- Each GLB is auto-scaled (`fitToSize`) to its procedural stand-in's footprint:
  hero 2.2, parcel 2.4, lighthouse 13, storm 6 units. World bboxes measured
  in-game: parcel 0.8×0.8×1.9 (wings span Z), lighthouse 5.9×13×6.1 (base y=0,
  lamp y≈12, matches the delivery trigger), storm 5.9×6×4.3, hero 2.2×1.9×1.9.
- Hero faces +Z in its file, so `HERO_YAW_FIX = Math.PI` turns it around
  (chase cam shows the backpack, front cam the face — verified in
  `shots/10-hero-chase.jpg`, `11-hero-front.jpg`).
- Parcel clones keep their procedural glow sprite (a soft radial-gradient halo;
  a plain sprite rendered as a hard square, fixed 30 Nov) and spin/bob as before.
- Storm clones spin slowly (`rotation.y += dt * 0.25`) so the face sweeps around
  instead of pointing one fixed direction; the procedural lightning-flicker bolt
  is kept alongside the GLB's own bolt.
- The lighthouse keeps its rotating beacon beams + pulsing lamp on the parent
  group; the GLB island sits on the game's floating island and reads naturally.

## Controls

- WASD / arrow keys: steer (W/S pitch, A/D turn). Shift / Space: boost.
- Esc / P: pause. M: mute. Touch: left virtual stick + BOOST button.
- `?shot=play` in the URL skips the menu straight into gameplay (for screenshots).

## Playtest

`~/workspace/makefun/playtest/kiki-playtest.mjs` (Playwright, headless Chromium):
menu → start → steering → parcel pickup → storm damage → win (delivery) →
restart → lose by hull → lose by timeout → pause/resume → boost → mobile
viewport → cover screenshot. Targeted re-checks live in `kiki-final-check.mjs`
(boost/mobile/cover) and `kiki-assets-check.mjs` (GLB bboxes + close-ups).

Last full run with all four GLBs (30 Nov 2026): **21/21 checks pass, 0 page
errors** — 17/21 directly, the other 4 (steering, timeout-lose ×2, boost) first
failed only because the test used fixed real-time sleeps while SwiftShader runs
at ~0.5–1.5 FPS and the game clamps `dt` to 0.1 s/frame (game time runs slower
than real time there); all four re-verified passing with sim-time-aware waits
(steering 9.0 units, timeout → "OUT OF TIME", boost 1.00 → 0.76). Win verified
(score 2150–2160 incl. delivery bonus), restart from win, lose by hull 0,
pause/resume, mobile auto-start + touch controls all pass.

Note: headless SwiftShader runs at ~0.5–1.5 FPS with ~538k GLB triangles, so
the game runs in slow motion there. On real GPU hardware it is lightweight
(322k tris incl. shadow pass at menu, ~210 draw calls). The game has adaptive
quality: if average FPS drops below 15 it steps pixel ratio down, then disables
shadows — the Meshy models are never removed.
