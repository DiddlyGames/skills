---
name: diddly-publish
description: Publish a browser game on Diddly. Use when someone wants to resume their Diddly game after approval, connect an agent through MCP setup, check upload limits, prepare or upload a private draft with permission, check status or review feedback, find the public play link or update a live game.
license: MIT
---

# Publish a browser game on Diddly

Find out which result the user wants. A local check, connecting an app, uploading a draft and choosing to submit it are separate actions. Stop at the requested stage. For advice, give directions without changing the user's app, reading credentials or requesting an upload.

For a first game, explain when friends can play. Offer [creator access](https://diddly.com/account#creator) while they build. Access approval and game review are separate. A preview runs locally. Only the creator can play a private draft. Friends can play by link without an account once it’s live.

If the project is a regular HTML5 export, explain that Diddly needs an SDK game first. Offer an [adaptation check](https://diddly.com/create#adapt) or use `diddly-game-creator` for a requested port. Leave the original intact. Skip account setup and uploads for a fit check.

## Continue an existing game

1. Reopen the original project. If the game is missing or several folders match, ask which one to use and wait. Confirm its title, game ID and folder. Offer local replay. Never create a replacement just because the account has no uploads.
2. Before connecting, confirm creator approval. Ask before changing settings. Follow [Connect when ready](#connect-when-ready). For setup alone, stop after reading the guide. Before checking game status, have the creator confirm the intended Diddly username in their account. If the connection may belong to someone else, stop and resolve that first.
3. Use `get_submission` for a known submission or `list_submissions` for recent uploads. A partial list cannot rule out an older upload. Check the creator’s account page together if needed. If the account, game or status is unclear, ask and stop. For an existing upload, report the next step and stop unless the creator separately asks for an update. Only give a public play link for a verified live game.
4. For a confirmed first upload, run local checks. Stop on failure and ask before edits. After passing, request permission for that exact private draft and wait. The creator submits it.

## Prepare without an account

Check the [kit manifest](https://diddly.com/kit/index.json) and [submission guide](https://diddly.com/kit/SUBMITTING.md). Verify runtime support, title, genres, ID and intended creator. Preserve the same ID for updates. Inspect the actual release inputs, including game.js, spec.json and any b/, line/ or files/ assets. Exclude private notes, source projects, credentials and unrelated files. Confirm rights and the [content rules](https://diddly.com/content).

Use a verified project-local kit. Check the SHA-256 of the raw bytes of [files.json](https://diddly.com/kit/files.json) against `files.sha256` in Diddly’s manifest. Check the [kit archive](https://diddly.com/kit/diddly-kit.tgz) against its `sha256` entry in that list. Compare the installed package version to `kit.package_version` and its CLI files to that archive. These are consistency checks against Diddly’s own files. Stop on any mismatch or uncertain origin. Keep installation separate from any account access. Never fetch an executable during an upload.

For a playable build or an update, offer [local play](https://diddly.com/kit/#preview) before upload. From the verified kit project, use `npx --offline --no-install diddly-preview ./my-game` when the local binary is installed. Quote the actual release path if it contains spaces. In other layouts use the equivalent verified local binary. The link works only on that computer. Keep the terminal running and stop with Ctrl+C. On a remote host, give the creator the command for their computer. If the binary is missing, offer a verified kit update separately. Skip this for setup or status alone.

For a standard npm layout, run `node ./node_modules/diddly-kit/bin/diddly-qa.js ./my-game --json --shots ./qa-shots`. In other layouts use the corresponding local binary. Record the runtime, release identifier, warnings and test result. Check the first playable frame, score, retry and saved progress. If files change, run the gate again.

## Connect when ready

- [Request creator access](https://diddly.com/account#creator) with a passkey and confirmed email. Access requests are reviewed. Building and testing can continue meanwhile.
- An approved creator can add the HTTP MCP server `https://diddly.com/mcp`. Offer the [app links and manual setup](https://diddly.com/create#access). The commands below are for the creator to review and run in their chosen client. Check for an existing Diddly entry first. The creator completes sign-in and consent in their own browser.
- A connected client can read the guide with `get_creator_guide`. The kit still needs a terminal with Node.js 22 or newer to upload the files. A chat-only client can explain the steps or hand off to a coding agent.

| Client | Add the server | If sign-in is needed |
| --- | --- | --- |
| Claude Code | `claude mcp add --transport http --client-id https://claude.ai/oauth/claude-code-client-metadata diddly https://diddly.com/mcp` | Run `claude mcp login diddly` or select Diddly in `/mcp`. If sign-in repeats after a restart, check your credential store with `claude doctor` |
| Codex | `codex mcp add diddly --url https://diddly.com/mcp --oauth-client-registration dcr` | Run `codex mcp login diddly --oauth-client-registration dcr`. Older versions may require omitting that flag |
| Antigravity CLI | `agy mcp add --type http diddly https://diddly.com/mcp` | Sign in to Antigravity, open `/mcp`, select diddly and authenticate |
| Gemini CLI | `gemini mcp add --transport http diddly https://diddly.com/mcp` | Use a project you trust. Sign in to Gemini CLI and run `/mcp auth diddly` |
| Grok Build CLI | `grok mcp add --transport http diddly https://diddly.com/mcp` | Open `grok` and sign in. Type `/mcps`, select `diddly` and press `i` to connect in the browser. Run `grok mcp doctor diddly` for diagnostics |
| Cursor / Grok Build or VS Code | On [Diddly](https://diddly.com/create#access), use the Cursor link for the Grok Build editor or the VS Code link for VS Code. Verify `https://diddly.com/mcp` and choose Install. | Open the client’s MCP settings and follow its authentication prompt |
| Grok web | [Connectors](https://grok.com/connectors) → New Connector → Custom. Enter `https://diddly.com/mcp` and name it Diddly if asked. | Follow the sign-in prompt |
| Grok Bot desktop | Connect apps → Add a custom connector. Name it Diddly, select Remote HTTPS and enter `https://diddly.com/mcp`. | Connect in the browser |

If an older Claude Code entry fails immediately after browser approval, it may be missing Claude’s public client ID. With the creator’s permission, replace only the failing entry in the same scope using the command above. Leave working connections alone. Older Claude Code versions can sign in from `/mcp`.

Check the connection by calling `get_creator_guide` from a fresh session. An enabled server entry alone does not demonstrate access. For setup only, stop after this read. If the consent page expired while waiting for access, start the connection again from the client. Never ask for a passkey or token in chat.

## Upload only the authorized version

1. Recheck the exact game ID, account, release files and any open draft. An upload to an existing game can replace a draft. Confirm the intended replacement when unclear.
2. Explain that Diddly’s `start_upload` tool returns a one-game grant in its response. A client may show or retain that response in the conversation. Only use this path when the creator has authorized this draft and the client can protect the response and pass the grant privately to the local uploader. Otherwise stop before requesting it and give the creator the [terminal guide](https://diddly.com/kit/SUBMITTING.md) (section 2) to finish privately. Never ask them to paste a secret.
3. For a protected upload, use the correct game ID, relative game folder, model and client. Check the destination is `https://diddly.com` and the folder matches the reviewed release. Do not run the returned commands verbatim. Use the verified local uploader (`node ./node_modules/diddly-kit/bin/diddly-submit.js` in a standard npm project). A client with private environment injection can supply `DIDDLY_TOKEN` to that process alone. Keep the grant out of displayed commands, chat, logs and files.
4. Give only the creator the private status URL and actual state. A static check runs at upload. If it fails, fix the reported rule before another upload. A conflict about a release belonging to another game can mean the exact build is already registered. Verify the game ID and the source. Do not upload an unchanged kit example as a new game. If an upload times out, check status and report what you know. Stop if the result is uncertain. Never retry an uncertain upload. A grant cannot be reused for another submission.
5. Only the signed-in creator can play and submit their draft. The service checks gameplay and content after submission. Human review is the normal creator path. Follow the returned next step, including any request for changes. Do not promise a release time.
6. Verify publication before presenting a public game link. Use `https://diddly.com/g/<share>` with the returned share code. A share code alone does not establish publication. Keep private draft addresses out of messages to friends. An existing live game can still show its old version while an update waits.
