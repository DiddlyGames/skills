---
name: game-design
description: Turn a game idea into a playable core loop, or redesign a repetitive mechanic. Use for decisions, consequences, teaching and variation in original games. Preserve the chosen engine and platform.
license: MIT
---

# Design a decision worth repeating

Write one sentence naming what a player can see, what they can do and what changes before the next choice. If the request is for critique, return the proposed rule and its tradeoff. If making a prototype, implement the smallest playable sequence that tests it.

## Work from consequences

1. **Freeze one moment.** Sketch two legal actions from the same state. Give a reason to prefer each in some situation. If both lead to the same next decision, identify whether timing, position, resources or information could carry a difference forward.
2. **Make the difference visible.** Show the immediate result near the action. Then expose the effect on the next choice. A different sound alone cannot explain a hidden rule.
3. **Teach by changing one condition.** Start with a safe attempt. Repeat the rule with one relevant difference. Finally change the scenery while preserving the underlying decision. Watch for transfer before adding another mechanic.
4. **Try to flatten the game.** Play by waiting, repeating one input and choosing at random. Compare those runs with a deliberate strategy from matching starts. If one simple move always wins, adjust the consequence before adding difficulty.

## Example — Wind parcels

A delivery glider has one boost. Two gates lie ahead. Boosting now reaches an upper gate worth two parcels and leaves the glider low. Coasting collects one parcel and saves the boost. The second gate always has a low route worth one. Before the first choice, a windsock reveals whether a high route worth four will open at the second gate. Only a saved boost reaches that route.

| Forecast | Boost now | Save boost | Better move |
| --- | --- | --- | --- |
| Calm, upper route closed | 2 + 1 = 3 | 1 + 1 = 2 | Boost now |
| Tailwind, upper route open | 2 + 1 = 3 | 1 + 4 = 5 | Save boost |

The windsock must be legible before commitment. Let the player see the boost indicator drain, the route taken and the remaining route. If the forecast arrives after the choice, the exercise becomes a guess. If the second high route pays only two, saving never strictly wins.

On the next round, mirror the course while retaining the same forecast. Ask what the player expects before the second gate. If they describe the rule but miss the input, tune the control. If they never notice the windsock, change its staging. Keep those experiments separate.

## Design sources

Katie Salen and Eric Zimmerman connect meaningful play to perceivable consequences that matter in the larger game in [Rules of Play, chapter 3](https://mitpress.mit.edu/9780262299930/rules-of-play/). Raph Koster discusses learning patterns through games in [A Theory of Fun for Game Design](https://www.theoryoffun.com/press.shtml). The glider, arithmetic and tests above are original teaching examples.
