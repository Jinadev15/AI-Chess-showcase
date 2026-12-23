# How AI-Chess works

## Principles

1. **Local only.** The server answers only to the computer it runs on. Personal games never leave it.
2. **Proof before words.** Every sentence needs a check that passed.
3. **Gaps are shown.** A missing reason is marked, never filled with a guess.

## From a move to a reason

```mermaid
flowchart TD
    m["A move"] --> e["Engine line for this move<br/>and for the best move"]
    e --> f["Compare the board before, after<br/>and along both lines"]
    f --> t["Tactics proven in the line"]
    f --> s["Pawn structure and its plans"]
    f --> g["Material followed past the end of the line"]
    t --> r{"Anything concrete?"}
    s --> r
    g --> r
    r -->|yes| ok["Show the reason and how it was proven"]
    r -->|no| no["Show that no reason was found"]
```

## Lessons

Opening lessons are worked out once: 7,982 different moves, each with an engine look, plus a
longer second look for moves without a reason. Endgame results are counted from exact tables.
Middlegame lessons take their example positions from strong master games.

## Surprise moves

A surprise move has a cost, if the opponent finds the best reply, and a practical value, against
the replies people really choose. A model trained on real replies estimates the second. The page
shows both, together with the correct answer to the trap.

## Memory

Engines are shared between features and close after three minutes without use, so the teacher can
stay open on an ordinary laptop.
