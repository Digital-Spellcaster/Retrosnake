# Retro Snake — Pixel Art Edition (v4.1 Mobile Polish Edition)

A zero-dependency, single-file HTML5 handheld arcade simulator. Drop `index.html` anywhere—open it locally on a phone or PC, host it statically on GitHub Pages / itch.io, or wrap it with Capacitor for Android—and it runs 100% offline with **no build step, no external assets, and no network calls**.

---

## Why One File?
Everything—DOM structure, layered CSS hardware shells, procedural Web Audio chiptune synthesis, offscreen canvas blitting, and a symmetric procedural maze engine—lives inside one standalone `index.html` document. Every sprite, beveled block, power-up icon, sound effect, and music track is synthesized mathematically in code at runtime.

---

## Key Features

### Precision Controls & Dual Arena Layouts
* **4-Wedge Pie-Cone Controller D-Pad:** Replaces isolated button hitboxes with a unified `268×252` zero-deadzone directional touch surface (`resolveDpadWedge`). Supports forgiving off-center taps, seamless thumb-rolling (`Up → Right → Down`) without lifting your thumb, and **Laser Turn-Snap** (snapping queued 90° turns forward once 42% of a tile step has elapsed).
* **Ultra-Swipe 20×40 Full-Screen Arena:** Toggle off the physical D-Pad in the Settings footer to convert that exact `260px` of lower deck into 13 additional rows of playfield (`20×40` / 800 cells, `+25%` score bonus). Activates **Ultra-Swipe Engine 2.0** (`10px` threshold, `1.28:1` dominant-axis filter, continuous zero-lift anchor re-zeroing), velocity afterimages, and pulsing Crimson ↔ Electric-Blue Overdrive eyes.
* **True Mobile Viewport Fit:** Uses `100dvh`, `env(safe-area-inset-*)`, and live `window.visualViewport` resize listeners so the handheld shell scales uniformly with `content-box` pixel-crisp aspect ratios and pinned Settings headers/footers—zero toolbar clipping and zero browser scrollbars.

### 4 Game Modes & Independent Outer Walls
* **Classic:** Traditional arcade Snake with coins, combos, and power-ups (`1.0×` base multiplier).
* **Maze (`+150%` Pts):** Symmetric procedural arcade mazes (`I`, `L`, `T`, `U`, and `+` steel structures) advancing stages every 5 foods (`+50 × Stage` clear bonus) and growing `+1` wall cell per food. Ramming any block with Star Power triggers a **Connected-Wall BFS Shatter** that blows up the entire attached steel structure.
* **Star Rush (`+200%` Pts):** High-speed procedural mazes where Star Power is your primary weapon. Smashing a steel block adds `+0.6s` to your shield timer; once Star Power expires, the next Star telegraphs its spawn point with a pulsing reticle for `2.0s`.
* **Power Frenzy (`+175%` Pts):** Rapid power-up spawns (`2.6s` interval) plus a **2× Overcharge** multiplier whenever 2 or more timed power-ups are active simultaneously.
* **Outer Walls Selector:** Pair *any* of the 4 modes with **Solid Walls (`+25%` Pts)** or **No Walls (Screen Wrap)**. *(Note: Star Power and Ghost Mode protect against internal steel maze walls and your own tail, never outer Solid Walls.)*

### Ultra 20×40 Arena Exclusives
* **Dual Simultaneous Foods:** Maintains 2 normal foods at once across upper and lower arena halves.
* **Contiguous Coin Trails:** Spawns coins in smooth 3–6 cell lines and arcs (`1.5×` count, `1.3×` lifetime) built for zero-lift slaloms.
* **Paired Glowing Warp Portals:** Swirling accent-colored vortices linking the upper and lower halves of the 40-row arena, guarded by a 4-tile wall-safety margin and open cardinal exit lanes.
* **Timed 5× Bonus Fruit:** Spawns in the opposite half of the arena for `6.0s` (blinking during its final `2.0s`) for `5×` comboable food points.

