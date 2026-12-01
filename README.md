# 🐍 Retro Snake — Pixel Art Edition (v3.5 Final Release)

A high-performance, single-file, zero-dependency HTML5 arcade engine. **Free to play, free to study, and free to build on under the MIT License.**

*Powered by **the Digital Spellcaster** and **Gemini**—forged through a harmonious partnership of human design and AI engineering, iterated step-by-step, and optimized to run flawlessly across desktop, high-Hz monitors, and modern mobile screens.*

---

## ✨ The Story of Retrosnake

This codebase has lived three distinct lives:
1. **The Learning Project:** Born as a small, self-contained experiment to explore vanilla browser technologies.
2. **The Gift:** Rebuilt and personalized as a special birthday gift for my mother (who generously provided the AI subscription that made this level of deep-trench coding possible).
3. **The v3.5 Final Release:** Supercharged with 7 distinct game modes, 12 Pac-Man style evolving mazes, a continuous "Living Mercury" liquid-metal shader, a 5-track procedural chiptune jukebox, audio-synced haptics, and a live Color-Theory Accordion GUI so that the public release stands as both an addictive arcade game and an education-ready blueprint for other developers.

It is designed to close a creative loop: *created, given, and then given again.* If it helps you fall in love with building software alongside artificial intelligence, it has accomplished its purpose.

---

# 🕹️ PART I: THE PLAYERS & HACKERS MANUAL
*A user-friendly guide to the features, mechanics, and quick-win customizations.*

### 🎮 Gameplay & Visual Features

*   **Signature Out-of-the-Box Hardware Setup:**
    *   Boots immediately into a custom hardware configuration: **`Castles`** (Dark Charcoal Screen Theme) + **`iPod Classic`** (7th-Gen Space-Grey Anodized Shell) + **`Plasma Aurora`** (Bioluminescent Multi-Stop Gradient Snake) + **`Tantalum LED`** (Machined Gunmetal D-Pad with Lightning-Blue LED Triangles) + **`ULTIMATE+`** Neon Bloom.
*   **7 Distinct Game Modes:**
    *   **Classic (Walls On):** Traditional solid outer walls and an open arena.
    *   **No Walls (Wrap):** Seamlessly warp across opposite screen edges for pure high-speed combo flow.
    *   **Maze (+150% Pts) & Warp Maze (+150% Pts):** Navigate 12 handcrafted, symmetrical Steel Maze blueprints (*Pac-Arcade Classic*, *Ghost House*, *Twin Pillars*, *Diamond Core*, *Pinball Bumpers*, *Hyper Lanes*, and more). Mazes persist and grow by **+1 block per food eaten for 4 levels**, then award a **`+50` Stage Clear Bonus** and morph into the next arcade layout!
    *   **Maze++ (+250% Pts):** High-density shifting mazes where ramming *any* block with Star Power triggers a full-board **Chain-Reaction Shatter**.
    *   **Star Rush (+200% Pts):** Warp-Maze arena where a Star Power-Up is *always* on the board, and smashing Steel Maze blocks adds **`+0.6s`** to your active Star Power timer.
    *   **Power Frenzy (+175% Pts):** High-chaos No-Walls mode with 3x faster power-up spawns and an automatic **`2x Overcharge`** multiplier whenever 2 or more power-ups are active simultaneously.
*   **Multi-Stop Wave-Gradient Snakes & Reactive "Living Mercury":**
    *   **Plasma Aurora & 8 Wave-Gradient Skins:** Smooth 6-to-10-stop flowing color waves across the snake's spine (*Plasma Aurora*, *Emerald*, *Ruby Red*, *Sapphire*, *Gold Mamba*, *Monochrome*, *Pac-Snake*, and *Synthwave Sunset*).
    *   **Liquid Mercury (Rounded-Bar Chrome Tube):** A continuous 4-pass quicksilver capsule renderer whose spine ignites with a **Lightning-Blue Plasma Core** as your combo climbs (`x3 → x10+`) and alchemically shifts into **Molten Gold-Magenta Chrome** during Score Frenzy or **Cryo-Cyan Liquid Metal** during Chrono-Slow.
*   **Live Color-Theory 5-Category Accordion GUI:**
    *   Organized cleanly into **Gameplay**, **Appearance**, **Controls**, **Performance**, and **Help** using rounded pill selectors (`▾`) and tactile pill toggle switches (`●───` / `───●`).
    *   **Real-Time Color-Theory Harmonization:** Cycling *Screen Theme*, *Phone Shell*, *Snake Skin*, or *D-Pad Style* inside **`Appearance ⌄`** immediately re-themes the Settings Menu's dark-glass surface, accent headers, and pill borders using color theory *and* updates the paused game board behind it on every tap.
