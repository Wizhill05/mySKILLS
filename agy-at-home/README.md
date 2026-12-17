# agy-at-home

A coding-agent skill that delegates reviews, research, and builds to the **Gemini web app's Deeper analysis model**, using [AGY at Home](https://github.com/Wizhill05/agy-at-home) for direct machine access.

## Why

Useful when you have Deeper analysis (or Everyday help) in the Gemini web app but not in your coding tools. Your agent runs `agy-at-home ask`, which drives a browser chat, and the model works on your machine through the **AGY at Home** MCP connector.

## What you can use it for

- **Second-opinion code reviews** (the model runs git and inspects surrounding code itself).
- **Research and analysis** (architecture, debugging, implementation plans).
- **Writing, editing, and building** (scaffolding, features, running tests, fixing failures).

## Security and visibility

- **Runs outside your agent UI:** Tasks run in a browser tab. `agy-at-home ask` prints progress and one line per tool call to stderr, but there are no interactive edit cards in your agent session. The skill instructs your agent to verify changes on disk and return the chat URL.
- **Real machine access:** In full mode, the model can read and write anything your user account can (outside protected paths). Read the [AGY at Home server security notes](https://github.com/Wizhill05/agy-at-home/blob/main/docs/server.md#security) and prefer a VM, a dedicated user account, or sandboxed mode.
- **Data sent to Google:** Everything the model reads is sent to Google as part of the chat.

## Requirements

- A Google account with Deeper analysis and custom MCP connector support in the Gemini web app
- Linux with systemd user services, Python 3.10+, `uv` (Python 3.12+), `bubblewrap`, and Node.js 18+
- A stable public HTTPS URL reaching the MCP server on `127.0.0.1:8791` (e.g. Cloudflare named tunnel or Tailscale Funnel)
- A Chromium-based browser and [agent-browser](https://www.npmjs.com/package/agent-browser) (`npm install -g agent-browser`)
- A coding agent that loads `SKILL.md` skills (e.g. Claude Code, Oh My Pi)

## Install

```bash
# Claude Code
cp -r agy-at-home ~/.claude/skills/

# Oh My Pi
cp -r agy-at-home ~/.omp/agent/skills/
```

Then ask your agent to use AGY at Home (or the Gemini web app's deeper model). On first run, it detects that `agy-at-home` is missing and walks you through setup.

## Skill reference

See [`SKILL.md`](SKILL.md) for the setup checklist, `AGY_AT_HOME_*` settings, the `bridge --print-prompt` workflow, `agy-at-home ask` flags, and review/build templates.
