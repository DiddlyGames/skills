---
name: diddly-game-creator
description: Build, port, preview, debug or update a playable game for Diddly with GT.game, the JavaScript SDK and diddly-kit. Use when Diddly is the intended target. Covers touch controls, saves, full-screen play, asset loading, local QA and showing a first preview.
license: MIT
---

# Make a Diddly game

Build and test the first round without an account or MCP connection. If the user is choosing a host, explain the SDK adaptation and review requirements before writing a port.

If the creator wants a link for friends, explain the timeline before building. They can [request creator access](https://diddly.com/account#creator) while they work. A preview runs on their computer and a private draft is for their account only. Sharing follows submission, review and publication. Keep building while they wait.

If they’re back after approval, reopen the same project. For publishing, follow `diddly-publish` or the [submission guide](https://diddly.com/kit/SUBMITTING.md). Never replace a local game because the account shows no uploads.

## Choose the target

- **Existing game.** Find the ID, source, build, runtime pin, saves and tests. Preserve a playable baseline. Edit the source and regenerate outputs. Preserve the game ID for an update and avoid migrating the runtime unless needed.
- **Port.** Keep the original intact. Identify the action, outcome and retry. Separate simulation from rendering, input, persistence and networking. Replace browser APIs with SDK equivalents. Flag any server dependency that would change the rules if removed.
- **New game.** Describe one choice that leads to two visibly different outcomes. Prototype it with the real input. Compare the closest [examples](https://diddly.com/kit/EXAMPLES.md) for legibility, feedback and restart speed. Make original art, levels and rules.

## Set up the project

Read the [live manifest](https://diddly.com/kit/index.json), [SDK contract](https://diddly.com/kit/CONTRACT.md) and [agent playbook](https://diddly.com/kit/AGENT.md). Use the newest supported runtime for a new game. Verify Node.js 22 or newer. Keep the release in a separate subfolder such as my-game.

Use the project's package manager and a verified local kit. Respect the user's download and installation permissions. Use an empty folder for a new project. Keep creator credentials out of the build environment.

1. Download the [file list](https://diddly.com/kit/files.json) and [kit archive](https://diddly.com/kit/diddly-kit.tgz) from Diddly. Check the SHA-256 of the raw file list against `files.sha256` in the manifest. Then check the archive against the `sha256` for path `diddly-kit.tgz` in that list. These checks confirm the files match what Diddly published together. They do not independently authenticate the publisher.
2. Stop on a mismatch. A release may have changed during download. Fetch a consistent set before continuing. Do not substitute a package of the same name from a registry.
3. In a new npm project, install from that local archive. Skip initialization in an existing project.

```sh
npm init -y
npm install --ignore-scripts ./diddly-kit.tgz
```

Check that the installed `diddly-kit` version matches `kit.package_version` and its local binaries match the archive. Preview uses the creator’s browser. For automated QA, install Chromium if missing using the kit's Playwright version. With a standard npm layout the command is `node ./node_modules/playwright/cli.js install chromium`. Resolve the equivalent local paths in other layouts.

## Build one complete loop

1. Put a title, one to three supported genres (main one first), kind and runtime in `spec.json`. Pick a stable game ID. For a full game use arcade with `full: true` in the spec and configure the full controls in the SDK.
2. Call `GT.game` once in `game.js`. Implement setup, update, draw and autopilot per the contract. Use seeded `GT.rand()` and simulation time. Keep drawing free of state changes. Avoid network, DOM, external imports, browser storage and wall-clock timers.
3. Show the goal, one input and the result in the demo using the actual rules. Make the title readable on the first frame and avoid duplicating the SDK title. Keep demo progress out of saves. The start tap belongs to the host.
4. Make a mistake recoverable or easy to understand. Let the autopilot use ordinary controls. Use the [mode and input guide](references/play.md) for puzzles, turns, full games and save upgrades.
5. Use [asset and performance checks](references/media.md) for loading, 3D, audio and slower phones. For voice-over, music or sound effects, use `game-audio` when available or read the [audio guide](https://github.com/DiddlyGames/skills/blob/main/skills/game-audio/SKILL.md). If a 3D scene looks flat or fake, use `game-graphics` when available or read the [3D graphics guide](https://diddly.com/kit/GRAPHICS.md). Keep the content suitable for all ages and check the [content rules](https://diddly.com/content). Only use material cleared for this project.

## Offer a playable preview

After the first playable build and each change to gameplay or controls, offer to play it locally without waiting to be asked. Do this before any account or upload steps. For a preview-only request, start here with the existing build. Keep the current game ID and runtime.

From the project with the verified kit, give one command. Substitute the actual release folder containing `game.js` and `spec.json`, quoting paths with spaces. Rebuild generated files first.

```sh
npx --offline --no-install diddly-preview ./my-game
```

- **On the creator’s computer**, if you can check browser input and keep a background process running, start the verified local binary with `--no-open`. Confirm the game starts and responds to an input. Give a clickable **Play locally** link using the printed URL and a one-line control tip. Keep it running while they play. Reuse it for edits and stop it when finished. Otherwise give the command, which opens the default browser where available.
- **On a remote or headless machine, or without browser access**, give the command for the creator’s own copy of the project. Never share an unreachable loopback link, expose a tunnel or upload to make a preview. Say which checks you could run.
- **With an older kit**, check that `kit.bins` and the verified local install include `diddly-preview` before using it. If missing, offer a compatible [kit update](#set-up-the-project) or use the project’s documented preview. Never fetch a similarly named executable from a registry.

Keep the terminal running. **Restart** replays the loaded build. **Reload changes** or a browser refresh picks up edits. Saves live only on that page and are separate for each build. Ctrl+C in the terminal stops the server. The link works on that computer only. A preview is separate from QA and publication.

## Verify

```sh
node ./node_modules/diddly-kit/bin/diddly-qa.js ./my-game
```

Check the result and warnings. Record the release and runtime. Fix issues and repeat after changes.

- **Show the first look.** When generated, open `./my-game/qa/sheet.png`. It shows the card, the attract demo and any other captured frames. Inspect the first prompt, play and ending where visible. For machine-readable results and a separate image folder, add `--json --shots ./qa-shots` to the command. Use a dedicated folder because QA replaces earlier frames. Check both `pass` and `qa.pass`, then open `./qa-shots/sheet.png` if generated.
- **Try the controls.** Record the input and visible result in the playable preview. If you only have screenshots, label them as stills and flag the missing playtest.

In a playable build, play twice from a fresh start. Change one decision and describe the difference. Try rapid retries, pause, a cold load, a failed optional load and relevant save paths. Distinguish automation from a real phone or player test. Passing QA alone cannot establish that a game is enjoyable.

Report what changed, how to try it, QA evidence and any missing checks. Stop here for a build request.

## When the creator is ready

For a connection or private draft request, use `diddly-publish` if installed or the [submission guide](https://diddly.com/kit/SUBMITTING.md). Connecting an agent is separate from authorizing an upload. Only the signed-in creator can submit a private draft for review.
