# Dackelstapler: a living 3D twin for every location (Track 01 - Synera)

Made for the **Industrial Agents Hackathon 2026** by Manage&More (UnternehmerTUM).

<img width="651" height="249" alt="image" src="https://github.com/user-attachments/assets/11c19bb3-1f6a-4954-985d-fb0ce2f75c39" />

## Demo video
https://youtu.be/YiwUErd8-4M

---

## What is Dackelstapler?

You walk into an office complex or a factory hall and have no idea where to go. Outdoors we solved this long ago: type where you want to be, and a map shows the way. Indoors, floor plans are PDFs, machines live in spreadsheets, and the one person who knows where the 3D printer is has gone home.

**Dackelstapler gives any building its own map you can talk to.** Feed it a floor plan and it learns the building. Then anyone can just ask:

- **Find:** *"Where is the 3D printer?"*
- **Route:** *"How do I get from the lobby to the CNC mill on floor 2 without stairs?"*
- **Edit:** *"Add a door between rooms 2.03 and 2.04."*
- **React:** *"The east lift is closed for maintenance. What changes?"*

A factory hall is a building that never stops changing: machines move, aisles get blocked, deliveries arrive every hour. Dackelstapler keeps a live 3D twin in sync with those changes, and answers the people who need it, such as service technicians, forklift drivers, logistics staff, wheelchair users and facility managers.

> Dackelstapler was called *SiteTwin* (and briefly *Dackel*) during development. You will still see those names in some environment variables, the bundle ID and older docs.

## Highlights

- **Talk to the building.** A Claude agent answers in German or English, by text or voice (ElevenLabs speech-to-text and text-to-speech, with a Web Speech fallback). Every fact, distance and route comes from deterministic tools, never from the model's imagination.
- **Live 3D twin.** Multi-floor buildings rendered with React Three Fiber: explode the floors, watch animated routes go around corners and through lifts and stairs, see machines, closures and deliveries as they change.
- **Correct routing.** One deterministic core (`core/`) models rooms, doors, corridors, stairs and lifts. It supports step-free routing, door-width limits, forklift routes, closed elements, waypoints and "what is reachable from here".
- **Edit the world.** Close or reopen a lift, move a machine, add a door, log a delivery, book a room. All changes land in a feed and timeline, and open clients update live over WebSocket.
- **Phone capture.** Photograph a delivery next to a printed ArUco marker, and Dackelstapler measures it, builds a 3D model, checks it against the declared size and tells you whether it fits through the doors on its route. Scan a room on video and Dackelstapler overlays the Gaussian splat on the plan and reports where the walls deviate.
- **Build a building from floor plans.** Upload PNG/JPG/PDF plans (several storeys at once) and Claude vision extracts rooms, doors, stairs and lifts. Plans of one storey are stitched, storeys are stacked and linked, and you review the result before saving.
- **Offline iOS app.** A Capacitor build bundles 66 sites, a TypeScript router that matches the Python one, persistent local state and a rule-based assistant. It works in airplane mode with no server.
- **Benchmarked.** A tool-using Claude agent answers the hackathon's benchmark questions with one command and reproduces every train and dev answer when given the right ids.

## Architecture

```
                 ┌────────────────────────────────────────────────────┐
                 │  web/  React + TypeScript + Vite + Capacitor (iOS) │
                 │  map · 3D twin · chat · capture · bookings · feed  │
                 └───────────────┬────────────────────────┬───────────┘
                  REST / SSE / WebSocket              local mode (offline)
                                 │                  TypeScript router + IndexedDB
                 ┌───────────────▼───────────────┐
                 │  server/  FastAPI             │
                 │  sites · routes · state ·     │
                 │  events · bookings · voice ·  │
                 │  floor-plan import · stitch   │
                 └───┬───────────┬───────────┬───┘
                     │           │           │
         ┌───────────▼──┐  ┌─────▼─────┐  ┌──▼──────────────┐
         │ agent/       │  │ capture/  │  │ core/           │
         │ chat agent + │  │ photo →   │  │ building map,   │
         │ benchmark    │  │ 3D → fit  │  │ router, geometry│
         │ agent (Claude│  │ checks,   │  │ reachability,   │
         │ tool use)    │  │ room scans│  │ solvers         │
         └──────┬───────┘  └───────────┘  └────────▲────────┘
                └──────── every answer comes from ─┘
```

