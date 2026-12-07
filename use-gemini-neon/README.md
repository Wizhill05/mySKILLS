# use-gemini-neon

A coding-agent skill that delegates reviews, research, and builds to **Gemini's Neon model** in the Gemini web app, using [fatypc](https://github.com/Wizhill05/fatypc) for direct machine access.

## Why

Useful when you have Neon in the Gemini web app (for example via a free Google AI Pro account) but not in your coding tools. Your agent writes a task, the `ask-gemini` bridge drives a Gemini chat, and Neon works on your machine through the MCP connector.

## What you can use it for

- **Second-opinion code reviews** (Neon runs git and inspects surrounding code itself).
- **Research and analysis** (architecture, debugging, implementation plans).
- **Writing, editing, and building** (scaffolding, features, running tests, fixing failures).

## Security and visibility

- **Runs outside your agent UI:** Neon works in a Chrome tab, so there is no tool-call stream or edit card in your agent session. The skill instructs your agent to verify Neon's output on disk and return the chat URL.
- **Real machine access:** In full mode, Neon can read and write anything your user account can. Read the [fatypc security notes](https://github.com/Wizhill05/fatypc#security) and prefer a VM or dedicated user account.
- **Data sent to Google:** Everything Neon reads is sent to Google as part of the chat.

## Requirements

- A Google account with Neon and custom MCP connector support in the Gemini web app
- Linux with systemd user services, `uv`, and `bubblewrap`
- A stable public HTTPS URL reaching fatypc (e.g. a Cloudflare tunnel)
- Chrome or Chromium and [agent-browser](https://www.npmjs.com/package/agent-browser) (`npm install -g agent-browser`)
- A coding agent that loads `SKILL.md` skills (e.g. Claude Code, Oh My Pi)

## Install

```bash
# Claude Code
cp -r use-gemini-neon ~/.claude/skills/

# Oh My Pi
cp -r use-gemini-neon ~/.omp/agent/skills/
```

Then ask your agent to use Gemini Neon. On first run, it detects that `ask-gemini` is missing and walks you through setup.

## Skill reference

See [`SKILL.md`](SKILL.md) for the setup checklist, `GEMINI_*` browser configuration and `--print-prompt` workflow, command flags, and review/build templates.
