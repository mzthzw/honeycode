<div align="center">

<img src="docs/icon.png" width="96" alt="">

<h1>Honeycode</h1>

<p>Every coding agent you pay for, in one Mac window, working as a team.</p>

</div>

![The Honeycode window with a new session open and four accounts ready: two Claude logins, Kimi and Copilot](docs/window.png)

Mention several agents in one message. The first one leads: it plans the job, gives each of the others a piece, and puts the results together.

```
a one-page site for a dentist @claude-p @claude-w @kimi
```

## What you can do with it

- **Use the subscriptions you already have.** Claude Code (two logins), Kimi and GitHub Copilot come set up. Gemini, Codex, Cursor, OpenCode, Cline and goose are one click to add, and other agents that speak the Agent Client Protocol can be added by hand.
- **Run a crew.** Agents work at the same time, message each other mid-job, and you watch all of them live.
- **Keep the whole job in one place.** Conversation, changed files, file browser, web preview and running servers sit side by side.
- **See what you have left.** Usage for each subscription shows before you choose who does the work, where the agent reports it.
- **Keep work and personal apart.** Tasks leaving your enterprise Claude account are checked first, and are held back if the check fails.
- **Stay in the terminal if you prefer.** `ai` is the same engine without the window.

| A session | The crew |
|---|---|
| ![A finished session: conversation in the middle, account, model and usage on the right](docs/session.png) | ![Four subscriptions with their models, sessions and remaining usage](docs/crew.png) |

## Install

You need macOS 15 or later, the Xcode Command Line Tools (`xcode-select --install`) and at least one agent's command-line tool. It is developed on Apple silicon with macOS 26; Intel and older versions build but are untested.

```sh
git clone https://github.com/mzthzw/honeycode.git
cd honeycode
./tools/doctor.sh       # checks your Mac and tells you what's missing
./build.sh --install    # puts Honeycode in Applications
open -a Honeycode
```

For the terminal version, run `./build-ai.sh`, then `build/ai`.

The first launch asks which subscriptions you have and helps you sign in.

## Good to know

Honeycode drives each agent's own command-line tool and makes no network requests of its own. API keys you add are kept in the macOS Keychain. Choose in Settings whether agents must ask before editing files or running commands.

The **[full guide](docs/guide.md)** covers accounts, crews, models, usage, organisation policy, where data is stored and troubleshooting.

## Licence

MIT. Bundled third-party code is listed in the [guide](docs/guide.md#third-party-code).
