---
name: game-playtesting
description: Plan or analyze a game playtest when players miss a control, misunderstand a loss, or abandon a round. Turn a design question into an observable test, one change, and a decision about the next build.
license: MIT
---

# Playtest one decision

Choose the moment where the designer needs evidence. A player who never discovers a gesture and one who deliberately uses it too late can produce the same score. Find out which happened before tuning difficulty.

## Prepare a fair test

1. Name the intended feeling and the choice the player should recognize. Identify an observable sign of that choice. Ask players about the feeling separately.
2. Set a start event, a stop event, and what counts as success without help. Include players who quit. Record loading or input failures separately so they stay visible.
3. Choose one change and one thing it might harm. Write the keep, revise, and inconclusive conditions before trying the change. Use the example below as a starting point, adjusting the numbers to the game.
4. Keep the opening situation, input device, sound setting, and instructions comparable. Use fresh players for first impressions. Returning players can test learning and replay.

## Watch twice

**First attempt.** Let each player begin without coaching. Record the first deliberate action, what the game showed in response, and where the player stopped. Afterward, ask what they expected their action to do and what they were trying to achieve. Mark any help given.

**Next attempt.** Leave the choice to retry open. If they retry, look for a changed input that matches their explanation. If you request another attempt, label it prompted. Never count it as a voluntary replay.

Read the same moment from two perspectives. Could the player see the cue before committing? Could they tell which part of their action changed the outcome? A missed cue suggests a change before input. A wrong explanation after a successful input points toward feedback.

## Worked example · Seed Sling

In this tiny browser game, holding down swings a seed over three pots. Releasing drops it. The smallest pot earns the most points. The first round should build anticipation as the seed approaches the smallest pot.

**Exercise 1 — Discover the gesture.** Start timing on the first playable frame. Count a player once if they hold for at least half a second and release before the five-second mark without help, even if they miss the pot. Record quick taps separately. Afterward, ask what controlled the drop. A lucky hit can hide a misunderstanding.

**Exercise 2 — Test one cue.** Compare the original opening with a version that shows a fingertip holding the seed in the idle preview. Keep swing speed and pot sizes fixed. Alternate the two versions across ten new players, five per version. After the first attempt, ask which pot earns the most points. Count players who identify the smallest one without hints.

For this example, keep the cue for another round of testing if at least four of five discover the gesture, at least two more than in the original group, and no fewer can identify the target. Revise if more players lose track of the target. Otherwise call the result inconclusive. A small comparison guides the next prototype and cannot establish a population-wide effect.

**Illustrative result.** Gesture discovery rises from two of five to four of five. Target recognition falls from five of five to three of five. Revise the cue. Move it below the seed and test with fresh players. Leave the swing speed alone.

## Report the next move

Return the build, setup, observed counts with denominators, unexpected behavior, interpretation, and one next test. Separate human observations, automated checks, and hypothetical examples. With no players available, supply a runnable test plan. Scripted input can verify timing and resets, but only people can describe how the game felt.

For a Diddly game, try the opening at phone width with sound off. Include early swipes in the denominator and tally them separately. Use the [creator kit](https://diddly.com/kit/) separately to check technical compatibility.

## Design references

Tracy Fullerton’s [Game Design Workshop, fifth edition](https://www.routledge.com/Game-Design-Workshop/Fullerton/p/book/9781032607016) connects design decisions to intended player emotions. Jesse Schell’s [The Art of Game Design, third edition](https://www.routledge.com/The-Art-of-Game-Design/Schell/p/book/9781138632059) examines a game through different sets of questions. The exercises, game, and thresholds here are original examples.
