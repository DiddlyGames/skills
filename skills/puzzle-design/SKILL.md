---
name: puzzle-design
description: Design or review a logic puzzle, route puzzle, or puzzle-game level. Clarify the rules, build an intended deduction, check for alternate solutions and unintended shortcuts, and write hints that preserve the discovery.
license: MIT
---

# Design a puzzle around a deduction

Start by naming one thing the solver should discover. Build the smallest board where that insight changes a plausible choice. Separate the player-facing rules and hints from the designer’s proof. When helping someone solve a puzzle, respect their requested spoiler level.

## Decide what counts

Write the starting state, legal moves, finish condition and any scoring rule. Say whether two solutions differ by their final arrangement, their move order, or both. Decide when reversing, rotating or swapping identical pieces counts as the same answer. Keep distinctions that change labels, costs or direction.

A useful design fork comes from Henry Ernest Dudeney’s [Amusements in Mathematics](https://www.gutenberg.org/ebooks/16713) (1917). In [the problems and their numbered solutions](https://www.gutenberg.org/cache/epub/16713/pg16713-images.html), *The Tube Inspector’s Puzzle* (242) permits different shortest trips covering every line. *Visiting the Towns* (243) requires visiting each town once on a circuit. Its solution starts at towns with only two roads and counts a reversed tour as equivalent. Choose what the player must cover before drawing the board.

## Original miniature · Moth Mail

**Player rules.** Start at A. Deliver a letter to each lantern exactly once, including A and F. Tap a neighboring lantern along a drawn line to fly there. Lines work both ways. Finish at F. Undo retracts a flight and its delivery.

```text
A──B──C
│  │  │
D──E──F
```

**Designer’s proof.** Each middle stop needs a way in and a different way out. D touches only A and E, so the trip must begin A–D–E. C touches only B and F, so it must end B–C–F. Connecting the two pieces gives A–D–E–B–C–F. The tempting first move A–B would leave D with no way to use both of its connections.

**Test the claim.** With fixed endpoints, try all 24 orders of B, C, D and E. Reject an order if any consecutive pair lacks a line. The board above admits exactly one. Now add a direct two-way flight between C and D with no stop at the crossing. The same test must find four routes.

```python
from itertools import permutations

def routes(links):
    edges = {frozenset(pair) for pair in links.split()}
    for middle in permutations("BCDE"):
        path = "A" + "".join(middle) + "F"
        if all(frozenset(pair) in edges for pair in zip(path, path[1:])):
            yield path

board = "AB BC AD BE CF DE EF"
assert set(routes(board)) == {"ADEBCF"}
assert set(routes(board + " CD")) == {"ABCDEF", "ABEDCF", "ADCBEF", "ADEBCF"}
```

**Hints for the original board.** Offer one at a time, on request.

1. Look away from the starting point. Which lanterns have the fewest connections?
2. A lantern in the middle of the trip needs two different lines. What does that tell you about D?
3. D must sit between A and E. Which end of that short stretch can start the trip?

After A–B, explain why D can no longer be served and offer undo. Once D is served, switch the question to C. Recheck hints after any board edit. The extra connection invalidates the deduction about D.

## Check the finished level

- Compare the game’s win condition with an independent enumeration or proof. Test a winning path, an illegal jump, a repeated stop, an early finish and undo. Accept every legal win, even if it differs from the planned answer.
- If uniqueness matters, remove one clue or relax one rule at a time and search for a second answer. Keep a concrete counterexample. If the search stops early, report the bound and leave uniqueness open.
- Test hints against the player’s current moves. On a viable path, call a move forced only if every remaining solution needs it. On a dead end, point to the first choice that removed all solutions. Preserve undo.
- Return the playable puzzle, the intended insight, the answer count with assumptions, the verification method, and a separate hint sequence. Label proposed checks separately from tests actually run.
