# use-gemini-neon

Lets your coding agent hand work to **Gemini's Neon model** in the Gemini web app, and get the result back. Neon gets full access to your machine through [fatmpc-mcp](https://github.com/Wizhill05/fatmpc-mcp), so it can do more than review: it can read and write files, run commands and build things.

## Why

This is most useful if you have a free Google AI Pro account and can use Neon in the Gemini app but not in Antigravity. The model is there in the chat UI, but your coding tools can't reach it. This skill closes that gap: your agent writes the task, a small bridge drives a Gemini chat for it, and Neon works on your machine through the MCP connector.

## What you can use it for

- A second-opinion **code review** of the current changes (Neon runs git and reads the surrounding code itself).
- **Research and analysis** of a project: architecture, a bug hunt, a plan.
- **Writing, editing and building**: scaffold a tool, implement a feature, run the tests and fix what breaks.

## Things to know

- **Neon's work does not show up in your agent's UI.** It runs in a Chrome tab, not in your session. In T3 Code, for example, there is no thread or tool-call stream for it. The agent only sees the answer file Neon hands back and whatever Neon left on disk, so the skill has the agent check the result itself and give you the chat URL.
- **It has real access.** In full mode Neon can read and write anything your user account can. The skill only lets it change files when the request says so, and the build template names the folder it may touch. Read the [fatmpc-mcp security notes](https://github.com/Wizhill05/fatmpc-mcp#security) and consider a VM or a separate user account.
- Everything Neon reads goes to Google as part of the chat.

## Requirements

- A Google account with Neon in the Gemini web app, and Gemini's custom connector (MCP) support
- Linux (the server uses systemd user services and bubblewrap)
- A stable public https URL for the server (a tunnel such as Cloudflare's is fine)
- Chrome or Chromium, and [agent-browser](https://www.npmjs.com/package/agent-browser) (`npm install -g agent-browser`)
- A coding agent that loads `SKILL.md` skills, such as Claude Code

## Install

```bash
# Claude Code
cp -r use-gemini-neon ~/.claude/skills/

# Oh My Pi
cp -r use-gemini-neon ~/.omp/agent/skills/
```

Then ask your agent to use Gemini Neon. The first time, it finds that `ask-gemini` isn't installed and walks you through setup. The steps, which `SKILL.md` spells out in full:

1. Install and start **fatmpc-mcp** ([setup guide](https://github.com/Wizhill05/fatmpc-mcp#quick-start)) and expose it at a public https URL.
2. Add it in Gemini as a custom connector (`https://<your-host>/mcp`), name it `Fatmpc Mcp`, and set its tools to "Always allow".
3. Install `agent-browser` and the bridge (`fatmpc-mcp/bridge/install.sh`).
4. Sign in to Google once in the bridge's Chrome profile.
5. Run the smoke test from the skill.

## Fitting it to your setup

How the bridge reaches a browser is configurable with environment variables: the Chrome executable and profile (so you can reuse a profile you're already signed in to), the debugging port (to attach to a Chrome that is already running), the display for headless machines, the Google account, and the connector name. If your agent already has its own way to drive a logged-in browser, `ask-gemini --print-prompt` prints the exact prompt so the agent can paste it into Gemini itself and then wait for the answer file. The table and the manual procedure are in the "Adapting to your setup" section of [`SKILL.md`](SKILL.md).

## Files

- [`SKILL.md`](SKILL.md): the skill itself, including setup, the request templates for reviews and builds, and troubleshooting.
