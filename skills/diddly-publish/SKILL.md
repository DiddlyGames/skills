---
name: diddly-publish
description: Prepare a Diddly release, connect a creator’s coding agent, upload an authorized private draft or check a submission. Use for an existing Diddly project, MCP setup, upload limits, review feedback or a live version update.
license: MIT
---

# From a tested game to a private draft

Find out which result the user wants. A local check, connecting an app, uploading a draft and choosing to submit it are separate actions. Stop at the requested stage.

## Prepare without an account

Check the [kit manifest](https://diddly.com/kit/index.json) and [submission guide](https://diddly.com/kit/SUBMITTING.md). Verify runtime support, title, genres, ID and intended creator. Preserve the same ID for updates. Inspect the actual release inputs, including game.js, spec.json and any b/, line/ or files/ assets. Exclude private notes, source projects, credentials and unrelated files. Confirm rights and the [content rules](https://diddly.com/content).

Run the installed kit with `npx diddly-qa ./my-game --json --shots ./qa-shots`. Record the runtime, release identifier, warnings and test result. Check the first playable frame, score, retry and saved progress. If files change, run the gate again.

## Connect when ready

- [Request creator access](https://diddly.com/account#creator) with a passkey and confirmed email. Access requests are reviewed. Building and testing can continue meanwhile.
- An approved creator can add the HTTP MCP server `https://diddly.com/mcp`. Offer the [app links and manual setup](https://diddly.com/create#access). Use the matching command below only if asked to configure that client. Inspect its existing Diddly entry first. Preserve other settings. The creator completes sign-in and consent in their own browser.
- A connected client can read the guide with `get_creator_guide`. The kit still needs a terminal with Node.js 22 or newer to upload the files. A chat-only client can explain the steps or hand off to a coding agent.

| Client | Add the server | If sign-in is needed |
| --- | --- | --- |
| Claude Code | `claude mcp add --transport http diddly https://diddly.com/mcp` | Open `/mcp` and select Diddly. If sign-in repeats after a restart, check your credential store with `claude doctor` |
| Codex | `codex mcp add diddly --url https://diddly.com/mcp --oauth-client-registration dcr` | Run `codex mcp login diddly --oauth-client-registration dcr`. Older versions may require omitting that flag |
| Antigravity CLI | `agy mcp add --type http diddly https://diddly.com/mcp` | Sign in to Antigravity, open `/mcp`, select diddly and authenticate |
| Gemini CLI | `gemini mcp add --transport http diddly https://diddly.com/mcp` | Use a project you trust. Sign in to Gemini CLI and run `/mcp auth diddly` |
| Grok Build CLI | `grok mcp add --transport http diddly https://diddly.com/mcp` | Open `grok` and sign in. Type `/mcps`, select `diddly` and press `i` to connect in the browser. Run `grok mcp doctor diddly` for diagnostics |
| Cursor / Grok Build or VS Code | On [Diddly](https://diddly.com/create#access), use the Cursor link for the Grok Build editor or the VS Code link for VS Code. Verify `https://diddly.com/mcp` and choose Install. | Open the client’s MCP settings and follow its authentication prompt |
| Grok web | [Connectors](https://grok.com/connectors) → New Connector → Custom. Enter `https://diddly.com/mcp` and name it Diddly if asked. | Follow the sign-in prompt |
| Grok Bot desktop | Connect apps → Add a custom connector. Name it Diddly, select Remote HTTPS and enter `https://diddly.com/mcp`. | Connect in the browser |

Check the connection by calling `get_creator_guide` from a fresh session. An enabled server entry alone does not demonstrate access. For setup only, stop after this read. If the consent page expired while waiting for access, start the connection again from the client. Never ask for a passkey or token in chat.

## Upload only the authorized version

1. Recheck the exact game ID, account, release files and any open draft. An upload to an existing game can replace a draft. Confirm the intended replacement when unclear.
2. Prefer the connected server’s `start_upload` tool for a one-game grant. Pass the game ID, actual folder, model and client. Verify the returned command names the intended folder before running it. Use the installed kit to upload the approved folder. A creator token configured privately by the user is an alternative. Keep credentials in a protected process environment, out of displayed commands, transcripts, logs and files.
3. Give the creator the private status URL and actual state. A static check runs at upload. If it fails, fix the reported rule before another upload. A conflict about a release belonging to another game can mean the exact build is already registered. Verify the game ID and the source. Do not upload an unchanged kit example as a new game. After a timeout inspect submission status before retrying. A grant cannot be reused for another submission.
4. Only the signed-in creator can play and submit their draft. The service checks gameplay and content after submission. Human review is the normal creator path. Follow the returned next step, including any request for changes. Do not promise a release time.
5. Verify publication before presenting a public game link. Use the returned share code. An existing live game can still show its old version while an update waits.
