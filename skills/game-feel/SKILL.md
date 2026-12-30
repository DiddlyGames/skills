---
name: game-feel
description: Tune how movement, input and feedback feel in a playable game. Use for sluggish taps, floaty steering, overshoot, weak impacts or unclear hit confirmation. Covers touch, keyboard, timing, camera motion and accessible feedback.
license: MIT
---

# Tune game feel

Pick one action and describe what the player should be able to predict. For example, “When I release, the boat coasts about half its length.” Preserve intentional momentum. If the request is a review, return the diagnosis and experiment before changing the game.

## Find the first mismatch

Replay a short sequence with the same starting state and input times. Follow a press, a held input, a release and a reversal. Trace these events in the development harness, using a common clock or simulation tick.

| What to inspect | What to try first |
| --- | --- |
| Input reaches the game late or a quick tap vanishes | Check gesture recognition and event ordering. Keep press and release edges even when they arrive in one update. |
| The game accepts the action, but the screen looks idle | Show an immediate steering cue. Check whether a wind-up animation or camera smoothing hides the first movement. |
| Motion starts promptly but continues too far | Measure release speed and coasting distance. Adjust braking separately from acceleration. |
| The character moves correctly but contact feels unfair | Overlay collision shapes at the contact tick. Compare them with the rendered pose, camera and apparent landing point. |
| The result is correct but hard to read | Tie one distinct cue to the confirmed outcome. Keep a failed attempt visually distinct from a success. |

Record the first draw containing a change. This measures game-side response. Measuring the full delay from a finger touching glass to a visible pixel requires a physical test, such as high-speed video. Inside a sandbox, use the host’s input and time APIs. Keep browser instrumentation in a separate local harness.

## Worked experiment — dock a paper boat

Hold to accelerate, release to coast, and stop the boat’s center inside a marked berth. The boat is 24 logical pixels long. For this exercise, release at 240 pixels per second with the berth center 12 pixels ahead and a tolerance of 5 pixels.

At constant deceleration, stopping distance is `speed² / (2 × braking)`. Try two builds at the same release point.

| Braking in pixels/s² | Time to stop | Travel | Result |
| --- | --- | --- | --- |
| 1,200 | 200 ms | 24 px | Overshoots by 12 px |
| 2,400 | 100 ms | 12 px | Stops at center |

For forward motion, integrate only until the stop, even when a frame runs long. Here `dt` is in seconds, `speed >= 0` and `braking > 0`.

```js
const moving = Math.min(dt, speed / braking)
x += moving * (speed - 0.5 * braking * moving)
speed = Math.max(0, speed - braking * dt)
```

Apply braking from the release tick. At 60 updates per second, one extra tick at full speed adds 4 pixels. Compare that with the 5-pixel tolerance before tightening the berth. At half speed the boat travels only one quarter as far under the same brake. If a fixed coast is central to the game, test that rule explicitly across speeds.

On release, fold the sail. On a successful stop, latch the mooring and show a check mark. On a miss, leave the rope loose and show which way to adjust. The sail acknowledges input. The latch confirms the result. Keep both readable when sound is off.

## Check the change

- Repeat the release at several render rates, including one frame longer than the stopping time. Compare final position, score and event count. Run simulation ticks independently of rendering where the engine supports it.
- Try early, centered and late releases. Test a quick tap and a canceled touch. Confirm a restart clears held input and delayed cues.
- Try muted audio, grayscale and reduced motion. Disable optional shake, zoom and trails. Confirm success, failure and correction direction remain legible at phone size, including beneath a thumb.
- Ask a player to predict the stopping point, then try a second run without coaching. Keep the change if the intended motion is easier to predict and the player can still correct a mistake.

Report the original symptom, the parameter changed, before and after measurements, and what still needs a player or device check. Label simulated results separately from observed play.

## Sources

Steve Swink’s [Game Feel](https://www.routledge.com/Game-Feel/Swink/p/book/9780123743282) connects control, the simulated world and sensory cues. The [Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/full-list/) inform the checks for sound, color and camera movement. The boat, numbers and test procedure are original examples.