*   **16 Screen Themes & 16 Custom Handheld Shells:**
    *   Includes custom hardware casings like **iPod Classic (Space-Grey Anodized)**, **Pocket 1989 (DMG-01 Putty Grey & Maroon Ink)**, **Atomic Purple (90s Translucent Violet with Visible PCB Circuit Traces)**, **Arcade Cabinet (1980s Mahogany Woodgrain & Gold T-Molding)**, and **iFone 2007 (Two-Tone Brushed Gunmetal & Piano-Black Glass Deck)**.
*   **6 Tactical Power-Ups & Dedicated Persistent Stars:**
    *   ⭐ **Star Power:** Never fades from the board and occupies its own dedicated slot (`activeStarItem`) so it never blocks other power-ups from spawning! Grants invincibility, **2x food points**, and smashes Steel Maze walls.
    *   👻 **Ghost Mode:** Phase harmlessly through your own tail and Steel Maze walls.
    *   🧲 **Food Magnet:** Pulls nearby food, coins, and power-ups toward your head.
    *   ⏳ **Chrono-Slow:** Slows snake movement by 31% for razor-sharp control while **freezing your Combo Timer** (`❄`).
    *   💎 **Score Frenzy:** Instantly bursts 3 bonus Gold Coins onto the board and doubles (**2x**) all points earned for 8 seconds.
    *   ✂️ **Length Cutter:** Trims 5 segments off your tail (or awards an extra **`+65` Compact Bonus** if your snake is already short).
*   **5-Track Procedural Chiptune Jukebox & Audio-Synced Haptics 2.0:**
    *   Cycle between 3 starter chiptune tracks (*Synthpulse*, *Cyber Chase*, *8-Bit Dungeon*) and 2 unlockable tracks (*Overdrive*, *Boss Vortex*) with live 4-note menu preview riffs, dynamic combo pitch-shifting, and dual-engine tactile vibration patterns.

---

### 🕹️ How to Play
*   **Steer:** Swipe anywhere inside the screen border on mobile, or tap the responsive **Tantalum LED** D-Pad. On desktop, steer using **WASD** or **Arrow Keys**.
*   **Grow, Chain & Smash:** Eat normal food to grow and advance the 4-level Pac-Man style Maze cycle. Collect 10 Coins to trigger a **Jackpot** (`+100` pts, full maze wipe, and simultaneous Ghost + Magnet powers).
*   **Gear Icon (⚙️):** Tap the top-left gear button to open the 5-Category Accordion Settings Menu.
*   **Play/Pause (▶ / ❚❚):** Tap the top-right button for an instant pause overlay that suspends physics and chiptune timers while preserving rendering threads.
*   **Dev Mode Easter Egg:** Open **⚙️ → Help → About Retro Snake** and tap **`Version 3.5`** 5 times rapidly to unlock all Screen Themes, Handheld Shells, Snake Skins, and Chiptune Tracks immediately for testing!

---

### 🔧 Hacking Guide (Quick-Win Customizations)
Because the entire engine lives in a single file (`index.html`, 5,427 lines of code) and is clearly segmented, you can open it in any text editor and customize the game in seconds. Search for `SECTION:` to jump directly to any subsystem.

| What you want to do | Where to look | How to do it |
| :--- | :--- | :--- |
| **Add a game mode** | `SECTION: GAME MODES` | Push a new mode configuration object onto the `gameModes` array. |
| **Create a new maze layout** | `SECTION: FOOD, COINS, POWER-UPS & 12 PAC-STYLE MAZE BLUEPRINTS` | Push a coordinate generator function onto `MAZE_TEMPLATES`. |
| **Add a chiptune track** | `SECTION: AUDIO, 5-TRACK CHIPTUNE JUKEBOX & HAPTICS 2.0 ENGINE` | Push a 16-step `bass` and `lead` frequency array onto `musicTracks`. |
| **Add a visual screen theme** | `SECTION: THEMES, PHONE SKINS & SNAKE SKINS` | Push a new palette object onto the `gameThemes` array. |
| **Create a custom snake skin** | `SECTION: THEMES, PHONE SKINS & SNAKE SKINS` | Add a multi-stop gradient array onto the `snakeSkins` array. |
| **Tweak menu color theory** | `SECTION: COLOR-THEORY DYNAMIC MENU THEME ENGINE` | Adjust luminance clamps or accent rules in `applyDynamicMenuTheme()`. |
| **Resize the grid board** | `SECTION: CONFIG, CONSTANTS & DOM REFERENCES` | Modify the `gridSize`, `tileCountX`, or `tileCountY` constants. |

---

# ⚙️ PART II: THE SYSTEMS ARCHITECT SPECIFICATION
*An uncompromising technical breakdown of the performance optimizations, mathematical safeguards, and thread-friendly rendering architecture running under the hood.*

