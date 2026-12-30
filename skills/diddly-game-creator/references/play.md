# Match the test to the game

Use the current [contract](https://diddly.com/kit/CONTRACT.md) for exact gates. These probes find problems that a single winning run can hide.

| Mode | First check | Counterexample |
| --- | --- | --- |
| Arcade | Compare idle, random and deliberate inputs on the same seeds. Check the opening grace period and idle loss. | If frantic taps score as well as aimed taps, replay one point slowly to see what the rule rewards. |
| Puzzle | Keep a witness solution. Verify uniqueness only when claimed. Generate fresh boards and check consecutive solves. | Try a different valid solution and an impossible partial state. Check that the run can end or recover. |
| Turns | Spend one turn when an action commits and let it settle before scoring. | Hold, cancel, double-tap and idle. Check that only a committed move spends a turn. |
| Full game | Demonstrate real controls and test the first objective, pause, resume and ending. | Hold an action through a menu. Resume without triggering the highlighted choice. |

## Hands and screens

- Use one map for instructions, bindings and hit areas. Read current dimensions inside callbacks. Check a short phone, tall phone and tablet with host overlays. For tall portrait layouts use GT.H. Keep action away from host buttons.
- Track each touch to lift or cancellation. A raw touch and SDK button can describe the same press. Count it once. For fast swipes check the segment between samples. For drops show the landing point above the finger and judge the visible point on release.
- Rotate during selection. Retain the chosen item by ID or cancel. Never charge an item that moved under the finger. Test a key and a touch in both release orders.
- Compare touch, keyboard and gamepad where supported. Check focus after launch and after closing a dialog. Require a fresh press for a new command while preserving intended continuous movement.

## Save upgrades

Use versioned data with stable IDs. Store earned outcomes, inventory and checkpoints. Omit transient inputs, animation clocks and asset handles. Bound histories and measure the largest encoded save.

Check GT.save.state as well as GT.save.get(). A null result can mean the read failed. Preserve existing data on an unavailable read or a newer unsupported version. Clearly label a temporary session. A local QA session using memory cannot prove durable storage.

Take an old save one action before a milestone. Load a copy once, make that move, wait for the host write and reload without reseeding. Confirm the milestone, reward and next objective agree. Replay the move to test double claims. Repeat with malformed data, a delayed read and a migration failure.