### Power-Ups & Halving Combo System
* **Combo Halving (`↓`):** Collecting items within `5.0s` builds an uncapped multiplier on pickup points. If `5.0s` elapses, your combo **halves** (`Math.floor(combo / 2)`) instead of resetting to zero.
* **Star Power (Supernova Shield):** Wraps your snake skin in an offscreen-blitted **Fiery Gold + Electric Blue Supernova Force-Field** (`redrawShieldCanvas`) with 60 FPS orbiting diamond flares and crackling nose-cone lightning arcs. Grants `2×` food points, self/maze immunity, and wall shattering.
* **Shockwave Orb:** Fires an expanding full-board EMP ring that vacuums every active Coin, Normal Food, and Bonus Fruit on the board with full combo credit while vaporizing steel maze blocks within 4 tiles.
* **Ghost Mode:** Phase safely through your own body and internal steel maze walls (`7.0s`).
* **Food Magnet:** Pulls nearby items toward your head (`7`-tile radius) while respecting obstacles, portals, and body segments (`8.5s`).
* **Chrono-Slow:** Slows snake movement by 31% (`1.45×` step interval) and **freezes (`❄`)** your Combo decay timer (`8.0s`).
* **Score Frenzy:** Spawns bonus coins and doubles (`2×`) all points earned (`8.0s`).
* **Length Cutter:** Trims 5 body segments (`+65` Compact Bonus if already short).
* **10-Coin Jackpot:** Awards `+100` bonus points, wipes all active maze blocks, and activates Ghost Mode + Food Magnet simultaneously.

### Hardware Shells, Shaders & Web Audio Jukebox
* **16 Handheld Shells:** Pure CSS hardware skins including *iPod Classic*, *Pocket 1989*, *Atomic Purple* (translucent violet + circuit traces), *Arcade Cabinet* (mahogany woodgrain + gold T-molding), and *iFone 2007*.
* **16 Screen Themes & Color-Theory UI Engine:** `applyDynamicMenuTheme()` dynamically computes luminance-safe CSS variables (`--menu-*`) from your active screen theme, shell, skin, and D-Pad.
* **10 Snake Skins:** Includes *Plasma Aurora* and *Liquid Mercury*—a reactive multi-stroke specular tube renderer that shifts palettes during Score Frenzy, Chrono-Slow, and high combos.
* **5-Track Chiptune Jukebox & Haptics 2.0:** Drift-free `AudioContext` lookahead sequencer (`Synthpulse`, `Cyber Chase`, `8-Bit Dungeon`, `Overdrive`, `Boss Vortex`, plus `Off`), combo-pitched SFX, and tactile vibration patterns (`navigator.vibrate` + Capacitor Native Haptics).

---

## Controls & Quick Start

1. Download **`index.html`** and open it in any modern browser (Chrome, Safari, Firefox, Edge).
2. Tap **▶** (top-right) to start/pause, or **⚙** (top-left) to configure Gameplay, Appearance, Controls, Performance, or Unlocks & High Scores.

| Platform | Steer | Pause / Resume |
| :--- | :--- | :--- |
| **Mobile (Standard `20×27`)** | 4-Wedge Controller D-Pad (tap or thumb-roll) or Screen Swipe (`22px`) | Top-right **❚❚** button |
| **Mobile (Ultra `20×40`)** | Zero-Lift Continuous Swipe (`10px` hair-trigger) | Top-right **❚❚** button |
| **Desktop / Keyboard** | `Arrow Keys` or `W A S D` | `P`, `Escape`, or top-right **❚❚** |

---

## Under the Hood (`index.html` Architecture)
* **`CONFIG` Tuning Block:** All grid dimensions, multipliers, durations, procedural maze densities, and drop weights live in one top-of-script constant object.
* **Fairness-Validated Procedural Mazes:** Dual spatial profiles (`2` vertical zones on `20×27`, `3` vertical zones on `20×40`) verified on every stage and `+1` wall-growth step via flood-fill reachability and zero-dead-end (`>= 2` open neighbors) checks.
* **Locked 60 FPS + Active-Play Clock + Idle Sleep:** `gameClockMs` advances strictly during unpaused play (freezing timers on pause or tab switch), while `requestAnimationFrame` halts completely in menus/pause to save battery.
* **Safe `retroSnake.*` Persistence:** String-ID settings, Top-5 per-mode leaderboards with setup badges, visual swatch unlock cards, lifetime stats, and automatic one-time migration from `v3.5` `localStorage` keys.

---

## License
Open source — free to play, study, fork, remix, and build on. No permission or attribution required.

> *"This whole game is yours. Fork it, remix it, tear it apart, and make something new — no permission or credit needed. It started as one small project and grew through a year of building with AI. If it helps you fall in love with creating things, that's the point."*
>
> **— the Digital Spellcaster ✨** *(Powered by Digital Spellcaster and Gemini Carbon, Gemini Argon, Gemini Neon and Gemini Notebook)*