### 1. The Fixed-Timestep Game Loop (With Chrono-Slow Dilation)
Tying game logic updates directly to `requestAnimationFrame` causes the snake to move at light-speed on 144Hz desktop monitors and crawl on 60Hz mobile screens. Retrosnake decouples physics from rendering using an accumulator-based delta loop, dynamically dilating the step interval by `1.45x` when **Chrono-Slow** is active without altering the player's underlying speed progression:

```javascript
const effectiveStepSpeed = (snakeStatus && snakeStatus.chronoMode)
    ? Math.round(currentSnakeSpeed * 1.45)
    : currentSnakeSpeed;

gameUpdateAccumulator += deltaTime;
while (gameUpdateAccumulator >= effectiveStepSpeed) {
    updateGameLogic();
    gameUpdateAccumulator -= effectiveStepSpeed;
    if (isGameOver) break;
}
```

---

### 2. Offscreen Canvas Caching (`blockImageCache`) & `ULTIMATE+` Pipeline
Drawing 3D beveled blocks and multi-stop gradients 60–90 times per second is expensive on mobile GPUs. The first time a styled block of a given color is requested, Retrosnake compiles its bevels and highlights onto an in-memory `tempCanvas` once (`blockImageCache[fillColor]`). Every subsequent frame performs a fast GPU-accelerated blit.

Furthermore, both standard snake rendering and **Star Power** rainbow rendering update the offscreen `snakeCanvas` (`snakeCtx`) before blitting to the main context—ensuring that `ULTIMATE+` additive bloom (`globalCompositeOperation = 'lighter'`) always tracks the live snake position without leaving frozen burn-in artifacts.

---

### 3. Continuous "Living Mercury" Tube Renderer & Wrap-Around Sub-Path Splitting
Rendering a continuous rounded-bar liquid metal snake (`lineCap = 'round'`, `lineJoin = 'round'`) in a wrap-around arena presents a classic geometric trap: when the snake crosses a screen boundary (e.g., `x = 19` to `x = 0`), a naive continuous path draws a silver bar slashing across the entire screen.

Retrosnake solves this by partitioning the snake array into **contiguous non-wrapping runs** (`getContiguousSnakeRuns()`) whenever the Manhattan distance between consecutive segments exceeds `1`, then applying a 4-pass quicksilver chrome shader and reactive combo plasma core to each contiguous run:

```javascript
function getContiguousSnakeRuns() {
    const runs = [];
    if (!snake || snake.length === 0) return runs;
    let currentRun = [snake[0]];
    for (let i = 1; i < snake.length; i++) {
        const prev = snake[i - 1], curr = snake[i];
        if (Math.abs(prev.x - curr.x) + Math.abs(prev.y - curr.y) === 1) {
            currentRun.push(curr);
        } else {
            runs.push(currentRun);
            currentRun = [curr];
        }
    }
    if (currentRun.length > 0) runs.push(currentRun);
    return runs;
}
```

---

### 4. Live Color-Theory Menu Harmonization Engine (`applyDynamicMenuTheme`)
To fuse the 5-Category Accordion GUI with 16 distinct Screen Themes and 16 Phone Shells without color clashing or unreadable text, `applyDynamicMenuTheme()` computes CSS Custom Properties (`--menu-bg-top`, `--menu-bg-bot`, `--menu-accent`, `--menu-pill-border`, `--menu-btn-text`) in real time:
1. **Dark-Glass Luminance Clamp:** Blends 60% of the active Screen Theme's `canvasBg` with 40% of the Phone Shell's `style`, normalizing maximum RGB channels into a deep dark-glass range (`18..48` top stop, `11..30` bottom stop) so even bright themes (*Classic*, *Skyward*) produce a rich, high-contrast dark card surface.
2. **Contrast-Guarded Accent Extraction:** Lifts low-luminance theme accents (`ensureReadableAccentHex`) so category headers, toggle switches, and the `Save & Play` pill always maintain high readability, while automatically switching button ink (`--menu-btn-text`) via luminance calculation (`isColorLight`).

---

### 5. Edge-to-Edge Smartphone Fit & High-DPI Canvas (`scaleGameToFitScreen` & `resizeCanvasForDPR`)
1. **Zero-Gap Mobile Portrait Fit:** On tall modern smartphones (such as the Pixel 10 Pro), browser toolbars can cause vertical scaling (`scaleY`) to be slightly smaller than horizontal scaling (`scaleX`), which under naive uniform scaling leaves ~15px black gaps on the left and right edges. Retrosnake dynamically expands `.game-wrapper`'s minimum bounds to `Math.ceil(viewportWidth / scale)` × `Math.ceil(viewportHeight / scale)` on mobile portrait viewports so the outer handheld casing hugs all four physical screen edges (`0px` side gap) while the inner canvas and D-Pad scale proportionally without clipping.
2. **High-DPI Retina Blitting:** Enforces logical game dimensions (`tileCountX * gridSize`, `tileCountY * gridSize`) on every `ctx.drawImage(snakeCanvas, ...)` composite pass so high-DPI backing stores (`devicePixelRatio > 1`) scale down with razor-sharp pixel precision.

