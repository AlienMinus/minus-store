# Minus Store — Pixelatte Arcade Edition

A retro 8-bit **Pixelatte Light Theme** project showcase and playable browser arcade built with **Flask**, **Jinja2**, **Waitress**, **HTML5 Canvas**, and the **Web Audio API**. Zero database required — all store metadata, social links, and project entries are managed directly via JSON files.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Routes & Templates](#routes--templates)
- [Arcade Game Engines](#arcade-game-engines)
- [Web Audio 8-Bit Synthesizer & UI](#web-audio-8-bit-synthesizer--ui)
- [Design System (Pixelatte Light)](#design-system-pixelatte-light)
- [JSON Content Management](#json-content-management)
- [Running Locally & Production](#running-locally--production)

---

## Features

- **Pixelatte Light Aesthetic**: Game Boy-inspired cream canvas (`#eae6d9`), vintage ink borders (`#1f1d16`), `0px` border radius everywhere, hard offset pixel drop-shadows, and subtle pixel grid + dot-dither background overlays.
- **Live Arcade Topbar HUD**: Real-time `DATE`, `DAY`, and `TIME` digital clock (`#arcadeClockHud`), direct navigation to the Arcade room (`/arcade`), and a persistent 8-bit Web Audio SFX toggle (`ON`/`OFF`).
- **Interactive Hero Dino Runner**: Playable `560×240` pixel Dino Runner cabinet embedded directly in the home hero section with Space/Up/Click jumping, cacti obstacles, moving clouds, speed ramping, and `localStorage` high score tracking.
- **Stage Select Catalog (`/`)**:
  - Instant search (`q` query parameter) with keyboard shortcut `/` to focus and `Esc` to blur.
  - Dynamic category tag filters (`category` query parameter) derived automatically from project tags.
  - Automatic separation into **Featured Showcase** and **All Cartridges** grids.
- **Project Detail Cabinets (`/project/<slug>`)**:
  - Dedicated project briefing layout with icon bezel (`icon_image`, built-in SVG icon, or fallback initial), CRT preview screen (`demo_image`), tech badges, and inventory tags.
  - Direct **Live Demo** launch button and **GitDiagram** architecture diagram links (both in the hero actions and sidebar).
  - Automatic matching of up to 3 related projects sharing overlapping tags.
- **Dedicated Retro Arcade Room (`/arcade`)**:
  - 7 playable 8-bit game cartridges rendered as interactive cards with genre badges, FPS badges, tags, and synced `localStorage` high scores.
  - Clicking **PLAY GAME** mounts the selected game inside a unified **Retro Arcade Modal Cabinet** (`640×340` CRT canvas with scanlines, on-screen D-pad, `FIRE / ACTION`, `RESTART`, and full keyboard support).
- **Zero-Database Content**: Store bio, computed stats, social links, and project catalog all live in `static/data/`.
- **Custom 404 Screen**: Arcade-styled `"GAME OVER"` error page with lobby reset action.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python, Flask (`>=3.0,<4.0`) |
| **WSGI Server** | Waitress (`>=3.0,<4.0`) |
| **Templating** | Jinja2 (`base.html`, `index.html`, `project.html`, `arcade.html`, `404.html`, `_card.html`) |
| **Frontend & Games** | Vanilla JavaScript (ES6+), HTML5 Canvas 2D, Web Audio API |
| **Styling** | Vanilla CSS (`static/css/style.css`) with CSS custom properties |
| **Typography** | Google Fonts — `Pixelify Sans`, `Press Start 2P`, `Roboto Mono`, `Plus Jakarta Sans`, `Silkscreen` |
| **Data Layer** | Static JSON (`static/data/about.json`, `projects.json`, `links.json`) |

---

## Project Structure

```text
minus-store/
├── app.py                        # Flask application, routes, filtering, stats computation & 404 handler
├── requirements.txt              # Python dependencies (Flask, waitress)
├── README.md                     # Project documentation
├── games/                        # Standalone modular 8-bit game engines & documentation
│   ├── README.md                 # Game engine API & catalog documentation
│   ├── snake.js                  # Retro Snake engine (window.SnakeGame)
│   ├── breaker.js                # Brick Breaker engine (window.BreakerGame)
│   ├── defender.js               # Space Defender engine (window.DefenderGame)
│   ├── dino.js                   # Dino Runner engine (window.DinoGame)
│   ├── pong.js                   # Pixel Pong engine (window.PongGame)
│   ├── racer.js                  # Pixel Racer engine (window.RacerGame)
│   └── tetris.js                 # Block Stacker / Tetris engine (window.TetrisGame)
├── templates/
│   ├── base.html                 # Shared layout, Pixelatte overlays, live clock HUD, nav & footer
│   ├── index.html                # Storefront home: hero Dino Runner, search/filter toolbar & grids
│   ├── _card.html                # Reusable project cartridge card partial
│   ├── project.html              # Project detail page with CRT demo, GitDiagram links & related grid
│   ├── arcade.html               # Retro Arcade gallery (7 game cards) & pop-up modal cabinet
│   ├── 404.html                  # Arcade "GAME OVER" 404 page
│   └── icons/                    # Inline SVG fallback icons (bot, calendar, cpu, spark, store, terminal)
└── static/
    ├── favicon.ico
    ├── css/
    │   └── style.css             # Complete Pixelatte Light stylesheet & responsive breakpoints
    ├── data/
    │   ├── about.json            # Store name, owner, tagline, description, version
    │   ├── links.json            # Social & contact links (GitHub, Portfolio, Email, LinkedIn, Instagram)
    │   └── projects.json         # Project catalog items (10 configured projects)
    ├── icons/                    # Project PNG icons & favicon.png
    └── js/
        ├── app.js                # Web Audio SFX, live clock, hero Dino Runner & modal cabinet controller
        └── games/                # Browser-served copies of the 7 modular game engines
            ├── snake.js
            ├── breaker.js
            ├── defender.js
            ├── dino.js
            ├── pong.js
            ├── racer.js
            └── tetris.js
```

> **Note:** Both [`games/`](games/) (root reference/archive) and [`static/js/games/`](static/js/games/) (served by Flask `url_for('static', ...)` in `templates/arcade.html`) contain identical copies of all 7 modular game scripts. Update both when modifying a game engine.

---

## Routes & Templates

Defined in [`app.py`](app.py):

| Route / Handler | Function | Description |
|---|---|---|
| `GET /` | `index()` | Filters projects by optional `q` (matches `name`, `title`, `tagline`, `description`, `technologies`, `techStack`, `tags`) and `category` (tag filter). Splits matches into `featured` and `regular` lists and renders `index.html`. |
| `GET /project/<slug>` | `project_detail(slug)` | Looks up a project by `slug` or `id` (returns `404` if missing), computes up to 3 `related` projects with overlapping `tags`, and renders `project.html`. |
| `GET /arcade` | `arcade()` | Passes the 7-item `ARCADE_GAMES` metadata list (`id`, `cartridge`, `genre`, `icon`, `title`, `tagline`, `tags`, `color`, `hi_default`, `controls`) to `arcade.html`. |
| `404 Error` | `not_found(_)` | Renders `404.html` with HTTP status `404`. |

A Flask `@app.context_processor` (`inject_globals`) injects `store_about` (with dynamically recalculated `stats.projects`, `stats.categories`, and `stats.technologies` counts from `projects.json`) and `store_links` into all templates.

---

## Arcade Game Engines

All 7 arcade games in `static/js/games/` (and `games/`) share a uniform factory interface:

```javascript
const game = window.<GameName>(canvas, audioApi);
// Returned controller API:
// - name: string                  Display title for modal marquee
// - start(): void                 Resets state and starts game loop
// - stop(): void                  Halts game loop
// - tick(timestamp): object       Advances simulation & renders frame;
//                                 returns { score, hiScore, isGameOver, isRunning, customMsg? }
// - handleInput(key): void        Processes keyboard or D-Pad input strings
```

### Included Cartridges (`/arcade`)

| # | Game | Module (`window.*`) | Controls | Key Mechanics & `localStorage` Key |
|---|---|---|---|---|
| `#01` | **Retro Snake** | `SnakeGame` | `Arrows` / `WASD` | `32×17` grid (`CELL = 20`), apple spawning, dynamic speed ramp (`120ms` down to `60ms`), self/wall collision (`minus_snake_hi`, default `250`). |
| `#02` | **Brick Breaker** | `BreakerGame` | `Left`/`Right` or `A`/`D`, `Space`/`Up` to launch | `4×10` colored brick rows (`40/30/20/10` pts), angle deflection off paddle, automatic level respawn on clear (`minus_breaker_hi`, default `400`). |
| `#03` | **Space Defender** | `DefenderGame` | `Left`/`Right` or `A`/`D`, `Space`/`Up` to fire | `3×8` invader & squid formation (max 3 active player lasers), stepped descent & wave acceleration (`minus_defender_hi`, default `600`). |
| `#04` | **Dino Runner** | `DinoGame` | `Space` / `Up` to jump | Gravity/jump physics, randomized `tall` & `cluster` cacti, parallax clouds, milestone chimes every 100 pts (`minus_dino_hi`, default `500`). |
| `#05` | **Pixel Pong** | `PongGame` | `Up`/`Down` or `W`/`S` | `1P vs CPU` AI paddle, speed-scaling ball deflection, rally counter, first to `7` points wins (`minus_pong_hi`, default rally `12`). |
| `#06` | **Pixel Racer** | `RacerGame` | `Left`/`Right` or `A`/`D`, `Up`/`Space`/`W` for nitro | 3-lane highway traffic dodge, `+150` fuel/coin pickups, distance scoring & speed ramp (`minus_racer_hi`, default `850`). |
| `#07` | **Block Stacker** | `TetrisGame` | `Left`/`Right` (`A`/`D`), `Up`/`Space`/`W` rotate, `Down`/`S` drop | `10×20` playfield, 7 classic tetrominoes (`I, O, T, S, Z, J, L`), next-piece preview box, multi-line clear scoring (`minus_tetris_hi`, default `1200`). |

Additionally, [`static/js/app.js`](static/js/app.js) runs an inline `initDinoRunner()` controller dedicated to the home page hero cabinet (`#dinoCanvas`, `560×240`, sharing the `minus_dino_hi` key).

---

## Web Audio 8-Bit Synthesizer & UI

[`static/js/app.js`](static/js/app.js) wraps all interactive behavior in an IIFE:

- **Live Clock (`initLiveClock`)**: Updates `#hudDate` (`DD MMM YYYY`), `#hudDay` (`SUN`–`SAT`), and `#hudTime` (`HH:MM:SS`) every `1000ms`.
- **8-Bit Sound Synthesizer**: Uses `AudioContext` / `webkitAudioContext` oscillators with no external audio assets:
  - `playBeep(frequency, duration, type, vol)` — UI hover/click tones, jumps, collisions, milestone chimes.
  - `playCoinSound()` — Classic B5 (`987.77 Hz`) -> E6 (`1318.51 Hz`) arcade coin sound for project launch, GitDiagram actions, card opens, and new high scores.
  - `playStartChime()` — 4-note triangle arpeggio (`330, 392, 494, 659 Hz`) when starting an arcade cabinet game.
  - SFX preference is persisted in `localStorage` under `minus_arcade_sfx`.
- **Modal Cabinet Controller (`initArcadeHub`)**: Manages `#arcadeModalBackdrop`, card high-score syncing, `document`-delegated `.arcade-play-trigger-btn` launches, on-screen D-pad touch/mouse events, `Esc`/backdrop closing, and keyboard routing while a modal is active.

---

## Design System (Pixelatte Light)

Defined in [`static/css/style.css`](static/css/style.css):

- **Core Surfaces**: `--bg-primary: #eae6d9`, `--bg-surface: #f7f4ea`, `--bg-surface-elevated: #ffffff`, `--glass-border: #1f1d16`
- **Accents & Ink**: `--text-primary: #1f1d16`, `--text-secondary: #007769`, `--text-muted: #a84200`, `--accent-gold: #f59e0b`, `--accent-rose: #c90057`, `--accent-emerald: #008744`
- **Pixel Constraints**: Global `* { border-radius: 0px !important; }`, hard offset shadows (`3px 3px 0px #1f1d16` up to `12px 12px 0px #1f1d16`), fixed `24px` grid overlay, and `12px` radial dither overlay.
- **Responsive Breakpoint**: Adapts layout, stacks hero/detail grids, and hides `#arcadeClockHud` below `900px` viewport width.

---

## JSON Content Management

Edit the JSON files in `static/data/` without modifying Python code:

1. **`static/data/about.json`**:
   - Controls `name`, `owner`, `tagline`, `description`, and `version`.
   - Note: `stats.projects`, `stats.categories`, and `stats.technologies` are dynamically recalculated at runtime by `get_store_data()` from `projects.json`.
2. **`static/data/links.json`**:
   - Stores footer links: `github`, `portfolio`, `email`, and optional `linkedin` and `instagram`.
3. **`static/data/projects.json`**:
   - Array of project objects. Supported fields:
     - Core: `id`, `slug`, `title` (or `name`), `tagline`, `description`, `long_description`
     - Visuals: `icon_image` (path/URL for project detail page), `demo_image` (card & CRT screenshot preview), `icon` (path/URL or built-in SVG key: `bot`, `calendar`, `cpu`, `spark`, `store`, `terminal`), `accent`
     - Metadata: `status`, `featured` (`true`/`false`), `version`, `updated`, `techStack` (or `technologies`), `tags`, `features`
     - Links: `links.github`, `links.demo`, `links.gitdiagram` (rendered as `GIT DIAGRAM ↗` button on `project.html`)

---

## Running Locally & Production

### Prerequisites

- Python 3.10+ (Flask `>=3.0,<4.0` and Waitress `>=3.0,<4.0`)

### Setup & Development Server

```bash
python -m venv .venv

# Windows (PowerShell / CMD)
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
python app.py
```

Flask debug server runs at `http://127.0.0.1:5000`.

### Production Server (Waitress)

```bash
waitress-serve --listen=0.0.0.0:8000 app:app
```

Open `http://127.0.0.1:8000`.
