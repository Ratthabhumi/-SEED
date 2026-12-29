# -SEED เมล็ดพันธุ์แห่งอารยธรรม

A browser game in which one civilisation goes from stone tools to space in a single run. You move, your weapons fire on their own, and each level lets you pick one of three technologies. A short text code, the seed, decides the whole world, so anyone with the same seed and game version gets the same one.

> **Status: in development, version 0.2.0-dev.** Playable from source. There is no public release yet. Performance at 1080p and approval by human players are still open.

![Stone Age combat: a hunter surrounded by enemies, with health at the bottom left and the goals for the next age at the top right](docs/screenshots/combat.jpg)

| Choosing a technology | The technology tree |
|---|---|
| ![Three technology cards to choose from](docs/screenshots/technology-choice.jpg) | ![The technology tree for this run](docs/screenshots/technology-tree.jpg) |

*Screenshots from the current `main` branch, seed `EPOCH-A7F2-K19X`.*

## Contents

[How it plays](#how-it-plays) · [Run it](#run-it) · [Architecture](#architecture) · [Tests](#tests) · [Status](#what-is-done-and-what-is-not) · [AI assistance](#ai-assistance) · [License](#license)

## How it plays

Defeat enemies, collect knowledge, choose technologies, and meet the goal for your age to move on. The ages are Stone, Bronze, Iron, Industrial, Atomic and Space. After Space, the run continues in new worlds until you die.

There are four starting groups (Hunters, Engineers, Resonant and Sentinels), and the text is in English and Thai.

| Input | Action |
|---|---|
| WASD or arrow keys | Move |
| Space while moving | Dash |
| 1, 2, 3 or click | Choose a technology |
| F | Group ability |
| T | Technology map |
| Esc | Pause |
| F3 | Performance overlay |

## Run it

You need Node.js 22 or later.

```bash
npm install
npm run dev        # then open http://localhost:5173
```

`npm run build` writes the finished game to `dist/`, and `npm run zip` packs it for itch.io ([release steps](docs/ITCH_RELEASE.md)).

## Architecture

```mermaid
flowchart LR
    seed["Seed code"] --> streams["Separate random streams<br>terrain, technology, enemies"]
    streams --> sim["RunSimulation<br>plain TypeScript, 60 steps per second"]
    content["Content data<br>enemies, biomes, ages"] --> sim
    input["Keyboard and mouse"] -->|InputFrame| sim
    sim -->|SimEvent and state| phaser["Phaser scenes<br>drawing and sound"]
```

- **The game rules know nothing about the screen.** `src/core/` does not import Phaser, so tests can run whole games without a browser.
- **Each system has its own random stream.** Changing how something looks cannot move a mountain in someone's saved seed.
- **The simulation uses a fixed time step**, so the same seed and the same input give the same result on a fast or slow computer.

| Folder | Contents |
|---|---|
| `src/core/` | Rules: world, technology, combat, progress, saves |
| `src/content/` | Numbers and definitions used for balancing |
| `src/game/` | Phaser scenes, input and sound |
| `src/i18n/` | English and Thai text |
| `docs/ADR/` | Records of technical decisions |

More detail: [architecture](docs/ARCHITECTURE.md), [world generation](docs/PROCEDURAL_GENERATION.md), [game design](docs/GAME_DESIGN.md).

**Built with** TypeScript, Phaser 4, Vite, Vitest and Playwright.

## Tests

```bash
npm run check           # types, unit tests, licence check and build
npm run test:e2e        # browser tests, after a build
npm run release:verify  # checks the release package
```

On 29 December 2026, `npm run check` passed on `main` with 556 tests. They include fixed seeds with known results, 300 random seeds, and a replay check that compares two runs step by step. GitHub Actions runs the checks on Node.js 22 and 24, and the browser tests in Chromium.

`npm run qa:human` starts a guided session for a human player and saves a report on your computer. Raw reports are not committed.

## What is done and what is not

| Part | State |
|---|---|
| Six ages, bosses, technology tree and new worlds after Space | Implemented |
| Same seed gives the same world and result | Implemented and tested |
| English and Thai text | Implemented, and a test checks that both have the same entries |
| Smooth play at 1080p on integrated graphics | Not met: the last strict test passed 12 of 24 conditions ([report](docs/V37_READINESS.md)) |
| Full character animation | Not done. Characters use a few painted poses |
| Approval of the art and feel by human players | Open |
| Public release | Planned |

## AI assistance

The code, text and balance values were written with AI coding tools and reviewed by me. The painted characters, enemies, weapons and ground were generated with OpenAI's image model. Their prompts and sources are recorded in [`docs/art/GENERATION_RECORD.json`](docs/art/GENERATION_RECORD.json).

The game does not use AI while it runs. Worlds come from its own seeded algorithms, and the sound effects are made in code.

## License

[MIT](LICENSE). Third-party software and fonts are listed in [CREDITS.md](CREDITS.md).