---

### 6. Head-Vector Safety Corridor & Alcove-Aware Spawner
Because Mazes evolve dynamically during gameplay (growing `+1` block per food for 4 levels before morphing into a new 12-blueprint layout), two mathematical guards protect player fairness:
1. **`isCellSafeForObstacle(x, y)`:** Excludes all occupied cells *plus* a 4-tile forward corridor along the snake head's movement vector `(dx, dy)` and a 1-tile immediate buffer around the head, guaranteeing a maze wall never materializes directly in front of the player.
2. **`isCellGoodForCoin(x, y)`:** Evaluates orthogonal neighbors after maze shifts to ensure coins, food, and power-ups never spawn boxed inside 3-wall dead-end alcoves.

---

### 7. Non-Blocking Mobile Touch, Passive Listeners & Buffered Command Queue
*   **Passive Touch Hooks (`{ passive: true }`):** Signals to the mobile browser compositor that swipe gestures will not block scrolling, eliminating touch latency.
*   **Single-Trigger Swiping (`__swipeDone`):** Fires exactly one direction turn the instant finger displacement crosses `24px`, shielding the main thread from redundant `touchmove` events.
*   **Buffered Input Queue (`MAX_INPUT_QUEUE_LENGTH = 2`):** Queues rapid sequential turns independently of physics ticks to prevent accidental 180-degree self-collisions.

---

### 8. Procedural Web Audio Synthesizer, 5-Track Jukebox & Audio-Synced Haptics 2.0
*   **Zero-Asset Web Audio Engine (`__sfxTone`):** Synthesizes all sound effects and 5 selectable chiptune background tracks on the fly using exponential frequency glides and click-free gain envelopes, plus dynamic pentatonic pitch-shifting that rises with your active combo multiplier.
*   **Dual-Engine Tactile Synthesizer (`triggerHaptic`):** Bridges native `Capacitor.Plugins.Haptics` and standard HTML5 `navigator.vibrate([])` pulse arrays so D-Pad micro-clicks (`[8]`), 2-note coin chimes (`[10, 35, 18]`), 4-note power-up cascades (`[10, 25, 14, 25, 24]`), and maze-shatter rumbles (`[25, 20, 35, 20, 50]`) match the exact rhythm of the audio engine.

---

### 9. Safe Modulo Coordinate Wrapping
Standard JavaScript modulo operations return negative values on negative dividends (`-1 % 20 === -1`). Retrosnake hardens wrap-around math to remain strictly positive across all boundaries:

```javascript
__hx = (__hx + tileCountX) % tileCountX;
__hy = (__hy + tileCountY) % tileCountY;
```

---

# 🤖 PART III: THE AI COLLABORATION BLUEPRINT
*How to design code to act as a flawless blueprint for artificial intelligence.*

Retrosnake was built under a modern development philosophy: **writing code that is as legible to AI LLMs as it is to human compilers.**

1. **Plain-English Inline Warnings:** Critical segments (such as High-DPI blitting bounds and persistent Star rules) carry explicit inline warnings so AI models preserve those invariants during refactoring.
2. **Modular Architecture Maps:** The top header block of `index.html` indexes every `SECTION:` banner in the file, giving an AI model instant structural hierarchy within its context window.
3. **Strict Constants & State Separation:** Declarative arrays (`gameModes`, `MAZE_TEMPLATES`, `musicTracks`, `gameThemes`, `phoneColors`, `snakeSkins`) are cleanly separated from execution state, making extensions effortless and regression-free.

---

## 📜 License
Released under the **MIT License**—completely open source. You can study it, hack on it, build on top of it, or sell it commercially. See the `LICENSE` file for full terms.

##### 🤝 Credits & Acknowledgments
Created by **the Digital Spellcaster**—human design, direction, and structural vision.

The engine core, optimization sweeps, v3.5 expansion, and deep-trench coding were developed hand-in-hand with **Gemini**. **Claude (Anthropic)** contributed to early aesthetic visual polish. Every single decision was directed by a human; every block of code was forged through collaborative AI programming. This codebase stands as a testament to what a human-AI partnership can achieve.

*And a very special thank you to my Mom—the one who started this loop by giving me the tools. This one is for you. ❤*

https://github.com/Digital-Spellcaster/Retrosnake