| Directory | What lives there |
|---|---|
| [core/](core/) | The deterministic engine: `BuildingMap` (graph of spaces, openings, stairs, lifts), geometry helpers (areas, centroids, room above/below, shared walls, footprint fit), reachability, and the solvers for the benchmark question kinds. |
| [agent/](agent/) | `chat.py` and `tools.py` / `prompts.py` power the in-app assistant (streaming over SSE). `answer.py` is the benchmark agent. Both are Claude tool-use loops over `core/`. |
| [server/](server/) | FastAPI app: sites, routes, closures, assets, deliveries, bookings, events, geocoding, voice, floor-plan vision (`floorplan.py`), multi-image stitching (`stitch.py`), SQLite persistence. `production.py` serves the built frontend for deployment. |
| [capture/](capture/) | Phone capture pipeline: ArUco marker detection and measurement, image-to-3D (fal.ai, with a textured procedural fallback), dimension and door-fit checks, room alignment, Gaussian-splat jobs (optionally on Modal GPUs). |
| [web/](web/) | The React app: map (MapLibre + deck.gl), 3D twin (three.js / R3F, Spark for splats), chat, capture, bookings, plus the offline `local/` provider and the iOS project. |
| [benchmark/](benchmark/) | `run_benchmark` entry point plus the kit's evaluation and scoring code. |
| [starter_agent/](starter_agent/) | The organizers' starter kit (route cost model, starter agent, viewer), kept as the base `core/` extends. |
| [data/](data/) | The kit's buildings (`train`, `dev`, `test`), the `manifest.csv` and `sites.json` catalogue for the app. |
| [scripts/](scripts/) | Geocoding of sites, demo-event seeding, mobile data export, printable marker. |
| [docs/](docs/) | Integration contract, integration status, local-first iOS plan, TestFlight guide. |
| [tests/](tests/) | Python test suite (core, server, capture, stitching, benchmark). `web/tests/` holds the TypeScript tests. |
| [SUBMISSION/](SUBMISSION/) | `BENCHMARK.md` and `answers.json` for the hackathon submission. |

### Routing model

Routes follow the judges' rules (kit 1.1.0):

- Walking is door to door, 15 cm off the walls, around corners and never through them.
- Stairs cost 2 m per metre climbed. A lift costs 15 m plus 1 m per metre of height.
- Walking routes never leave the building and re-enter. Closed elements are never used.
- A route to an item or room type ends in the nearest room that holds or matches it.
- Forklifts use only openings of at least 3 m, with no stairs or lifts. Production bays (`production_zone`, `assembly_zone`, `additive_zone`) can be a destination but are never driven through. Which halls count as bays is an assumption.
- If no route exists under the rules, the answer says so.

## Getting started

### Requirements

