<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/monimemo-logo-dark.svg">
    <img src="docs/monimemo-logo.svg" alt="Monimemo" width="420">
  </picture>
</p>

<p align="center">Turn your AI coding agent into a teacher that remembers you.</p>

Tell it what you want to learn and why. It builds short lessons at your level, makes Anki flashcards from each one, and checks what stuck before teaching you more.

## Features

- **Any topic, any agent.** Works with Claude Code, opencode, Codex CLI, Gemini CLI, Cursor and VS Code out of the box.
- **Interviews you first.** Asks why you're learning and how you want to be taught (warm, formal, Socratic, your language).
- **Trusted sources.** Searches for high-trust material instead of relying on what the model remembers.
- **Short lessons.** One idea per lesson, 6 to 7 minutes, with a quiz that explains every answer.
- **Spaced repetition.** Each lesson adds flashcards to its own Anki deck. Next session, the teacher reads your Anki stats and revisits what didn't stick.
- **Plain files, local.** Mission, lessons and notes are text files in `topics/<topic>/`. No database. `topics/` is git-ignored, so your learning stays private.
- **A hub to read it all.** A local, read-only Next.js app for your topics, lessons, quizzes and review stats.

## Install

You need:

- [Anki](https://apps.ankiweb.net/) 25.07+ with the [Anki MCP Server](https://github.com/ankimcp/anki-mcp-server-addon) add-on: **Tools → Add-ons → Get Add-ons…**, code `124672614`, then restart Anki.
- [Node.js](https://nodejs.org/) 20+
- An AI coding agent

```bash
git clone https://github.com/AdelFetner/Monimemo.git
cd Monimemo/hub && npm install && npm run dev   # hub at http://localhost:3000
```

## Use

Keep Anki and the hub open. In another terminal, create a folder per topic and start your agent there:

```bash
cd Monimemo
mkdir -p topics/http-status-codes && cd topics/http-status-codes
claude            # or opencode, codex, gemini...
```

Then run (or just ask to learn it, if your agent has no slash commands):

```
/teach HTTP status codes
```

Approve the `anki` MCP server the first time. Run `/teach` again from the same folder to pick up where you left off.

**Other agents:** the config for each one is already in the repo. Windsurf only reads global MCP config: add `{"mcpServers": {"anki": {"serverUrl": "http://127.0.0.1:3141/"}}}` to `~/.codeium/windsurf/mcp_config.json`. For any other agent, point its MCP config at `http://127.0.0.1:3141/` and have it read [`AGENTS.md`](AGENTS.md).

**Privacy:** your files stay on your machine, but what you say to the agent goes to its AI provider. Cards sync only if you turn on AnkiWeb.

## Credits

Built on [Matt Pocock's teach skill](https://www.aihero.dev/learn-anything-with-my-teach-skill) and the [Anki MCP Server](https://github.com/ankimcp/anki-mcp-server-addon).
