# Ship the first frame and keep the rest smooth

Look up the current [kit limits](https://diddly.com/kit/index.json) before changing quality. Measure boot bytes, compiled bundle, group sizes, packed release, daily upload allowance and decoded memory separately. A large working folder alone tells you little about the release.

- **First frame.** Keep the wordmark, essential cues and minimum playable scene ready at boot. Give each later asset a stand-in with the same pivot and hit area. Deliver the final sprite mid-drag and check whether the target moves. Test a late checkpoint with only startup assets.
- **Later groups.** Compare engage, stage and manual loads. Verify behavior before the first input and when a group fails. Rebuild the asset index and game code together. Use the project’s recipe or, for a compatible source bundle and a verified local kit, run `node ./node_modules/diddly-kit/bin/diddly-bundle.js ./my-game --line --report`.
- **Audio.** When the game supplies its own score, set `music: false` in GT.game to avoid a second soundtrack. Start the intended track explicitly. Give effects and speech room in the mix. Test first interaction, mute, interruption, late music and retry. Keep important cues visible when silent.
- **Animation.** Tie feedback to a confirmed event. Fix the pivot before trimming sprites. Interpolate angles along the shortest arc. Reset the previous pose on spawn, teleport and retry. For a moving platform, anchor details to the platform and test the first moving frame.
- **3D.** Use the SDK’s shared view and supported loaders. Share geometry, instance repeats and dispose of round-owned resources. Check the connection between feet, shadows and ground on turns. Reduce decorative work on slower devices without changing simulation outcomes.

Compare identical input sequences at startup, during dense play and after repeated restarts. Time update and draw separately. Record frame gaps and input-to-first-changed-draw. Compare with tracing disabled. Label emulation, software rendering and physical hardware separately.