- [uv](https://docs.astral.sh/uv/) (installs Python 3.12 or later if needed)
- Node.js 24 (for the web app)
- An [Anthropic API key](https://console.anthropic.com/) for chat, floor-plan vision and the benchmark agent. Everything else is optional.

### Configure

```sh
cp .env.example .env   # then fill in the keys
```

| Variable | Used for | Without it |
|---|---|---|
| `ANTHROPIC_API_KEY` | Chat agent, floor-plan vision, photo analysis, benchmark agent | A rule-based fallback handles basic chat. Plan upload and the benchmark agent need it. |
| `FAL_KEY` | Image-to-3D for delivery capture | A measured, textured crate/pallet model is used |
| `MODAL_TOKEN_ID`, `MODAL_TOKEN_SECRET` | GPU Gaussian-splat reconstruction of room videos | A labelled procedural demo scan is used |
| `ELEVENLABS_API_KEY`, `ELEVENLABS_VOICE_ID` | Speech-to-text and text-to-speech | The browser's Web Speech API |
| `VITE_MAPTILER_KEY` | Map tiles | Map tiles may not load |

Models can be changed with `SITETWIN_CHAT_MODEL`, `SITETWIN_VISION_MODEL` and `BENCHMARK_MODEL` (default `claude-opus-5-5`). Set `SITETWIN_STORAGE` to point the backend at another storage directory, for example for an isolated demo.

### Run the app locally

```sh
# 1. backend
uv sync
uv run uvicorn server.main:app --reload --port 8000

# 2. frontend (in a second terminal)
cd web
npm install
npm run dev
```

Open the URL Vite prints. For a phone on the same Wi-Fi, use Vite's network URL; the capture page shows a QR code for it. Set `SITETWIN_API_URL=http://localhost:8011` before starting Vite if the backend runs on another port.

For a week of demo events, run `uv run python scripts/seed_demo_events.py` (`--reset` replaces the existing event history of the hero site, so only use it on purpose).

### A two-minute tour

1. Search the map for **Fertigung Ost 27** and enter it.
2. Ask *"Take me to Quality lab 0.21 without stairs."* The route uses the office lift.
3. Say *"Close the office lift"*, watch the route become blocked, then *"Reopen the office lift."*
4. Open **Rooms**, search availability and book a room. A second tab shows the booking live.
5. Open the capture page, pick **Use a sample photo**, then **Measure & check** to see a delivery appear in the twin.
6. In **Room scan**, pick a room and submit without a file to see the demo scan and its wall deviations.
7. Use **Add Location**, upload a building JSON or floor plans, review the layout and confirm.

### Offline iOS app

The same React UI ships as a self-contained Capacitor app. Data and routing run on the device, so it works without a server.

```sh
cd web
npm ci
npm run test:local     # regenerates Python routing cases and checks the TS router against them
npm run build:local
npm run preview        # try local mode in the browser
npm run ios:archive    # build the Xcode archive
```

The local assistant is rule-based, not an LLM, and deliveries use entered dimensions. See [docs/LOCAL_FIRST_IOS_PLAN.md](docs/LOCAL_FIRST_IOS_PLAN.md) and [docs/TESTFLIGHT.md](docs/TESTFLIGHT.md) for scope, limits and the TestFlight upload.

### Deploy

The [Dockerfile](Dockerfile) builds the frontend and serves it from the FastAPI app (`server.production:app`). [railway.toml](railway.toml) is set up for Railway with `/api/health` as the health check. Mount a volume at `/data` (`SITETWIN_STORAGE`) to keep sites, events and uploads.

## Benchmark

A Claude agent answers every benchmark question with tool use over the deterministic core. One call per building:

```sh
uv run run_benchmark <building_dir> [answers.json]
```

`answers.json` is a list of `{"question_id": ..., "answer": ...}` entries, with the answer ending in `Answer: <value>`. The default output is `SUBMISSION/answers.json`. Our submission for the 145 test questions is one call per folder in `data/test`, for example `uv run run_benchmark data/test/swiss-2`.

On the dev buildings we checked, all answers were correct apart from one question whose room name appears on three rooms of the same floor. With the ids from the kit's answers, the tools reproduce every train and dev answer (`tests/test_benchmark_run.py`). Details, the tool list and per-building results are in [SUBMISSION/BENCHMARK.md](SUBMISSION/BENCHMARK.md).

## Tests

```sh
uv run pytest -q          # Python: core, server, capture, stitching, benchmark (no API calls)
cd web
npm run lint
npm run build             # type-checks, then builds
npm run test:local        # TypeScript router, storage, edits, assistant
```

## Team

Lars Knittler, Julius Mainzer, Franciszek Piechocki and Lukas Prazuch.
