---
name: game-balance
description: Tune a game's difficulty, abilities, rewards, upgrade prices or counterplay. Use when one strategy dominates, a level feels unfair, players hoard resources or progression stalls. Works for tiny arcade games, tabletop rules and longer campaigns.
license: MIT
---

# Game balance

Start with a decision the player should enjoy making. Describe two options, what the player knows before committing and one situation where each should be attractive. Preserve intentional advantages such as a costly late upgrade. Equal pick rates are useful only if they serve the design.

## Find the cause

Trace a real turn or round before changing numbers. Use the rules, implementation, replays or playtest notes available. Label assumptions. If players never see the cue, cannot reach the control or cannot tell what they earned, test a clearer cue or feedback first.

Choose the smallest comparison that captures the problem.

- **Difficulty** — Find the first failure players cannot explain. Measure time from the visible cue to the last useful input. Subtract any time spent locked into an animation. Try moving the cue earlier while keeping the obstacle speed fixed.
- **A dominant move** — Put actions in rows and opposing responses or level conditions in columns. Enter the outcome in each cell, including recovery time and the next position. Look for a move that does at least as well in every column and better in some. Check whether the alternatives have a benefit missing from the table.
- **Progression** — At the start, middle and end, compare player power with the challenge it faces. Check breakpoints. Against 12 health, raising damage from 4 to 5 still takes three hits. Raising it to 6 cuts the fight to two. A seemingly small upgrade can erase an entire attack pattern.
- **Economy** — Track starting stock, gains, spending and any cap in the order they occur. Compare a struggling player, a typical player and an expert. Count how many useful decisions remain after each purchase. If winning earns power that makes the next win easier, test a cap or an alternative ability before increasing every price.

## Exercise — Tune a 20-second river race

A racer picks a route every four seconds. Both routes take the same time. The inside channel pays 6 points. The outside channel pays 10 on a clean turn and 0 on a miss. A miss has no later penalty. The player can see the water ahead.

Suppose the design goal is to tempt practiced players outside on calm water while making the inside route worth taking in rough water. The success rates below are invented for this exercise.

| Water | Outside success | Expected points outside | Inside points | Higher average |
| --- | ---: | ---: | ---: | --- |
| Calm | 80% | 8 | 6 | Outside |
| Rough | 40% | 4 | 6 | Inside |

The outside route breaks even at `6 / 10 = 60%` success. Across three calm turns and two rough turns, choosing by water gives an expected `3 × 8 + 2 × 6 = 36` points. Always going outside gives 32. Always staying inside gives 30. A player chasing a personal best may still prefer five risky turns, with a ceiling of 50.

Now add a rudder that makes one outside turn certain to succeed. Its expected gain is 2 points on calm water and 6 on rough water. At a price of 4 score points, buying it on rough water guarantees a net 6, exactly what the free inside route pays. Even a useful-looking upgrade has no scoring advantage here.

**Try one change.** Reduce the price from 4 to 3, keeping all other rules fixed. Start with zero points. Each purchase happens before a turn and requires enough points in hand. A funded player now gets 7 guaranteed points outside, one more than inside. Check a race starting with two rough turns. The rudder is out of reach on turn one. On turn two, anyone who took the inside route can buy it, while a racer who missed outside still has zero points. If the inside route matters only when players are broke, test a one-use limit in a separate variant. For a tiny game, a single free rudder for the whole race can turn shopping into a timing decision.

## Make counterplay possible

For each powerful action, name a readable cue, a response the other player can actually perform and the cost of that response. For example, a rival winding up a shove might lean sideways. The defender can brake to let the shove miss, sacrificing speed. The attacker can delay the shove to punish an early brake. Try both roles. Check that a player can react after seeing the lean, and that braking constantly loses ground. In solo play, use an obstacle pattern in place of the rival.

## Verify the change

1. Record the old value, proposed value, intended behavior and a reason to revert. In the race, revert if a funded player can ignore water conditions and match the best route on every turn.
2. Replay the same layouts with the original and revised rules. Include a weak start, a strong start and repeated use of the suspected dominant move. Then try unfamiliar layouts. Separate simulated outcomes from human observations.
3. Watch a newcomer and a practiced player if available. Alternate which version people try first. Count decisions per opportunity, including how often an option was affordable. Ask what tipped the choice. Report counts and uncertainty for small samples.
4. Return the smallest supported change, its downside, the evidence and what still needs testing. If only a model was available, give a playtest plan and describe the result as a prediction.

## Further reading

Ian Schreiber and Brenda Romero’s [*Game Balance*](https://books.google.com/books/about/Game_Balance.html?id=2Fs1EAAAQBAJ) (CRC Press, 2021) covers the relationships among mathematics, player judgment and progression. Ian Schreiber’s public *Game Balance Concepts* lessons on [situational balance](https://gamebalanceconcepts.wordpress.com/2010/08/11/level-6-situational-balance/) and [intransitive mechanics](https://gamebalanceconcepts.wordpress.com/2010/09/01/level-9-intransitive-mechanics/) explore changing values across contexts and responses to opposing strategies. The river race, tuning values and playtest plan are original examples.
