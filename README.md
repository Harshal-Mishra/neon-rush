# Neon Rush

**A 3D synthwave arcade racer that runs in your browser.** Weave through night traffic on an endless neon highway, scrape past cars for near-miss combos, fire nitro, and survive four zones that get faster and harder.

**▶ Play: https://harshal-mishra.github.io/neon-rush/** (laptop or phone, nothing to install)

![Neon Rush gameplay](screenshots/demo.gif)

## How to play

| | Laptop | Phone |
|---|---|---|
| Steer | ← → or A / D | hold the left or right half of the screen |
| Nitro | Space or ↑ | NITRO button |
| Pause / sound / effects | P / M / E | buttons on the right |

- **Near misses:** pass a car close without touching it. Chain them for a combo (×2, ×3…). Each one fills your nitro.
- **Nitro:** you go faster, the screen warps, and every point counts double.
- **Power-ups:** a **shield** that absorbs one crash (the car you hit gets launched instead), **slow-mo** for 6 seconds, and a **magnet** that pulls in coins.
- **Crash:** the car breaks apart in slow motion and the camera swings around the wreck. Your best score is saved.

## God Mode

Hit **⚡ GOD MODE** on the menu for a no-rules run:
- **You control the speed.** Each tap of ↑ or ↓ changes it by exactly 1 km/h. Hold the key and it keeps going, faster the longer you hold. There's no top speed.
- **Nitro never runs out** (Space).
- **You can't crash.** Any car you hit explodes, with a fireball, a shockwave ring, sparks, and the car shattering into flying pieces. Smashes chain into combos.
- **T** turns traffic on or off (for a pure top-speed run). **E** turns effects on or off (in any mode) if the explosions and blur get to be too much.

## Four zones

The road cycles through four zones every 1.8 km, and the speed keeps climbing (from about 150 to 340 km/h):

1. **Neon City:** towers with lit windows and pink street lights.
2. **Sunset Desert:** a striped synthwave sun, wireframe mountains and neon palms.
3. **Hyper Tunnel:** glowing arches and darkness.
4. **Thunderstorm:** rain, lightning flashes, thunder and a wet road.

Later zones add more traffic, trucks, and cars that signal and switch lanes.

| | |
|---|---|
| ![Menu](screenshots/menu.jpg) | ![Desert](screenshots/desert.jpg) |
| ![Tunnel](screenshots/tunnel.jpg) | ![Storm](screenshots/storm.jpg) |

## How it's made

It's one `index.html` file using three.js for 3D:
- **Everything is generated in code.** The road, grid, sky, sun and mountains are custom shaders; the cars, buildings, palms and arches are built from simple shapes. There are no image or model files.
- **The look:** bloom for the glow, plus a final pass that adds zoom blur and colour fringing during nitro, a slow-mo tint, a vignette and film grain.
- **The music is synthesised live** with the Web Audio API: a 104 BPM synthwave loop (drums, bass, arpeggio with echo), an engine sound whose pitch follows your speed, and sound effects for near misses, coins, crashes and thunder.
- **Traffic is fair:** each row of cars leaves at least two lanes open, and cars brake behind slower ones instead of driving through them.
- **The menu screen plays itself:** an autopilot drives in the background. Add `?auto` to the URL to watch it play a full run.
- **It adapts to slower devices** by lowering the resolution automatically if the frame rate drops.

## Run locally

```
python3 -m http.server
```

Then open http://localhost:8000.

— Harshal Mishra, IIT Delhi
