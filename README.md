<div align="center">

English | [فارسی](README.FA.md)

[![Release](https://img.shields.io/github/v/release/Polaris-Void/Morchestan?color=2ea44f)](https://github.com/Polaris-Void/Morchestan/releases)
[![Play online](https://img.shields.io/badge/play-online-00f2fe)](https://polaris-void.github.io/Morchestan/)
[![Offline](https://img.shields.io/badge/offline-zero%20dependencies-ff6b1a)](#requirements)

<a href="https://polaris-void.github.io/Morchestan/"><img src="home-colony.webp" alt="Morchestan — one colony carving its trails through the world" width="100%"></a>

**The single-file ant colony war game — download it, open it, play.**

Thousands of ants forage, lay pheromone trails and find the shortest paths on their own — no ant knows the route, the swarm does. Raise one colony in a sandbox, or set two to four colonies against each other and let them breed, fight and starve until one nest is left standing. Everything — engine, art, fonts, both languages, this whole game — lives in one HTML file that runs offline in any modern browser.

</div>

---

## Screenshots

**Colony War** — three rival colonies fighting over the food, with the live leaderboard tracking ants, food, kills and losses:

![Three colonies fighting over the food](colony-war.webp)

**Maze · Cyberpunk** — the maze scenario under the Cyberpunk palette; the world fills the screen edge to edge, with the panel folded away:

![The maze scenario in full-bleed view](maze-cyberpunk.webp)

---

## How the colony thinks

Every searching ant deposits a **home trail** on its way out and follows the **food trail** back in, reading the ground with three forward-facing sensors. Shorter, busier routes grow stronger trails; slow evaporation erases the stale ones. The optimal path is never computed anywhere — it emerges, and it re-emerges every time you redraw the world.

Three castes share the work, and you set the mix:

| Caste | Speed | Trail | Role |
| :--- | :--- | :--- | :--- |
| Scout | fast | weak | the long-range explorer |
| Worker | balanced | balanced | the everyday forager |
| Carrier | slow | strongest | the supply line |

Walls and hazards are impassable — ants steer around them, and food never spawns inside them.

## Two ways to play

**Single Colony** is the classic sandbox: one nest, up to 2,500 ants, and full manual control of population, speed, sensing and exploration.

**Colony War** takes the same world and hands it to 2–4 rival colonies. Each one breeds new ants from its stored food; enemies that meet fight to the death, and fallen ants become small food piles — so a battlefield feeds the survivors. The last nest standing wins, and the leaderboard tracks ants, food, kills and losses per colony.

Species shape each colony:

| Species | Edge | Army |
| :--- | :--- | :--- |
| Worker | forages best, strongest trails | starts 150 · caps at 900 |
| Warrior | hits hardest, toughest bodies | starts 115 · caps at 720 |
| Swarm | breeds fastest, floods the map | starts 205 · caps at 1,250 |

## The Command Deck

| Tab | What lives there |
| :--- | :--- |
| Game | Mode, colony count, species per colony, war leaderboard, live stats |
| Tools | Food / Wall / Hazard / Eraser / Move-Nest brushes and brush size |
| Look | 8 terrains, 12 palettes, terrain brightness (60–150%) |
| Params | Ant count (20–2500), movement speed, pheromone persistence, sensor distance, exploration factor, caste mix |
| Behavior | Explorer / Balanced / Exploiter mode, time scale 0.5×–6×, ant appearance, trails-only view, particles |
| Scenes | 6 ready scenarios (Open Field, Maze, Pillars, Corridor, Islands, Spiral) + 6 personal map slots |
| Audio | Volume, ambient drone, event and milestone sounds — all synthesized, no audio files |

Settings save themselves; maps are stored compressed and re-sample themselves to any screen you load them on.

## Controls

| Keyboard | Action | Touch |
| :--- | :--- | :--- |
| `Space` | pause / resume | round button in the header |
| `S` | step one tick | step button in the header |
| `R` | reset the scene | reset button in the header |
| `1`–`5` | food / wall / eraser / hazard / nest | tool cards in the Tools tab |
| `[` `]` | brush size down / up | brush-size slider |
| `F` | fullscreen | fullscreen button |
| `M` | sound on / off | sound button |
| `H` | the in-game guide | help button |
| `Esc` | close popovers | tap outside |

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

**Why did my walls disappear when I resized the window?**
The grid re-flows to the new screen; ants and food survive, drawn obstacles and trails do not. Save the map first if it matters.

**Is there a Persian interface?**
Yes — tap the language button in the header. Persian is fully right-to-left, with localized digits, dates and clock.

**Multiplayer?**
No. The wars are between colonies run by the swarm engine — the fun is tuning the species and watching who wins.

## Lineage & credits

Morchestan is a browser-native rebuild of [Ant-Colony-Simulator](https://github.com/Polaris-Void/Ant-Colony-Simulator) (Polaris-Void) — rewritten architecture, war mode, species and economy — carrying the visual identity of [Rastyar](https://github.com/Polaris-Void/Rastyar). The interface is set in **Vazirmatn** by Saber Rastikerdar, embedded for offline use.
