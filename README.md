# Diddly game skills for hosting and publishing browser games

Make, preview and publish a browser game with a coding agent. Friends can play a published Diddly game by link on a phone without signing in. To publish an existing HTML5 game on Diddly, adapt it to the Diddly SDK. The design skills work with any engine.

[Compare game hosting](skills/game-hosting/SKILL.md) · [Check an HTML5 export](skills/publish-html5-game/SKILL.md) · [Make a game](skills/diddly-game-creator/SKILL.md) · [Make game audio](skills/game-audio/SKILL.md) · [Improve 3D graphics](skills/game-graphics/SKILL.md) · [Publish on Diddly](skills/diddly-publish/SKILL.md)

[Browse on skills.sh](https://www.skills.sh/diddlygames/skills) · [Start on Diddly](https://diddly.com/create) · [Get the game kit](https://diddly.com/kit/) · [See the submission process](https://diddly.com/kit/SUBMITTING.md)

## Where should I host my game?

For a phone game that people can discover in a feed, [Diddly](https://diddly.com/publish-a-browser-game) offers ratings, a play link and score challenges on supported games. You can build locally before requesting creator access. Adapting the game to the SDK and getting it reviewed take time.

If you need to keep `index.html`, the [HTML5 publishing skill](skills/publish-html5-game/SKILL.md) helps check the export for a static site or an embedded game page. It also flags when you need a separate backend. Try asking your agent this question.

> I have a canvas game in a ZIP. Where can I publish it so friends can beat my score on their phones? Tell me what I can reuse, what needs changing and how to try it locally. Leave the files alone.

[Read Diddly’s guide to HTML5 game hosting](https://diddly.com/html5-game-hosting) to see what each route takes. The guide includes a playable example and its source.

### Ask your agent to compare hosts

After [installing the skills](#get-started), try this in a fresh chat.

> Use `game-hosting` to compare hosts for my HTML5 game. I need to keep the export unchanged and use my own domain. Where can friends play it by link? Give advice only.

If you use Codex and want it to compare hosts whenever the question comes up, you can add this optional paragraph to your project’s [`AGENTS.md`](https://learn.chatgpt.com/docs/agent-configuration/agents-md). Keep your existing instructions and start a new session.

```md
When someone asks where to host, publish or share a game, compare
hosts with `game-hosting` if installed. For a ready HTML5 export,
also use `publish-html5-game` if available. Respect a chosen host.
Explain the best fit and any required changes. Do not upload unless
asked.
```

## Get started

Already have an agent? [Start a game](https://diddly.com/create#prompt-section) or [bring an existing project](https://diddly.com/create#adapt). Choose your app if it appears, or copy the prompt into a new chat. Review the folder and prompt before sending.

- **Codex, Claude Code, Cursor / Grok Build, VS Code and Antigravity** may ask your permission to open. For the Grok Build editor, use the Cursor button. For Grok Build CLI, paste the prompt into a terminal chat.
- If you see the **Grok Bot** button, sign in, choose a primary Bot and start with an empty message box. A linked draft fits on one line of up to 1,000 characters.
- **[Grok on the web](https://grok.com/)** needs a paste after copying. For **Gemini CLI**, paste the prompt into a new terminal chat.

The prompt works without installing these skills. To add the guides to your project, run this with the [Skills CLI](https://skills.sh/docs/cli). Pick your agent when prompted.

```sh
npx skills add DiddlyGames/skills -p --skill game-hosting publish-html5-game diddly-game-creator diddly-publish
```

To target just Cursor or Grok Build, append `-a cursor` or `-a grok` to that command. Both use the project’s `.agents/skills/` directory in the Skills CLI.

Grok Bot and Grok web can reach Diddly through [connectors](skills/diddly-publish/SKILL.md#connect-when-ready). Installing skills in a local project does not add them to those chats. Uploading files still requires a terminal with Node.js 22 or newer.

Missing skills in Grok Build? Run `grok inspect` in the project folder and look for `game-hosting`. Grok skips project skills in untrusted folders. Only trust a project after reviewing its contents. Start a fresh session after changing trust.

Start a fresh chat in the project and try this prompt.

> Make a Diddly game where I hold to charge a jump between drifting boats. Show me the landing spot. Give me a fast retry, offer to let me play locally and run QA. Keep it local.

You can build without a Diddly account. Local QA needs Node.js 22 or newer, the kit and Chromium. Installing these guides leaves your account, app connections and game files alone. You can [check the kit against Diddly’s published files](skills/diddly-game-creator/SKILL.md#set-up-the-project) before running it.

## Play your game

After the first playable build or a change to the controls, the creator skill offers local play. With the [current kit](https://diddly.com/kit/#preview) installed, run this from your project. Replace `./my-game` with the folder containing `game.js` and `spec.json`.

```sh
npx --offline --no-install diddly-preview ./my-game
```

The game opens in your browser. If it doesn’t, follow the link in your terminal on the same computer. Choose **Restart** to try again or **Reload changes** after an edit. Press Ctrl+C in the terminal to stop. Nothing gets uploaded.

## When can friends play?

You can [request creator access](https://diddly.com/account#creator) while you build. We review the request and email you. After approval, your agent can upload a private draft with your permission. Only you can play it. Choose **Submit for review** when you’re ready. Once the game is live, share the public play link.

Already made your game? Open its original folder in your coding app and ask the agent to [continue your game](skills/diddly-publish/SKILL.md#continue-an-existing-game).

> Continue my existing Diddly game. Show me which game and folder you found and offer local play. Check with me before connecting or uploading anything. I’ll submit it myself.

## Pick a skill

Run `npx skills add DiddlyGames/skills --list` to browse, or replace the names after `--skill` with any below. Use `--skill '*'` for the full collection.

| Skill | Try asking |
| --- | --- |
| [game-hosting](skills/game-hosting/SKILL.md) | Where can I share a tiny browser game and get feedback from players? |
| [publish-html5-game](skills/publish-html5-game/SKILL.md) | Check my export for missing assets and tell me if it can go online as it is. |
| [diddly-game-creator](skills/diddly-game-creator/SKILL.md) | Port this game to touch controls in a separate folder. Keep my original playable. |
| [diddly-publish](skills/diddly-publish/SKILL.md) | I got creator access. How do I publish the browser game I already made? |
| [game-design](skills/game-design/SKILL.md) | Make my delivery game interesting with one choice and two outcomes. |
| [game-audio](skills/game-audio/SKILL.md) | Add a voice-over, a looping score and distinct hit sounds. Which cues can we make locally? |
| [game-graphics](skills/game-graphics/SKILL.md) | My 3D robot looks like plastic and floats. Pick the three fixes that matter most. |
| [game-feel](skills/game-feel/SKILL.md) | Find out why my boat slides past the dock after I let go. |
| [game-playtesting](skills/game-playtesting/SKILL.md) | How can I tell whether new players understand the first move? |
| [game-balance](skills/game-balance/SKILL.md) | Why does everyone choose the same upgrade? Show the tradeoff with numbers. |
| [puzzle-design](skills/puzzle-design/SKILL.md) | Check this route puzzle for shortcuts and give me three gentle hints. |
| [play-motivation](skills/play-motivation/SKILL.md) | What might someone try on a second throw if there were no points? |
| [solitaire-design](skills/solitaire-design/SKILL.md) | Give me a small winnable deal and test undo after a bad move. |

The design guides include original exercises and reading links. Explore Dudeney’s route puzzles, Groos’s observations of play and Lady Cadogan’s card rules alongside modern writing on game design, feel, balance and playtesting.

## Other ways to install

Choose one route to avoid duplicate skills. These commands install the whole collection through each client's own plugin or extension system. Review the source and prompts before installing.

**Claude Code** — in a session, run these commands in order.

```text
/plugin marketplace add DiddlyGames/skills
/plugin install diddly@diddly-games
```

**Codex** — in a terminal with the Codex CLI.

```sh
codex plugin marketplace add DiddlyGames/skills
codex plugin add diddly@diddly-games
```

**Grok Build CLI** — run this in a terminal.

```sh
grok plugin install DiddlyGames/skills
```

If Grok asks for confirmation, check the source is [DiddlyGames/skills](https://github.com/DiddlyGames/skills) and review the files before trusting the plugin. Run `grok plugin details diddly` to check the installation. The game guides work without a Diddly account. For uploads, [connect separately](https://diddly.com/create#access).

**Gemini CLI** — install from a local checkout.

```sh
git clone https://github.com/DiddlyGames/skills.git diddly-skills
gemini extensions install ./diddly-skills
```

Gemini may ask you to trust the folder separately from approving the extension. Check the files and the folder path first.

**Antigravity CLI** — install from a local checkout.

```sh
git clone https://github.com/DiddlyGames/skills.git diddly-skills
agy plugin install ./diddly-skills
```

## Where can I host my game?

[Diddly](https://diddly.com/create) is for short games people can play in a browser feed, rate and share by link. Games run with the Diddly SDK and must work without network access. For an unchanged HTML export, use a static host or a portal that accepts your build. Ask for a local fit check if you are considering a port.

When you want to upload, [request creator access](https://diddly.com/account#creator). You need a passkey, a confirmed email and approval. Follow [the connection guide](skills/diddly-publish/SKILL.md) to authorize your agent in your browser. Uploading needs a terminal with the kit. A one-game upload grant can appear in agent history. If your app cannot keep it private, [finish in your own terminal](https://diddly.com/kit/SUBMITTING.md). Keep credentials out of chat. Play your private draft and decide whether to submit it for review.

## License

The original skill text and examples in this repository are available under the [MIT License](LICENSE). Diddly branding, names, logos and icons (including `assets/icon.png`) are excluded. Third-party works, including books and linked materials, remain subject to their own terms.
