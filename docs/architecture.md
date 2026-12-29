# How AI-Chess works

## Principles

1. **Local only.** The server answers only to the computer it runs on. Personal games never leave it.
2. **Proof before words.** Every sentence needs a check that passed.
3. **Gaps are shown.** A missing reason is marked, never filled with a guess.

## The reasoning system

It answers three questions about any move: why this move, why not another, and what happens after it.
No sentence comes from a fixed text about the position. Each one repeats an experiment that worked.

```mermaid
flowchart TD
    m["A move in a position"] --> w["Two neural networks<br/>what does each side want?"]
    w --> x["Experiments with Stockfish<br/>a free move, the plan at once,<br/>the reply that spoils it"]
    m --> e["Exact tables,<br/>up to five pieces"]
    x --> d["Asked again, deeper.<br/>What does not hold is dropped"]
    d --> j["A trained model puts the<br/>most telling fact first"]
    j --> l["The lesson"]
    e --> l
    w --> g["The position is played on<br/>many times, after the move<br/>and after its rival"]
    g --> l
    l --> q["Did you understand this?"]
```

1. **Experiments.** What would this side play with a free move? What if the plan is played at once,
   and which reply spoils it? Does the move take that reply away? Only what works becomes a sentence,
   and the lines that prove it can be played through on the board.
2. **A second look.** Every claim is asked again with a deeper search. A claim that does not hold is dropped.
3. **The choice.** Many proven facts are true at once. A small model, trained on what strong players
   wrote about their moves, puts the most telling one first. It chooses among proven facts and never makes one.
4. **Other answers.** Each natural reply is played out. If a move offers something, this shows why it cannot be taken.
5. **The long run.** A small network plays the position on many times, after the move and after its
   rival. A difference counts only when two separate halves of the games both show it.
6. **Endgames.** With five pieces or fewer the lesson is exact: who would be glad to pass, which move
   is the only one, and why the natural move throws the result away.

When nothing passes, the page says what the move does on the board. For a weak move it shows what the better move does instead; for a good one it says that no single reason was found.

## Lessons

Opening lessons are worked out once: 8,192 different moves, each with an engine look, plus a
longer second look for moves without a reason. Endgame results are counted from exact tables.
Middlegame lessons take their example positions from strong master games.

## Surprise moves

A surprise move has a cost, if the opponent finds the best reply, and a practical value, against
the replies people really choose. A model trained on real replies estimates the second. The page
shows both, together with the correct answer to the trap.

## Memory

Engines are shared between features and close after three minutes without use, so the teacher can
stay open on an ordinary laptop.
