# Echoes of the Catacomb

![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-5.8-0E1128?logo=unrealengine&logoColor=white)
![Language](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white)
![AI](https://img.shields.io/badge/AI-Gemini%20%2B%20Windows%20SAPI-4285F4)
![Status](https://img.shields.io/badge/Status-Under%20Development-yellow)

> **Note:** This project is currently **under active development**. Features, mechanics, and assets are continually being expanded and refined.

**Echoes of the Catacomb** is a procedural 3D stealth-survival and Souls-like action-adventure game built in **Unreal Engine 5.8 (C++)**. Trapped inside pitch-dark underground catacombs, players navigate winding procedural labyrinths using **acoustic echolocation pulses** and a **voice-controlled AI companion orb**, evade deadly mechanical traps, and defeat three stage bosses to claim their gems and unlock the exit altar.

**Created by:** Ayushman Singh, Kumar Arth, Deb Kamal Ghosh, and Tushar Singh.

---

## Key Features & Technical Architecture

### 1. Procedural Dungeon Generator (`ADungeonGenerator`)
- **Seed-Driven Maze Carving (`CarveSectorMaze`):** Uses an iterative **Randomized Depth-First Search (DFS)** over a 2D grid graph split across 3 progressive sectors, with an 85% directional turning bias to force tight S-bends and blind corners.
- **Topological Stitching & Braiding:** Pairs DFS carving with **Breadth-First Search (`ConnectPointToNearestCorridor`)** to stitch boss arena entrances/exits cleanly, followed by controlled loop injection (`AddSectorLoops`) to prevent inescapable cul-de-sacs during enemy chases.
- **Instanced Geometry Rendering (ISMC):** Renders modular floors, walls, trims, pillars, doorways, props, and toggleable ceilings (`bSpawnCeiling`) through single-pass `UInstancedStaticMeshComponent` batches for high frame rates.

### 2. Acoustic Echolocation System (`UEchoPulseComponent`)
- **Expanding Sonar Wavefront:** Pressing `F` emits an expanding 850 cm/s post-process pulse driven globally through a Material Parameter Collection (`EchoMPC`).
- **Through-Wall Hazard Reveal:** Scans surrounding geometry and reveals traps and hostiles through darkness and stone walls, sorted sequentially by proximity to the pulse origin.

### 3. AI Voice-Controlled Companion Orb (`ACompanionGuide` & `UCompanionVoiceComponent`)
- **Reactive Ethereal Wisp:** Uses dynamic emissive and Fresnel shading (`GlowingMAT` / `MI_Gems_01a`) synchronized with a point light and physical 3-phase acoustic diaphragm expansion animations during pulses and voice interactions.
- **Hybrid Voice Pipeline:** Combines low-latency offline **Windows SAPI** keyword recognition (`UCompanionKeywordRecognizer`) with **Gemini API** natural-language routing (`Config/VoiceApiConfig.ini`) so players can issue real-time spoken commands (`Guide to exit`, `Guide to boss`, `Sense danger`, `Concuss`, `Distract`, and `Pulse`).

### 4. Souls-Like Combat, Traps & 3-Stage Boss Progression
- **Combat Mechanics (`AEchoesOfTheCatacombCharacter`):** Stamina-driven light/heavy attacks, directional dodge rolls with invulnerability timing, shield blocking, and target lock-on.
- **Procedural Hazards:** Five-phase pressure-plate **Floor Spike Traps** (`ASpikeTrap`) and tripwire-triggered **Wall Dart Traps** (`AWallDartTrap`, `ADartProjectile`).
- **Three Stage Boss Arenas:** Lockable arena gates (`ABossArenaGate`) guarding three escalating boss encounters—**Malikor** (`ABossShadowKnight`), **Kragthor** (`ABossGrux`), and **Asterion** (`ABossMinotaur`)—each dropping a collectible boss gem (`ABossGemPickup`) required to unlock the final exit.

---

## Controls

| Input | Action |
| :--- | :--- |
| **`W` `A` `S` `D` + Mouse** | Move & Camera Look |
| **`Left Shift` / `Right Shift`** | Sprint *(Hold)* |
| **`Space`** | Jump |
| **`Left Alt` / `Right Alt`** | Dodge Roll |
| **`Left Mouse Button`** | Light Attack |
| **`R`** | Heavy Attack |
| **`Right Mouse Button`** | Block *(Hold)* |
| **`Q` / `Middle Mouse` / `Mouse Thumb`** | Toggle Target Lock-On |
| **`F`** | Trigger Echolocation Pulse |
| **`Hold V`** | Push-to-Talk *(Voice Command to Companion Orb)* |
| **`E`** | Interact *(Collect Boss Gems / Activate Exit Altar)* |
