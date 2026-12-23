<h1 align="center">AI-Chess</h1>
<p align="center"><b>A chess teacher that proves its reasons, and says so when it has none.</b></p>

> **Showcase repository.** This page describes the project and how it is built. The source
> code is kept private and is not published here.

![An explanation of a move](screenshots/explain-dark.jpg)

---

## The problem

A chess engine tells you which move is best. It does not tell you why. Language models give
fluent reasons, but often false ones. A player without a coach is left with a number or a guess.

## The approach

AI-Chess runs fully on one computer and uses no language model. It writes a reason only when a
check has passed: a fact on the board, an engine line, an exact endgame table, a count of master
games, or a credited opening text. When nothing passes, the page says that no reason was found.

## What it teaches

| Part | Content |
|---|---|
| Openings | 3,865 named lines in 113 opening families, each move with its reason and both sides' plans |
| Middlegames | 92 lessons: 32 pawn structures, plans, tactics and mating patterns |
| Endgames | 225 lessons. All 145 material types up to five pieces have exact answers; 80 larger ones use the engine |
| Any position | Why the best move is best, why the others are worse, what each side threatens |
| Surprise moves | Risky moves that are hard to answer, the traps they set, and the correct reply |
| Training | Puzzles, an opening trainer and daily tasks, all built from the player's own finished games |

It is made for study. It must never be used during a live game.

## Screenshots

**Lessons in groups.** The Sicilian is one title with 400 lines inside.

![Openings in groups](screenshots/openings-light.jpg)

**Move by move.** Every move of a line has its reason.

![A lesson](screenshots/lesson-dark.jpg)

**Honest gaps.** 54 of 7,982 opening moves have no proven reason, and each one is marked.

![A move without a reason](screenshots/no-reason-dark.jpg)

**Exact endgames.** Known techniques, example positions and practice.

![An endgame lesson](screenshots/endgame-light.jpg)

## Architecture

```mermaid
flowchart LR
    ui["Browser page"] --> srv["Local server<br/>(Python)"]
    srv --> why["Reasons<br/>board facts, tactics, structures"]
    srv --> les["Lessons<br/>openings, middlegames, endgames"]
    srv --> tr["Training<br/>puzzles, openings, weaknesses"]
    why --> eng["Stockfish 19 and Lc0"]
    tr --> eng
    les --> lib[("Master games, puzzles,<br/>Syzygy tables")]
```

More detail: [docs/architecture.md](docs/architecture.md)

## Technology

| Area | Used |
|---|---|
| Language | Python 3.14, plain JavaScript, HTML and CSS |
| Engines | Stockfish 19, Lc0 0.32.1 with the BT4 network on the graphics card |
| Data | 2.19 million master games, the Lichess puzzle set, Syzygy tables up to five pieces, all in local files |
| Machine learning | A small model that estimates how people really reply, tested on games it has not seen |
| Art | Pieces and boards modelled in Blender; colours from Sanzo Wada's combinations 321 and 243 |

## Testing

| Checks | Result on 23 December 2026 |
|---|---|
| Teacher tests | 173 passed |
| Board server checks | 21 passed |

**Known limit:** "wins a pawn" can be wrong in close positions where the pawn comes back later.
One check failed this way in 1 of 7 repeated runs.

## Credits

- Engines: [Stockfish](https://stockfishchess.org) and [Leela Chess Zero](https://lczero.org)
- Puzzles, broadcast games and opening names: [Lichess](https://lichess.org)
- Opening texts, also visible in two screenshots: [Chess Opening Theory](https://en.wikibooks.org/wiki/Chess_Opening_Theory), Wikibooks contributors, CC BY-SA 4.0, shortened
- Pawn structures: [ChessPawnStructures](https://github.com/NSStudent/ChessPawnStructures), MIT
- Endgame positions: [chessendgametraining](https://github.com/supertorpe/chessendgametraining), GPL-3.0
- Knight shape: [Chess Set](https://polyhaven.com/a/chess_set), Poly Haven, CC0
- Colour data: [sanzo-wada](https://github.com/dblodorn/sanzo-wada), MIT

## Rights

All rights reserved, except for the credited material above, which keeps its own licence.
