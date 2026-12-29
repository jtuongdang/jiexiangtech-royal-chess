English | [Tiếng Việt](README.vi.md)

[Architecture](docs/ARCHITECTURE.md) · [Game rules](docs/GAME_RULES.md) · [Online setup](docs/ONLINE_DEPLOYMENT.md) · [Test report](docs/TEST_REPORT.md) · [Implementation status](docs/IMPLEMENTATION_STATUS.md)

# ChessMaster Royal Edition

> **A chess set worth sitting down at.** Marble boards, four AI levels and full game replay, on macOS, Windows and Linux.

[![Release](https://img.shields.io/github/v/release/jtuongdang/jiexiangtech-royal-chess)](https://github.com/jtuongdang/jiexiangtech-royal-chess/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/jtuongdang/jiexiangtech-royal-chess/ci.yml?label=CI)](https://github.com/jtuongdang/jiexiangtech-royal-chess/actions)
![Java 17](https://img.shields.io/badge/Java-17-e76f00)
![Swing](https://img.shields.io/badge/UI-Swing%20%2B%20Java2D-5382a1)
![AI levels: 4](https://img.shields.io/badge/AI%20levels-4-gold)
![License: all rights reserved](https://img.shields.io/badge/License-All%20rights%20reserved-lightgrey)

![A live match in the Royal Arena view](docs/screenshots/royal-focus-actual.png)

---

## Overview

ChessMaster is a desktop chess game built with Java. Play the computer, play a friend on the same machine, or meet one online by invite code. Your games stay in a local database, so you can close the app in the middle of a match and pick it up later with the clocks where you left them.

```
New game → choose a side, a time control and an AI level
  → Every move is checked by the rules engine and saved
  → Close the app: the clocks pause
  → Come back: resume, replay, analyse or export as PGN
```

---

## Showcase

| Home | Classic 2D board |
| :---: | :---: |
| ![Dashboard with quick play and recent games](docs/screenshots/dashboard.png) | ![Live match on the Classic 2D board](docs/screenshots/gameplay.png) |
| **Game history** | **Puzzles** |
| ![Searchable game history](docs/screenshots/history.png) | ![Mate-in-one puzzles](docs/screenshots/puzzles.png) |

---

## Features

- **Two views**: a classic flat board and the Royal Arena perspective; switch during a match
- **Four AI levels**, with optional Stockfish for expert play and analysis
- **Save and resume** after each move
- **History and replay**, position analysis, and PGN import and export
- **Online beta**: private 1v1 rooms with a 12-character invite code
- **Fair ratings**: games where you used a hint or undo do not count
- **Four mate-in-one puzzles**, local rankings and achievements
- **English and Vietnamese**

### AI levels

| Level | How it plays |
| --- | --- |
| Easy | Random legal moves |
| Medium | Minimax search |
| Hard | Minimax with alpha-beta pruning |
| Expert | Deeper, timed search that follows captures; uses Stockfish if you have it |

---

## Installation

Download the [latest release](https://github.com/jtuongdang/jiexiangtech-royal-chess/releases/latest). Java is included, except in the portable JAR.

| Platform | File | Start |
|---|---|---|
| macOS, Apple silicon | [DMG](https://github.com/jtuongdang/jiexiangtech-royal-chess/releases/latest/download/royal-chess-macos-arm64.dmg) or [ZIP](https://github.com/jtuongdang/jiexiangtech-royal-chess/releases/latest/download/royal-chess-macos-arm64.zip) | Move `ChessMaster Royal.app` to Applications |
| Windows x64 | [ZIP](https://github.com/jtuongdang/jiexiangtech-royal-chess/releases/latest/download/royal-chess-windows-x64.zip) | Extract, then run `ChessMasterRoyal.exe` |
| Linux x86_64 | [Archive](https://github.com/jtuongdang/jiexiangtech-royal-chess/releases/latest/download/royal-chess-linux-x86_64.tar.gz) | Extract, then run `ChessMasterRoyal/bin/ChessMasterRoyal` |
| Any system with Java 17+ | Portable JAR on the release page | `java -jar royal-chess-1.3.0-all.jar` |

The macOS app is not notarized by Apple, so macOS may block it the first time you open it.

### Add Stockfish (optional)

Install [Stockfish](https://github.com/official-stockfish/Stockfish) and make sure `stockfish` is on your `PATH`, or point to it:

```sh
export CHESSMASTER_STOCKFISH=/path/to/stockfish
```

Without it, the built-in engine is used.

---

## Build from source

You need JDK 17 and Maven.

```sh
git clone https://github.com/jtuongdang/jiexiangtech-royal-chess.git
cd jiexiangtech-royal-chess
mvn clean verify
scripts/run.sh
```

On Windows, run `scripts\run.bat` after Maven finishes.

Build a native app on the system you are targeting:

| System | Command |
| --- | --- |
| macOS app | `scripts/package-macos.sh dist/macos-arm64 app-image` |
| macOS DMG | `scripts/package-macos.sh dist/macos-arm64 dmg` |
| Windows (PowerShell) | `./scripts/package-desktop.ps1 -Destination dist/windows` |
| Linux | `scripts/package-linux.sh dist/linux app-image` |

---

## Testing

`mvn clean verify` runs the test suite. Version 1.3.0 passed all 39 tests, including the MongoDB tests, and CI runs on macOS, Windows and Linux.

The rules engine is also checked by counting every position reachable from the starting board:

| Depth | Positions |
| ---: | ---: |
| 1 | 20 |
| 2 | 400 |
| 3 | 8,902 |
| 4 | 197,281 |

---

## Architecture

```mermaid
flowchart LR
    Desktop["Desktop app"] --> Application["Game sessions"]
    Desktop --> Infrastructure["Storage and AI"]
    Infrastructure --> Application
    Application --> Domain["Chess rules"]
    Infrastructure --> SQLite[("SQLite")]
    Infrastructure -. optional .-> Stockfish["Stockfish"]
    Desktop -. online .-> Server["Room server"]
    Server --> Domain
    Server --> Mongo[("MongoDB")]
```

## File structure

```
jiexiangtech-royal-chess/
├── chess-domain/            # Rules, positions, notation and clocks
├── chess-application/       # Accounts, sessions and puzzles
├── chess-infrastructure/    # SQLite storage and AI engines
├── chess-desktop/           # Swing interface and artwork
├── chess-online-protocol/   # Messages shared by app and server
├── chess-server/            # Online rooms, WebSocket and MongoDB
├── scripts/                 # Build, run and package
└── docs/                    # Architecture, rules, tests and design
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Online play takes about a minute to connect | The free server was asleep | Wait and try again |
| You cannot create an online room | Creating a room needs an organizer key | Ask the organizer for a room code and join instead |
| `run.sh` asks you to build first | There is no JAR yet | Run `mvn clean verify` |

**Known limit:** some rare dead positions are not recognised as draws. See [Implementation status](docs/IMPLEMENTATION_STATUS.md).

## License

© 2026 JIEXIANGTECH (杰祥科技). All rights reserved. You may view the source and play the official releases for personal, non-commercial use. Reusing the code, artwork or branding needs written permission. See [LICENSE](LICENSE) and [third-party notices](THIRD_PARTY.md).
