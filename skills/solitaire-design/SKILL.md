---
name: solitaire-design
description: Design, implement or test a single-player patience card game. Use for tableau movement, foundations, stock and waste, redeals, solvable deals, undo, and fair hints. Includes a small branching puzzle and rule comparisons from Lady Cadogan.
license: MIT
---

# Design a solitaire game

Start with a decision the player can explain, such as choosing which buried card to expose. Specify the edition or house rules for an existing variant. For a new game, change one rule at a time and find a deal where that rule changes the best move.

## Turn historical differences into tests

The following comparisons use the 1914 revised edition of [Lady Cadogan’s Illustrated Games of Solitaire or Patience](https://www.gutenberg.org/ebooks/21642). The book distinguishes cards that can move from those that fit a destination. Test both conditions. Its count of redeals excludes the original deal.

| Variant | Rule in this edition | Test to write |
| --- | --- | --- |
| [La Belle Lucie](https://www.gutenberg.org/cache/epub/21642/pg21642-images.html#belle) | In the one-pack game, deal seventeen packets of three and a singleton. Only the top card of each packet is available. Build down in suit on the tableau and up in suit from aces on the foundations. Up to two reshuffled redeals use the remaining tableau. | Reject a buried ace even if its foundation is empty. After a redeal keep foundation cards out of the shuffle. Refuse a third redeal. |
| [Napoleon at St. Helena](https://www.gutenberg.org/cache/epub/21642/pg21642-images.html#helena) | Start with forty cards in ten columns from two packs. The player may leave an empty column open or fill it from an available tableau or waste card. The book also records a waste-only option. No redeals. | Use the same empty column and exposed tableau card under both options. Only the first permits the transfer. Keep the column empty until the player acts. |
| [The Sultan](https://www.gutenberg.org/cache/epub/21642/pg21642-images.html#sultan) | A vacancy in the eight-card reserve must be filled immediately. Take the top waste card first, otherwise draw from the pack. Up to two reshuffled redeals use the waste. | With both sources present, play a reserve card. Assert that the waste shrinks, the stock retains its order, and the player gets no intervening move. |

These are selected differences. Consult the linked rules for the full setup. In particular, shuffling waste and shuffling the tableau produce different future choices.

## Worked puzzle — two keys

This original exercise uses hearts and spades, ace through four. All cards are visible. Only the rightmost card in each row is movable. Move one card onto the next higher rank of its suit, or move it permanently to its suit’s foundation in ascending order beginning with ace. Empty rows stay empty. There is no stock, wrapping, redeal or automatic play. Win by putting all eight cards on the foundations.

| Row | Buried to exposed |
| --- | --- |
| A | A♥ A♠ 3♥ |
| B | 2♠ 3♠ 2♥ |
| C | 4♠ 4♥ |

The opening has exactly two moves.

- **2♥ onto 3♥** exposes 3♠. Its destination, 4♠, is buried. Neither ace is free, and all three rows are blocked. This branch loses immediately.
- **3♥ onto 4♥** exposes A♠. Play A♠ to its foundation. Move A♥ onto 2♥, then play A♥ to its foundation. Move 2♥ onto 3♥. Finish the heart foundation with 2♥, 3♥, 4♥. Now move 3♠ onto 4♠ and 2♠ onto 3♠. Finish the spade foundation in order.

Use the deal as a regression fixture. For a beginner hint, point out that the spade four is covered and ask which move frees an ace. If the game auto-plays aces instead, shorten the winning line and test that one undo restores the position before the initiating move.

## Build and verify

1. Record deck composition, deal order, face visibility, movable cards or runs, suit and rank constraints, empty-space rules, draw count, recycling order, redeal limit and win condition. Give duplicate cards distinct identities in multi-pack games.
2. Use one legal-move generator for interaction, hints and end detection. Include draws and redeals. Apply a chosen action and its forced consequences before offering the next choice. Reject illegal moves without mutating the state.
3. After every action, check that every card exists exactly once, each foundation obeys its sequence and protected cards stay put. Undo must restore pile order, visibility, counters and any future shuffle state.
4. For small deals, enumerate reachable states and record a winning sequence or prove exhaustion. Include stock order and redeals left in each state key. A search cutoff means unknown. In hidden-card games, separate a solver that knows the deal from player hints based on visible information.
5. On a narrow screen, make the exposed end clear. Offer tap-select and tap-destination alongside dragging. Confirm that only legal targets light up, canceled drags restore the board, and suit glyphs remain legible without color.

Deliver the rule changes, a reproducible deal, one informative mistake, and the exact checks run. Distinguish a single solved deal from a guarantee about every deal.
