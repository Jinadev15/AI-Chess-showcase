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

AI-Chess runs fully on one computer and uses no language model. For every move it answers three
questions: why this move, why not another, and what happens after it. It finds the answers by
experiment. What would this side play with a free move? What if the plan is played at once, and which
reply spoils it? What if the opponent takes the pawn? A sentence is written only when its experiment
worked, and the lines that prove it can be played through on the board. When nothing works, the page
says that no reason was found.

How this works is described in [docs/architecture.md](docs/architecture.md).

## What it teaches

| Part | Content |
|---|---|
| Openings | 3,865 named lines in 113 opening families, as one tree: why the last move was played, where the names change, how the game can go on, and the player's own results there |
| Middlegames | 168 lessons in groups: open and closed positions, good and bad pieces, attacks, defence, exchanges, planning, pawn plans, pawn structures, tactics and mating patterns |
| Endgames | 314 lessons: 89 methods and named positions such as Philidor, Lucena and Vančura, all 145 material types up to five pieces with exact answers, and 80 larger types that use the engine |
| Every tab | Score bar, the best engine lines, a computer opponent at full strength, and moves kept as a tree of branches |
| Keyboard | The whole board works without a mouse, and a screen reader hears every move |
| Any position | One main idea first, then its proof on the board, the purpose of each next move, what follows if the opponent answers differently, why the natural alternatives are worse, and what will be different a few moves later |
| Understanding | After a lesson one question: did you understand this? Ideas that were hard start with a slow replay |
| Surprise moves | Risky moves that are hard to answer, the traps they set, and the correct reply |
| Hard quizzes | 13,705 questions on 7,492 positions, for every lesson that has a hard one. Only one move is good, or clearly the fastest, and a strong network does not see it at first glance. No hints and no engine until it is found, then the question why. A completed lesson gets a dark title |
| Study | Repeats after 1 to 60 days, a search box, and where each idea came up in the player's own games |
| Own games | New games arrive from chess.com by themselves while the app is open, and the openings the player uses most come first |
| Draws | Repetition, the fifty-move rule and positions nobody can win end the game on every board |
| Training | Puzzles, an opening trainer and daily tasks, all built from the player's own finished games |

It is made for study. It must never be used during a live game.

## Screenshots

**What happens later.** The position is played on many times after the move and after its rival. Only clear
differences are shown, and each one can be seen on the board.

![What will be different a few moves later](screenshots/later-light.jpg)

**Openings as a tree.** Each position shows its idea, its place among the names, and the next moves to choose from.

![The Najdorf Variation in the opening tree](screenshots/openings-light.jpg)

**Move by move.** A line starts from move one, gives a reason for each move, and says when its own position is reached.

![A lesson](screenshots/lesson-light.jpg)

**Honest gaps.** For 62 of 8,192 opening moves no single reason could be proven. The page tells what the move does on the board. For a weak move it shows what the better move does instead; for a good one it says that no single reason was found.

![A move without one clear reason](screenshots/no-reason-dark.jpg)

**Hard quizzes.** One position, one task, and the engine is off until the move is found.

![A quiz](screenshots/quiz-dark.jpg)

**Middlegame ideas.** What to look for, how to use it, and positions from strong games.

![A middlegame lesson](screenshots/middlegame-light.jpg)

**Exact endgames.** Known techniques, example positions and practice.

![An endgame lesson](screenshots/endgame-light.jpg)

## Architecture

```mermaid
flowchart LR
    ui["Browser page"] --> srv["Local server<br/>(Python)"]
    srv --> why["Reasoning system<br/>experiments, choice, lesson"]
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
| Engines | Stockfish 19, Lc0 0.32.1 with the BT4 network on the graphics card, and a small Lc0 network that plays positions on |
| Data | 2.19 million master games, the Lichess puzzle set, Syzygy tables up to five pieces, all in local files |
| Machine learning | An own model that puts the most telling proven fact first, trained on what strong players wrote about their moves; a second one estimates how people really reply. Both are tested on games they have not seen |
| Art | Pieces and boards modelled in Blender; colours from Sanzo Wada's combinations 321 and 243 |

## Testing

| Checks | Result |
|---|---|
| Teacher tests | 441 passed on 29 December 2026 |
| Board server checks | 20 passed on 29 December 2026 |
| All 8,192 opening lessons, read back by a separate checker | 112,244 statements on 29 December 2026, 0 false |
| Tactical puzzles whose main sentence names the theme of the puzzle | 88 of 96, against 74 before the last fix, which was made with these same puzzles |
| Main ideas asked again with a much deeper search | 91 of 94 held completely (96.8%) |
| Lessons that share an idea with what a strong player wrote, on 500 unseen moves | 61%, against 48% for the old fixed reasons |
| First reason fits what a strong player wrote, on 733 unseen moves | 42% (comments about other moves: 27%) |
| One of the first three reasons fits, on the same moves | 63% (comments about other moves: 44%) |

**Known limit:** some general signs, such as "more pressure on the king", have no strict definition, so the
separate checker cannot judge them. A true reason is not always the one a strong player would name first.
Claims about won material depend on the engine's line and can still be wrong in close positions.

## Credits

- Engines: [Stockfish](https://stockfishchess.org) and [Leela Chess Zero](https://lczero.org)
- Puzzles, broadcast games and opening names: [Lichess](https://lichess.org)
- Opening texts, also visible in two screenshots: [Chess Opening Theory](https://en.wikibooks.org/wiki/Chess_Opening_Theory), Wikibooks contributors, CC BY-SA 4.0, shortened
- Pawn structures: [ChessPawnStructures](https://github.com/NSStudent/ChessPawnStructures), MIT
- Endgame theory and exact results for six and seven pieces: [Wikipedia](https://en.wikipedia.org/wiki/Chess_endgame) and the [Lichess tablebase](https://tablebase.lichess.ovh)
- Endgame positions: [chessendgametraining](https://github.com/supertorpe/chessendgametraining), GPL-3.0
- Knight shape: [Chess Set](https://polyhaven.com/a/chess_set), Poly Haven, CC0
- Colour data: [sanzo-wada](https://github.com/dblodorn/sanzo-wada), MIT

## Rights

All rights reserved, except for the credited material above, which keeps its own licence.
