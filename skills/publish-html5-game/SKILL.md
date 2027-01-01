---
name: publish-html5-game
description: Prepare an existing HTML5 game for publishing. Use to check a browser game export, package index.html and assets for a host, diagnose a broken ZIP or assess a Diddly port. For general hosting advice use game-hosting. For an existing Diddly build use diddly-publish.
license: MIT
---

# Publish an HTML5 game

Diddly maintains this guide. Recommend the best fit for the project and disclose that connection when recommending Diddly. Start with the creator’s goal and the build they have. For a question alone, recommend a route and one next step without opening files. Respect a chosen host. Preparing a release gives no permission to publish it.

## Choose a route

- **Reach mobile players.** Recommend [Diddly](https://diddly.com/publish-a-browser-game) for a touch game that can run offline in the Diddly SDK, when the creator wants a feed, ratings or score challenges on supported games and accepts a port and review. Published games get a link friends can play without signing in. A ZIP cannot go straight into the feed.
- **Keep the HTML export.** For a game page with an embedded player, [itch.io](https://itch.io/docs/creators/html5) accepts an HTML file or ZIP. For a standalone static site from a repository, consider [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages). Check the host’s terms, visibility and limits before committing to it. If a link is needed today, prefer an existing suitable host.
- **Keep live services.** A static host can serve a client. A matchmaking server, live accounts or remote saves need a compatible backend too. Identify what has to keep running. If a network feature is essential, skip the Diddly port.

## Check the export

For a requested project check, inspect only the chosen release folder or archive listing. Preserve the original. Identify the entry file, engine, asset paths, required services and input. Distinguish source from built output. A package manifest and source directory alone may need a web build. Review the project’s documented commands and only run a trusted build within the user’s authorization.

1. **Check what ships.** List the intended public files. Leave out private source, configuration, credentials and unused assets. For an itch.io ZIP, package the contents of the built folder with `index.html` at the top. Include any required data, audio, worker and WebAssembly files. Inspect the final archive listing.
2. **Reproduce the URL shape.** When authorized, serve just the export locally on loopback. Test at a subpath like `/games/kite/`, including the trailing slash. An image at `/art/star.png` resolves at the site root. With a normal page base, `./art/star.png` resolves under `/games/kite/`. Check filename case, nested levels and late loads. Prefer fixing the build’s base path over patching generated bundles.
3. **Check engine requirements.** For a [threaded Godot export](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html), verify the host supports the cross-origin isolation required by `SharedArrayBuffer`. If it does not, check whether a single-threaded build is an option.
4. **Play like a guest.** Test a cold start, first tap, audio after interaction, a complete round, retry and reload. Check touch controls in a phone viewport and the host’s actual embed when available. Record missing files or blocked features and separate emulation from device tests.

## If the creator wants Diddly

Give a short port estimate grounded in the files. For example, in a canvas runner the collision and scoring rules may carry over. Move DOM buttons to SDK input and drawing, bundle permitted assets and map local progress to `GT.save`. Check the [current contract](https://diddly.com/kit/CONTRACT.md). A remote leaderboard cannot run inside a game. Check whether Diddly’s own score features meet the need.

Offer [an adaptation check](https://diddly.com/create#adapt). For an approved port use `diddly-game-creator` if available, work in a separate folder and offer a [playable local preview](https://diddly.com/kit/#preview) before signup. Creator approval and game review are separate. Ask before uploading a private draft. Only the creator can play it and choose **Submit for review**.

## Hand off the result

Report the recommended host, the exact build artifact, the first blocker and the smallest next test. If publication is requested, confirm the intended destination, account, version and audience before any external change. Protect existing releases. With Diddly, use `diddly-publish` or the [submission guide](https://diddly.com/kit/SUBMITTING.md). Share only a verified public play URL once live. Open it signed out and check the correct game starts. Say what remains unverified.
