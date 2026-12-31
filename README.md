<div align="center">

English | [فارسی](README.FA.md)

**V6 · 2–4 colony wars · up to 2,600 ants · ≈448 KiB**

[![offline 100%](https://img.shields.io/badge/offline-100%25-0b7d72)](#privacy)
[![one HTML file](https://img.shields.io/badge/file-one%20HTML-2dd4bf)](#play)
[![no telemetry](https://img.shields.io/badge/telemetry-none-0b7d72)](#privacy)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)](#built-to-run-anywhere)
[![Persian and English](https://img.shields.io/badge/i18n-fa%20%C2%B7%20en-d4a72c)](#built-to-run-anywhere)
[![Apache 2.0 license](https://img.shields.io/badge/license-Apache--2.0-blue)](#license)

**▶ [Play online](https://polaris-void.github.io/Morchestan/)** · **⬇ [Download Morchestan.html (V6)](https://github.com/Polaris-Void/Morchestan/releases/download/V6/Morchestan.html)** · [How the colony thinks](#how-the-colony-thinks) · [Controls](#controls)

<a href="https://polaris-void.github.io/Morchestan/"><img src="PREVIEW.png" alt="Morchestan — one colony carving its trails through the world" width="100%"></a>

**The single-file ant colony war game — download it, open it, play.**

Thousands of ants forage, lay pheromone trails and find the shortest paths on their own — no ant knows the route, the swarm does. Raise one colony in a sandbox, or set two to four colonies against each other and let them breed, fight and starve until one nest is left standing. Everything — engine, art, fonts, both languages, this whole game — lives in one HTML file that runs offline in any modern browser.

</div>

---

## Screenshots

**Colony War** — three rival colonies fighting over the food, with the live leaderboard tracking ants, food, kills and losses:

![Three colonies fighting over the food](colony-war.png)

**Maze · Cyberpunk** — the maze scenario under the Cyberpunk palette; the world fills the screen edge to edge, with the panel folded away:

![The maze scenario in full-bleed view](maze-cyberpunk.png)

---

## How the colony thinks

Every searching ant deposits a **home trail** on its way out and follows the **food trail** back in, reading the ground with three forward-facing sensors. Shorter, busier routes grow stronger trails; slow evaporation erases the stale ones. The optimal path is never computed anywhere — it emerges, and it re-emerges every time you redraw the world.

Three castes share the work, and you set the mix:

<table width="100%">
<thead><tr><th align="left">Caste</th><th align="left">Speed</th><th align="left">Trail</th><th align="left">Role</th></tr></thead><tbody>
<tr><td align="left">Scout</td><td align="left">fast</td><td align="left">weak</td><td align="left">the long-range explorer</td></tr>
<tr><td align="left">Worker</td><td align="left">balanced</td><td align="left">balanced</td><td align="left">the everyday forager</td></tr>
<tr><td align="left">Carrier</td><td align="left">slow</td><td align="left">strongest</td><td align="left">the supply line</td></tr>
</tbody></table>


Walls and hazards are impassable — ants steer around them, and food never spawns inside them.

## Two ways to play

**Single Colony** is the classic sandbox: one nest, up to 2,500 ants, and full manual control of population, speed, sensing and exploration.

**Colony War** takes the same world and hands it to 2–4 rival colonies. Each one breeds new ants from its stored food; enemies that meet fight to the death, and fallen ants become small food piles — so a battlefield feeds the survivors. The last nest standing wins, and the leaderboard tracks ants, food, kills and losses per colony. Breeding can push the combined population to the game's 2,600-ant hard cap (the single-colony slider tops out at 2,500).

Species shape each colony:

<table width="100%">
<thead><tr><th align="left">Species</th><th align="left">Edge</th><th align="left">Army</th></tr></thead><tbody>
<tr><td align="left">Worker</td><td align="left">forages best, strongest trails</td><td align="left">starts 150 · caps at 900</td></tr>
<tr><td align="left">Warrior</td><td align="left">hits hardest, toughest bodies</td><td align="left">starts 115 · caps at 720</td></tr>
<tr><td align="left">Swarm</td><td align="left">breeds fastest, floods the map</td><td align="left">starts 205 · caps at 1,250</td></tr>
</tbody></table>


## The Command Deck

<table width="100%">
<thead><tr><th align="left">Tab</th><th align="left">What lives there</th></tr></thead><tbody>
<tr><td align="left">Game</td><td align="left">Mode, colony count, species per colony, war leaderboard, live stats</td></tr>
<tr><td align="left">Tools</td><td align="left">Food / Wall / Hazard / Eraser / Move-Nest brushes and brush size</td></tr>
<tr><td align="left">Look</td><td align="left">8 terrains, 12 palettes, terrain brightness (60–150%)</td></tr>
<tr><td align="left">Params</td><td align="left">Ant count (20–2500), movement speed, pheromone persistence, sensor distance, exploration factor, caste mix</td></tr>
<tr><td align="left">Behavior</td><td align="left">Explorer / Balanced / Exploiter mode, time scale 0.5×–6×, ant appearance, trails-only view, particles</td></tr>
<tr><td align="left">Scenes</td><td align="left">6 ready scenarios (Open Field, Maze, Pillars, Corridor, Islands, Spiral) + 6 personal map slots</td></tr>
<tr><td align="left">Audio</td><td align="left">Volume, ambient drone, event and milestone sounds — all synthesized, no audio files</td></tr>
</tbody></table>


Settings save themselves; maps are stored compressed and re-sample themselves to any screen you load them on.

## Controls

<table width="100%">
<thead><tr><th align="left">Keyboard</th><th align="left">Action</th><th align="left">Touch</th></tr></thead><tbody>
<tr><td align="left"><code>Space</code></td><td align="left">pause / resume</td><td align="left">round button in the header</td></tr>
<tr><td align="left"><code>S</code></td><td align="left">step one tick</td><td align="left">step button in the header</td></tr>
<tr><td align="left"><code>R</code></td><td align="left">reset the scene</td><td align="left">reset button in the header</td></tr>
<tr><td align="left"><code>1</code>–<code>5</code></td><td align="left">food / wall / eraser / hazard / nest</td><td align="left">tool cards in the Tools tab</td></tr>
<tr><td align="left"><code>[</code> <code>]</code></td><td align="left">brush size down / up</td><td align="left">brush-size slider</td></tr>
<tr><td align="left"><code>F</code></td><td align="left">fullscreen</td><td align="left">fullscreen button</td></tr>
<tr><td align="left"><code>M</code></td><td align="left">sound on / off</td><td align="left">sound button</td></tr>
<tr><td align="left"><code>H</code></td><td align="left">the in-game guide</td><td align="left">help button</td></tr>
<tr><td align="left"><code>Esc</code></td><td align="left">close popovers</td><td align="left">tap outside</td></tr>
</tbody></table>


On a phone the panel becomes a bottom sheet with the same seven tabs; drag it by its handle. Dragging on the canvas always paints with the selected brush.

## Built to run anywhere

- **One file, zero dependencies.** No build step, no libraries, no network requests — the fonts are embedded, the art is drawn by code, the audio is synthesized by the Web Audio API.
- **The simulation is data-oriented.** Ants live in typed arrays (structure-of-arrays), the pheromone field is processed in 16×16 chunks with dirty-rectangle uploads, and every ant is a pre-baked sprite — 16 headings × 3 gait phases, drawn as 1:1 blits.
- **It adapts instead of stuttering.** A fixed 60 Hz step is decoupled from rendering; when a device struggles, the simulation budget shrinks first, then the render resolution steps down 2.0× → 1.25× and climbs back when the load clears. Switching tabs or minimizing suspends the audio engine.
- **Bilingual to the bone.** English by default, Persian (RTL, with Persian digits and dates) one tap away — the whole interface, not just the menus.

## Play

- **Online:** [polaris-void.github.io/Morchestan](https://polaris-void.github.io/Morchestan/)
- **Offline:** download `index.html` from this repository (or the release file `Morchestan.html`) and open it — that is the entire install.

## Requirements

- Any modern desktop or mobile browser with HTML5 Canvas and Pointer Events — current Chrome, Edge, Firefox and Safari all qualify.
- Nothing else. No account, no server, no permissions.

## FAQ

**Do I need to install anything or run a server?**
No. It is one HTML file that runs from a double-tap, from a USB stick, from a plane.

**Why is there no sound until I touch the page?**
Sound is on by default; browsers only ask for one first interaction before an audio context may start.

**Are my settings saved?**
Yes, automatically — theme, terrain, language, parameters and mode persist locally, and up to six maps can be saved by name. *Wipe Data* in the Scenes tab clears everything.

**What happens to my walls when I resize the window?**
Everything survives: walls, hazards and both pheromone fields are resampled onto the new grid, and ants, food and nests move proportionally. Fine detail may soften a little on a big size change, so saving the map first is still a good idea.

**Is there a Persian interface?**
Yes — tap the language button in the header. Persian is fully right-to-left, with localized digits, dates and clock.

**Multiplayer?**
No. The wars are between colonies run by the swarm engine — the fun is tuning the species and watching who wins.

## Project structure

```
Morchestan/
├── index.html          ← the whole game (≈448 KiB, runs offline)
├── README.md           ← this file (English)
├── README.FA.md        ← its Persian twin
├── PREVIEW.png         ← hero preview (English)
├── PREVIEW.FA.png      ← hero preview (Persian)
├── colony-war.png     ← Colony War screenshot
├── maze-cyberpunk.png ← Maze scenario screenshot
├── LICENSE             ← Apache License 2.0
└── SECURITY.md         ← security policy & legal disclaimer
```

## Privacy

No network requests, no account, no analytics. Settings, language and up to six saved maps live in `localStorage` on your device only; *Wipe Data* in the Scenes tab clears them.

## License

Released under the [Apache License 2.0](LICENSE); see [SECURITY.md](SECURITY.md) for the security policy and disclaimer.
