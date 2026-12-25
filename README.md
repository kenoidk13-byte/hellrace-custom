# Hellrace: Survival Racing

Arcade 3D racing and deathmatch through hell with music from five tracks: **01 Bad to the Bone**, **02 Paranoid**, **03 Highway Star**, **04 Peter Gunn**, **05 Born to Be Wild** — a random one is chosen for each race (never the same track twice in a row).

## How to play

Open `index.html` in your browser (double-click) — everything is bundled locally, no internet required.

Press **START**, choose a car, then pick a mode:
- **5-Lap Race** — choose one of three random tracks and race five laps.
- **Circular Arena — Last Car Standing** — a circular ring arena (bone-curbed walls, central lava pit) with no repairs or respawns. Every AI hunts the nearest rival, leads its shots and rams at full throttle; rivals have slightly different top speeds so no two survivors can circle forever, and lava heat kicks in after 40 seconds to force a finish. Last car alive wins.

After the **3 → 2 → 1 → GO!** countdown, the music starts and the action begins.

## Controls

| Key | Action |
| --- | --- |
| ↑ / W | Gas |
| ↓ / S | Brake / reverse |
| ← → / A D | Steer |
| Space | Fire |
| R | Restart (countdown; new random track in race mode) |
| M | Mute / unmute all audio (including music) |
| G | Film grain |
| F | FPS counter |
| Esc | Back to menu |

## Files

- `index.html` — the game, with two selectable modes (5-Lap Race and Circular Arena). A random song is chosen before each match, starts right on "GO!" after the countdown, fades out at the finish, changes on `R`, and obeys `M`. The first three cars use custom GLB models: Muscle Car (first model), Green Racer and Blue Racer; Rammer and Armored Car are procedural. Models load one by one after the menu appears so startup is instant. Cars race at 54.6% scale on a slightly wider road (17 vs 13 units) so all five line up side by side on one starting line; the checkered start/finish band is laid directly on the road cross-section so it stays neat on every random track. When destroyed, a car leaves a charred, burning frame of its own body (with flickering flames and smoke), while its outer panels, hood, roof and wheels work loose over several seconds, tumble with gravity and bounce, then fade.
- `assets/0*.mp3` — the five music tracks (you can replace them with your own MP3s, keeping the file names).
- `assets/car.glb`, `assets/car2.glb`, `assets/car3.glb` — lightweight car models: QEM geometry simplification preserving normals and UVs (433/478/496k → 79/65/65k triangles), quantized attributes, 32-bit indices, textures 4096 → 768/256. For the second and third models only the main (red) body color was changed to green and blue; neutral parts such as glass, tires and chrome are untouched.
- `assets/car-model.js`, `assets/car2-model.js`, `assets/car3-model.js` — the same models in base64 (~2.7–3.4 MB each) for loading directly from disk (`file://`, no server).
- `assets/GLTFLoader.js`, `assets/three.min.js` — local copies of Three.js r128 and its GLTF loader.
- `assets/russo-one-*.woff2` — local Russo One font.
