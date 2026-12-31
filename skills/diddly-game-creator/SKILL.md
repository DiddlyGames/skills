---
name: diddly-game-creator
description: Build, port, debug or update a playable game for Diddly with GT.game, the JavaScript SDK and diddly-kit. Use when Diddly is the intended target. Covers touch controls, saves, full-screen play, asset loading and local QA.
license: MIT
---

# Make a Diddly game

Build and test the first round without an account or MCP connection. If the user is choosing a host, explain the SDK adaptation and review requirements before writing a port.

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

Check that the installed `diddly-kit` version matches `kit.package_version` and its local binaries match the archive. Install Chromium if missing using the kit's Playwright version. With a standard npm layout the command is `node ./node_modules/playwright/cli.js install chromium`. Resolve the equivalent local paths in other layouts.

## Build one complete loop

1. Put a title, one to three supported genres (main one first), kind and runtime in `spec.json`. Pick a stable game ID. For a full game use arcade with `full: true` in the spec and configure the full controls in the SDK.
2. Call `GT.game` once in `game.js`. Implement setup, update, draw and autopilot per the contract. Use seeded `GT.rand()` and simulation time. Keep drawing free of state changes. Avoid network, DOM, external imports, browser storage and wall-clock timers.
3. Show the goal, one input and the result in the demo using the actual rules. Make the title readable on the first frame and avoid duplicating the SDK title. Keep demo progress out of saves. The start tap belongs to the host.
4. Make a mistake recoverable or easy to understand. Let the autopilot use ordinary controls. Use the [mode and input guide](references/play.md) for puzzles, turns, full games and save upgrades.
5. Use [asset and performance checks](references/media.md) for loading, 3D, audio and slower phones. Keep the content suitable for all ages and check the [content rules](https://diddly.com/content). Only use material cleared for this project.

## Verify

```sh
node ./node_modules/diddly-kit/bin/diddly-qa.js ./my-game
```

Check the command result and warnings. Inspect the first prompt, play and ending. For machine-readable evidence add `--json --shots ./qa-shots` to that command and check both the top-level pass and the QA result. Record release and runtime. Fix issues and repeat after changes.

Play twice from a fresh start. Change one decision and describe the difference. Try rapid retries, pause, a cold load, a failed optional load and relevant save paths. Distinguish automation from a real phone or player test. Passing QA alone cannot establish that a game is enjoyable.

Return the playable location or launch instructions, what changed, QA evidence and any gaps. Stop before uploading unless the user requests it. For an authorized upload follow the [submission guide](https://diddly.com/kit/SUBMITTING.md). Only the signed-in creator can submit a private draft.
