# LOONAR LANDER 1979

A faithful-in-spirit clone of Atari's 1979 arcade classic **Lunar Lander** — pure black & white
vector graphics, a hand-made stroke font, fully generative audio, and 15 levels of
mountain-climbing, canyon-diving landing challenges. Everything lives in a single
self-contained `index.html` with zero dependencies and zero build steps.

**▶ Play here: <http://enzocage.de/code/loonar_lander>**

| Title screen | Gameplay (precision zoom) | Game over |
|---|---|---|
| ![Title screen](screenshots/title.png) | ![Gameplay](screenshots/gameplay.png) | ![Game over](screenshots/gameover.png) |

---

## Features

### 1979 vector aesthetic
- **Black & white only.** Every visual is a white stroke or a white circle on black —
  no sprites, no textures, no color.
- **Original vector stroke font.** All 26 letters, digits and punctuation are hand-defined
  polyline glyphs, rendered with the canvas stroke API. Every piece of text in the game
  (title, HUD, overlays, pad multipliers) uses it.
- **Phosphor glow.** Key elements get a subtle white shadow-blur, evoking the original
  vector monitor.
- **Rotating 3D wireframe cube** on the game-over screen — classic rotation matrices with
  perspective projection; far edges are drawn dimmer for depth.

### Terrain & level design
- **15 levels of progressing difficulty.** Gravity rises from 14 to 40 px/s², starting fuel
  drops from 1000 to 450, landing pads get fewer and narrower (down to a single tiny ×4 pad),
  landing-speed and angle tolerances tighten, and horizontal **wind** appears from level 6.
- **Seeded terrain generation.** Each level's moonscape is generated from a fixed seed —
  layered ridge noise (broad mountain range + secondary ridges + jitter) that always produces
  the same map for the same level.
- **Real mountains.** Peaks reach over half the screen height with 35–50 % vertical relief.
  Landing pads sit on high plateaus or deep in canyons.
- **Sideways gameplay.** The lander always spawns at the point farthest from every landing
  pad (on the wrapping world), so every level forces a lateral flight over the mountain
  range — hovering straight down is never enough.
- **Precision zoom camera.** Below ~280 px altitude the camera smoothly zooms (up to 2.4×,
  smoothstep-eased) onto the lander, just like the original arcade machine. The HUD stays
  in fixed screen space.

### Difficulty & scoring
- **Selectable difficulty on the title screen** — LOW / MID / HIGH.
  Fuel scales with the choice: LOW = 160 %, MID = 100 %, HIGH = 65 %.
- **Pad multipliers.** Narrow pads pay ×2 / ×3 / ×4; landing score is `250 × multiplier`
  plus a bonus of half your remaining fuel.
- **3 ships** per game; fuel refills on respawn.
- **Persistent high score** via `localStorage`.

### Generative audio
No audio files — every sound is synthesized live with the Web Audio API:

| Sound | Synthesis |
|---|---|
| Main thruster | Looped noise buffer → bandpass + lowpass, gain & filter modulated by throttle |
| RCS rotation puffs | Short high-passed noise bursts |
| Explosion | Noise burst with falling lowpass sweep + sine sub-bass thump |
| Touchdown | Pitch-dropping sine thud |
| Landing chime | Rising square-wave arpeggio (A4–D5–A5) |
| Level fanfare | Triangle-wave C-major arpeggio |
| Low-fuel warning | Blinking 220 Hz square beep |

### Music
- Background track **"Albedo Main Beam" by Spheric Lounge**, streamed as MP3.
- Starts on the first key press / tap (browser autoplay policy), loops forever, and keeps
  playing through crashes, game over and new games.
- Default volume 50 %, adjustable with the **subtle volume slider** in the bottom-right
  corner (setting persists via `localStorage`).

### Particles
All particles are white circles of varying size and brightness:
- Engine exhaust plume (velocity-inherited, angle-spread)
- RCS side puffs while rotating
- 100+ circle explosion with debris sparks and screen shake
- Landing dust kicked outward from both landing feet
- Drifting dust on the title screen, celebration bursts on the win screen
- Twinkling star field with occasional bright glints (stars are masked behind the
  solid-black mountain bodies)

---

## Controls

### Keyboard
| Key | Action |
|---|---|
| `A` / `←` | Rotate left |
| `D` / `→` | Rotate right |
| `W` / `Space` / `↑` | Thrust |
| `1` / `2` / `3` | (Title) Select difficulty LOW / MID / HIGH and start |
| `A`/`D` or `←`/`→` | (Title) Cycle difficulty |
| Any other key | (Title) Start game |

### Touch (invisible zones, multi-touch)
| Zone | Action |
|---|---|
| Left third of the screen | Rotate left |
| Right third of the screen | Rotate right |
| Middle third | Thrust |
| Tap a difficulty option (title) | Select it |
| Tap anywhere else (title) | Start game |

You can thrust and rotate at the same time with two thumbs.

---

## Landing rules

A landing succeeds only if **all** of these hold on touchdown:

1. Both feet are on a flat landing pad,
2. vertical speed is under the level's limit (34 → 16 px/s as levels progress),
3. horizontal speed is under the level's limit (20 → 10 px/s),
4. the ship is nearly upright (max tilt 0.30 → 0.10 rad).

Anything else is a crash. The HUD flashes `!` next to VSPD/HSPD when you are outside
landing tolerances.

---

## Running locally

No build, no server needed:

```
git clone https://github.com/enzocage/loonar-lander.git
cd loonar-lander
# open index.html in any modern browser
```

Works on desktop and mobile (responsive canvas, devicePixelRatio-aware, touch controls).

## Tech notes

- Single file: `index.html` (~1100 lines) — HTML + CSS + vanilla JavaScript, no libraries.
- Rendering: 2D canvas, fixed-timestep-free loop via `requestAnimationFrame` with a 50 ms
  delta clamp.
- Deterministic terrain: `mulberry32` seeded PRNG.
- Audio: single shared `AudioContext`, unlocked on first user gesture.

## Credits

- **Code:** Felix Schmidt
- **Music:** Spheric Lounge — *Albedo Main Beam*
- Inspired by Atari's *Lunar Lander* (1979)
