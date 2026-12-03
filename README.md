# Berkeley Valley

**[Play Live in Your Browser → https://tigerjpeg.github.io/berkeley-valley/](https://tigerjpeg.github.io/berkeley-valley/)**

> A cozy, Stardew Valley-inspired 16-bit pixel-art browser game set across **all of UC Berkeley campus** and **highlighted Downtown, Southside, Northside & Gourmet Ghetto Berkeley** — complete with 73 photo-accurate pixel landmarks, 51 characters, a Haas × Engineering 3D-printer founder storyline, walkable 3-tier Studio HQ, sandbox mobility toys, arcade minigames, and online multiplayer Tag & Capture the Flag.

*Unofficial open-source community project (MIT licensed). Not affiliated with UC Berkeley.*

---

## Features

- **Expanded `200×140` Condensed Berkeley World (73 Photo-Accurate Buildings + 11 Campus Lore Landmarks)**
  - **All of UC Berkeley Campus:** Sather Gate (walk directly under the patina-bronze arch), Upper & Lower Sproul Plaza, true-to-life sweeping emerald oval **Memorial Glade** in front of **Doe Memorial Library** with the **Bronze UC Seal**, **Sather Tower (The Campanile)** & **4.0 Ball**, **Moffitt Library & FSM Café**, **South Hall (1873)**, **Wheeler Hall**, **C.V. Starr East Asian Library**, **VLSB** (*T. rex* skeleton atrium), **Hearst Mining**, **Faculty Glade & Club**, **Haas School of Business**, **California Memorial Stadium**, **Hearst Greek Theatre**, **Charter Hill Big "C"**, **Dwinelle Hall**, **Bauer Wurster Hall**, **Evans Hall**, **California Hall**, **Zellerbach Hall**, **Chemistry Plaza (Pimentel)**, **Bowles Hall Castle**, **International House (I-House)**, **Berkeley Law**, **Morrison/Hertz Music Hall**, **Piedmont Frat Row**, **Hellman Tennis Courts**, **Witter Soccer Field**, and all 5 residence halls (**Unit 1, Unit 2, Unit 3, Blackwell Hall, Foothill**).
  - **Highlighted Downtown, Southside, Northside & Gourmet Ghetto:** **Downtown Berkeley BART**, **BAMPFA**, **2150 SkyDeck Tower**, **Asha Tea House**, **Jupiter**, **Sliver Pizzeria**, **Marugame Udon**, **HEYTEA**, **Imm Thai**, **Ippudo**, **Teaspoon**, **Toss Noodle Bar**, **Berkeley Bowl Marketplace**, **Chez Panisse**, **Cheese Board Collective**, **Cha Thai Tea**, **The Freehouse**, **Top Dog**, **Chicha San Chen**, **Caffe Strada**, **Gypsy's Trattoria**, **Mezzo**, **Moe's Books**, **Amoeba Music**, **IB's Cheesesteaks**, **Artichoke Basille's**, **1951 Coffee**, **Yifang**, **D'Yar**, **Cal Gyro**, **Bear's Ramen**, **BanSho Ramen**, **Blondie's Pizza**, **La Val's Pizza**, **Northside Café**, **Stuffed Inn**, and **Abe's Cafe**.
- **"From Sproul Table to SkyDeck" Haas × Engineering Founder Storyline**
  - Pick your major (**Haas Business**, **Engineering / EECS**, or **M.E.T. Hybrid**) and name your startup.
  - Step inside your **walkable 3-tier Stardew Studio HQ** (Tier 1 Cozy Dorm Desk → Tier 2 Jacobs Makerspace Studio + Maya's Solar Auto-Bot → Tier 3 Downtown SkyDeck Penthouse with panoramic SF Bay & Golden Gate skyline).
  - Craft & tinker **12 Berkeley creations** on Workbenches, refine them on the **Jacobs 3D Printer (`×2.4`)** & **Haas Packaging Desk (`×3.4`)**, launch live at **Your Sproul Launch Booth**, level up your **9-skill 3D Printer Skill Tree**, survive the **boring 8:00 AM Evans Hall lecture**, run **Interactive Investor Pitches**, partner with local shops, out-craft rival **Chadwick Vance ("BlitzScale")**, and graduate at **Hearst Greek Theatre Demo Day** with a downloadable **Founder & Graduation Diploma PNG**.
- **6 Sandbox Mobility Modes**
  - **Walk / Sprint**, **Campus Scooter**, **Berkeley Bike**, **Pogo Stick** (hops over bushes, benches & Strawberry Creek), **Campanile Hang-Glider** (soar over rooftops), and **Spider-Bear** (web-swing onto building rooftops and parkour across campus).
- **4 Playable Pixel Arcade Minigames + Online Multiplayer Tag & Capture the Flag**
  - **Cal Tennis** (Hellman Courts), **Berkeley Soccer** (Witter Pitch), **Finals Week: The Great Seat Hunt** (Doe & Moffitt Libraries), and **Big Game vs. Stanford** (Memorial Stadium — win the Golden Stanford Axe for your Studio HQ!).
  - **Online Multiplayer Tag** & **5v5 Capture the Flag** (`?room=BEAR-XXXX` cross-tab BroadcastChannel + optional Firebase RTDB sync + AI backfill) with live sprint Energy drain and mid-match food/boba refueling.
- **Zero-Dependency Procedural Cozy Web Audio**
  - Daytime folk-marimba/harp BGM, twilight nocturne, Strawberry Creek ambiance, footsteps, UI blips, toy SFX, and hourly **Campanile Carillon** bell chimes.

---

## Quick Start

Requires **Node.js 18+**.

```bash
git clone https://github.com/tigerjpeg/berkeley-valley.git
cd berkeley-valley
npm install
npm run dev
```

Then open [http://localhost:5220](http://localhost:5220) in your browser.

### Production Build & Preview

```bash
npm run build
npm run preview
```

Preview serves the production `dist/` bundle on port `5221`.

---

## Controls

| Key / Input | Action |
|---|---|
| `W A S D` / Arrow Keys | Move (or mobile virtual thumbstick) |
| `Shift` | Sprint (or drop down from rooftops in Spider-Bear mode) |
| `E` | Interact / Talk / Enter Studio HQ / Shop / Minigame |
| `B` | Cycle Mobility Toys (Walk · Scooter · Bike · Pogo · Glider · Spider-Bear) |
| `Space` / Click | Stunt action (Pogo leap · Glider boost · Spider-Bear web-swing) |
| `1` – `9` | Select / eat hotbar items |
| `M` | Toggle Illustrated World Map (click landmarks for Bear Transit fast travel) |
| `J` | Open Founder Journal (Milestones · Skill Tree · Quests · 51 Friends · Landmarks) |
| `P` | Toggle Photo Mode (hides HUD) |
| `Esc` | Close active modal |

---

## Project Structure

```text
├── index.html                  # App entry & layered UI roots
├── vite.config.js              # Vite 6 dev (5220) & preview (5221) config
├── CONTRACT.md                 # World coordinates, building IDs & module contracts
├── styles/
│   └── stardew.css             # Wooden/parchment Stardew UI & mobile responsive styles
├── src/
│   ├── main.js                 # Game loop, scene switching & module integration
│   ├── config.js               # Map dimensions (200x140), tile enums & zones
│   ├── engine/
│   │   ├── camera.js           # Pixel-snapped smooth camera & zoom
│   │   └── input.js            # Keyboard, pointer & mobile touch input
│   ├── world/
│   │   ├── mapData.js          # 73 buildings, 11 landmarks, Memorial Glade oval & paths
│   │   └── studioInterior.js   # Walkable 3-tier Studio HQ interior map
│   ├── art/
│   │   ├── palette.js          # Pixel-art color ramps & drawing primitives
│   │   ├── tileset.js          # Auto-tiled terrain, Memorial Glade & animated creek
│   │   ├── buildings.js        # Building sprite dispatcher
│   │   ├── buildings/          # Modular photo-accurate pixel buildings (helpers, campusCore, campusOuter, downtownShops, southsideAndDorms)
│   │   ├── propsAndFlora.js    # Trees, poppies, micro-landmarks & Sproul Launch Booth
│   │   ├── renderer.js         # Y-sorted world renderer, dynamic night lightmap & FX
│   │   └── studioRenderer.js   # Walkable 3-tier Studio HQ interior renderer & trophies
│   ├── entities/
│   │   ├── spriteGen.js        # 16x32 pixel sprites, 48x48 portraits & mobility toys
│   │   ├── player.js           # Player physics, 6 mobility modes & rooftop parkour
│   │   ├── roster.js           # 50 UC Berkeley students + rival Chadwick Vance
│   │   ├── npcSystem.js        # Campus schedules, tabling, chatter & Sproul booth buzz
│   │   └── oskiAndWildlife.js  # Oski the Bear, squirrels, wild turkeys & Peregrine Falcons
│   ├── gameplay/
│   │   ├── state.js            # Game state, clock, weather, 35 food/boba items & save/load
│   │   ├── startup.js          # 3 majors, 12 blueprints, 9-skill tree, pitches & 5 milestones
│   │   ├── interactions.js     # Shops, classes, dorms, lore & minigame triggers
│   │   └── quests.js           # 12 Berkeley side quests tied to story milestones
│   ├── multiplayer/
│   │   └── onlineArena.js      # Online Tag & 5v5 Capture the Flag (BroadcastChannel / Firebase)
│   ├── minigames/
│   │   └── campusGames.js      # Cal Tennis, Berkeley Soccer, Finals Week & Big Game
│   ├── audio/
│   │   └── soundEngine.js      # Procedural Web Audio soundtrack, SFX & Campanile Carillon
│   └── ui/
│       ├── titleScreen.js      # Animated title plaque with Major & Startup picker
│       ├── hud.js              # Clock/GPA/Valuation plaque, E/V bars, hotbar & mobility bar
│       ├── dialogue.js         # Portraits, shops, workbenches, pitches, lobby & minigame modal
│       ├── worldMap.js         # Illustrated 200x140 parchment map & fast travel
│       └── journalAndDiploma.js# Milestones, Skill Tree, Friends, Sleep Ledger & Diploma PNG
└── tests/                      # Headless Playwright verification suites
```

---

## Contributing

Pull requests are warmly welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md) for how to add new Berkeley buildings, shops, NPCs, blueprints, or minigames.

## License

MIT — see [LICENSE](./LICENSE).
