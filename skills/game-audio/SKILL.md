---
name: game-audio
description: Make or mix original game audio, including character voice-over, dialogue, narration, music loops, ambience and sound effects. Use for creating cues with local models, Gemini or Astra in Codex, fixing inaudible speech or double music, and testing sound in a playable build. Works with any engine and includes Diddly SDK guidance.
license: MIT
---

# Make game audio

Start with the moment a player needs to hear. Listen to the current build or inspect the event that should trigger the cue. For a mix fix, use the existing takes first. For a plan, deliver the cue list and production choices without generating files.

## Pick a production route

Honor the creator’s choice and the project’s existing workflow. Check which runner, weights, voices or connected tools are actually available. A chat model can direct a session even if it cannot render a file. Never send private scripts, recordings or assets to an outside service without permission. For offline work, use installed resources and skip downloads. Keep a local-only job local. If a requested tool is missing, say what’s unavailable before changing tools.

| Work | Local models | Gemini | Astra in Codex |
| --- | --- | --- | --- |
| Voice-over | [Qwen3-TTS](https://huggingface.co/collections/Qwen/qwen3-tts) with a preset or designed voice. Keep the delivery and speaker consistent. | [Gemini TTS](https://ai.google.dev/gemini-api/docs/speech-generation) can render one speaker or a conversation from a script. Direct tone, pace and pronunciation. | With [Sound](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex), audition catalog voices. Render speech with the chosen voice ID. Ask before saving a new voice. |
| Original music | Use the installed recipe and compatible decoder, for example [ACE-Step](https://huggingface.co/ACE-Music/Ace-Step1.5) or a cleared YuE2 checkpoint. Save the seed and selected take. | When requested, use [Lyria](https://ai.google.dev/gemini-api/docs/music-generation) in a supported Gemini interface. Choose instrumental or vocal and verify the available length and output format. | Sound can generate instrumental music. In Astra, use Sound by default for a new original score unless the creator or project already chose another workflow. |
| Effects and ambience | [MOSS-SoundEffect](https://huggingface.co/OpenMOSS-Team/MOSS-SoundEffect-v2.0) can render individual effects. For a tightly timed UI cue, try an engine synth. | Gemini can [write procedural effects](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/) or direct an available audio tool. [Omni](https://aistudio.google.com/docs/omni#prompting-audio) can score video with sound. For a standalone effect, verify an audio export or render the effect locally. | Sound can generate isolated effects and ambient beds. Request one action per clip and review the tail before layering. |

Use original material or assets the creator can use. Check the exact model and voice terms for the intended release. For example, the [YuE2 RS v2 model card](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B_v2) lists a noncommercial license. Verify permission before choosing it for commercial work. Use a real person’s voice only with their consent. Keep recordings, generation receipts and masters outside the shipped folder.

## Make one playable moment

Write down the event, cue ID, timing, priority, what interrupts it, and a visual equivalent for silent play. For a rescue game, try this small set.

| Trigger | Direction | Playback rule |
| --- | --- | --- |
| First rescue | `guide.safe` — “They’re safe. Find the blue flare.” Calm, quick, one breath. | Play once. Show the caption and highlight the flare. Cancel the line when the next rescue starts. |
| Latch closes | `latch.ok` — one close metal click, crisp attack, short spring tail, no room or music. | Align the attack with the closed latch. Vary two takes on repeats. Suppress duplicate collision events. |
| Search begins | `search.loop` — original, restrained 8-bar instrumental in 4/4 at 96 BPM, soft mallets and bass, space for the guide. | Aim for 20 seconds. Verify the actual downbeats and loop seam. Lower the bed under the line and restore it on completion or interruption. |

1. Render one representative cue first. Record the generator actually used, settings, line text or prompt, take ID, format and measured duration. For an uncertain job, check its status before trying again.
2. Listen for missing or extra words, uneven levels, cut tails and rhythmic drift. Trim unwanted leading silence. Time captions to the selected take. Loop music for several passes and listen across each join. Keep a clean master and export game-sized copies.
3. Trigger cues from confirmed game events. Give dialogue one owner and the score one controller. Cancel stale loads on retry. Limit overlapping effects and avoid restarting a loop every frame. Keep voices intelligible at low volume with the busiest scene playing.
4. Play through the first input, a rapid repeat, pause, mute, background and return, retry, and a late or failed load. Check phone speakers and headphones when available. Separate measured levels and automated checks from what someone actually heard. Report missing auditions or devices.

## When targeting Diddly

Check the project runtime and the [game contract](https://diddly.com/kit/CONTRACT.md). Generate assets during production and ship them in the bundle. Keep network calls and model credentials out of the game.

- Use `GT.sfx` for a synth cue or a loaded short clip. For a voiced clip, use `vary: 0` to keep pitch stable. On runtime 2 and later, stream audio longer than 10 seconds. Clips over 5 seconds cannot go in boot.
- For a custom streamed score, set `music: false` in `GT.game` and start the track explicitly once its groups are ready. Check `GT.music.state(layer)` if silent. The streaming player accepts layer, loop and fade. If speech gets buried, rule out duplicate playback first. If the runtime lacks independent gain, audition a quieter copy of the score, starting around 3 dB lower. Preserve the master.
- Rebuild from source and check the packaged indexes, segment paths, decoded memory and load order. Run the local `diddly-preview` after the first playable mix and changes, then `diddly-qa` separately. Preview and QA need no account. Stop before uploading unless the creator separately approves that draft.
