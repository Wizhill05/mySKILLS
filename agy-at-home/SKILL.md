---
name: agy-at-home
description: Delegate reviews, research, or builds to the Gemini web app's deeper model via AGY at Home. Use when the user asks for AGY at Home, or for the Gemini web app or its deeper model as a second agent.
---

# AGY at Home

Hands a task to the Gemini web app's Deeper analysis model via `agy-at-home ask` and [AGY at Home](https://github.com/Wizhill05/agy-at-home). (This skill used to be called `use-gemini-neon`.)

## When to use

- Run when the user asks for AGY at Home, or for the Gemini web app or its deeper model as a second agent, or when their agent config specifies it.
- Suits plans, second-opinion reviews, and analysis on medium/hard tasks; build or edit only when asked.
- Never invoke unprompted, as a routine final step, on trivial tasks, or to orchestrate other work.

## Capabilities and limits

- **Tools (MCP server):** `list_files`, `read_file`, `search`, `write_file`, `edit_file`, `run_command` (network, max 600s, no sudo), `start_background` (systemd user unit `agy-at-home-bg-<name>`, full mode only), `stop_background` (full mode only).
- **Access:** Full mode (`ACCESS=full`) reaches any user-accessible path under `bubblewrap` with `no_new_privs`. Hidden: `server/`, `STATE_DIR` (`~/.local/state/agy-at-home`), `~/.config/agy-at-home`, `~/.cloudflared`, `/run/user/<uid>`, Docker and LXD sockets. Read-only: `~/.config/systemd`, `~/.config/environment.d`, `~/.config/autostart`, `~/.ssh`, `~/.gitconfig`, `~/.config/git`, shell startup files (bash, zsh, fish), X session files, `~/.local/bin`, `~/bin`, and home directories on the server's `PATH`. Adjust with `AGY_AT_HOME_HIDDEN`, `AGY_AT_HOME_READONLY`, and `AGY_AT_HOME_WRITABLE` in `~/.config/agy-at-home/server.env`. Sandboxed mode (`WORKSPACE=<dir>`) sees one folder at `/workspace` (no network unless `ALLOW_NETWORK=1`).
- **Visibility:** Runs in a browser outside your agent UI. `agy-at-home ask` streams progress and one line per tool call to stderr (unless `-q`) and prints the answer to stdout, but there are no interactive edit cards—verify everything on disk. Cancelling kills the bridge and closes the tab, though an in-flight server tool call can still finish.
- **Writes:** The bridge tells the model not to change project files unless the request explicitly asks. Edit requests must grant write scope and name the folder.
- **Privacy and concurrency:** Anything the model reads goes to Google; avoid secrets. One task per folder at a time (a new task closes that folder's previous tab). State lives in `<folder>/.agy-at-home/` (auto-excluded in git).

## First-time setup

Run `command -v agy-at-home`. If found, skip to [Running a task](#running-a-task). Otherwise complete this checklist (**user** = user only); see [docs/setup.md](https://github.com/Wizhill05/agy-at-home/blob/main/docs/setup.md) for details:

1. Ensure Linux with systemd, Python 3.10+, `uv` (Python 3.12+), `bubblewrap`, Node.js 18+, a Chromium-based browser, and `npm install -g agent-browser`.
2. Clone [AGY at Home](https://github.com/Wizhill05/agy-at-home) (`git clone https://github.com/Wizhill05/agy-at-home.git ~/agy-at-home`). **user:** set up a stable public HTTPS URL reaching `127.0.0.1:8791` (such as a Cloudflare named tunnel or Tailscale Funnel) and read the [server security notes](https://github.com/Wizhill05/agy-at-home/blob/main/docs/server.md#security).
3. Install the CLI, bridge, inbox, and MCP server from the repo root:
   ```bash
   cd ~/agy-at-home
   ./install.sh --server https://<public-host>
   ```
   Default installs root-owned into `/usr/local` via `sudo`. `PREFIX=~/.local ./install.sh ...` skips sudo, but full-mode tasks can edit `~/.local`, and `$PREFIX/bin` must be added to `PATH=` in `~/.config/agy-at-home/server.env` followed by `agy-at-home server restart`. Pass a folder path after the URL for sandboxed mode, or `--tunnel <file>` for a Cloudflare tunnel service.
4. **user:** In the Gemini web app's Settings → Connectors (`gemini.google.com/u/<n>/customize/connectors`), add `https://<public-host>/mcp`, sign in with `agy-at-home server passphrase`, name it **AGY at Home** (or set `AGY_AT_HOME_CONNECTOR`), and set tools to **Always allow**.
5. **user:** Sign in to Google once without a debugging port, confirm `@AGY` shows **AGY at Home**, then close the browser:
   ```bash
   google-chrome --user-data-dir="$HOME/.config/agy-at-home/browser-profile" https://gemini.google.com
   ```
   Headless servers need `Xvfb` and `x11vnc` once, plus `AGY_AT_HOME_DISPLAY=:99`.
6. Set needed `AGY_AT_HOME_*` values in `~/.config/agy-at-home/config` (typically `AGY_AT_HOME_ACCOUNT`, plus `AGY_AT_HOME_DISPLAY` if headless).
7. Verify setup and run the live check (fix any `FAIL` lines; check `/tmp/agy-at-home-browser.log` on browser errors):
   ```bash
   agy-at-home doctor
   agy-at-home doctor --live
   ```

## Browser and client settings

Settings live in `~/.config/agy-at-home/config` as `KEY=VALUE` lines, or in environment variables (the environment wins).

|Variable|Default|Purpose|
|---|---|---|
|`AGY_AT_HOME_ACCOUNT`|browser default|Pin Google account (also `--account`); aborts on mismatch.|
|`AGY_AT_HOME_CONNECTOR`|`AGY at Home`|Connector name in the Gemini web app's `@` menu.|
|`AGY_AT_HOME_BROWSER_PROFILE`|`~/.config/agy-at-home/browser-profile`|Dedicated browser profile dir (one process per profile).|
|`AGY_AT_HOME_CDP_PORT`|`9226`|DevTools debugging port; reuses running browser if reachable.|
|`AGY_AT_HOME_BROWSER`|first Chrome/Chromium on `PATH`|Browser binary to launch.|
|`AGY_AT_HOME_BROWSER_ARGS`|none|Extra space-separated browser flags.|
|`AGY_AT_HOME_DISPLAY`|unset|X display when shell has none (e.g. `:99`).|
|`AGY_AT_HOME_AGENT_BROWSER`|`agent-browser`|`agent-browser` command.|
|`AGY_AT_HOME_STRIP_PROXY`|off|`1` clears `http_proxy`/`https_proxy`/`all_proxy` from browser processes.|
|`AGY_AT_HOME_TIMEOUT`|`3600`|Default seconds to wait for an answer.|
|`AGY_AT_HOME_WINDOW`|`0`|Default minutes to keep one chat open (`0` closes after each turn).|
|`AGY_AT_HOME_PATH`|none|Extra directories prepended to `PATH`.|

**Using your own browser tools (`bridge --print-prompt`):**
1. Run `agy-at-home bridge -C "<folder>" --new --window 0 --print-prompt < <request-file>` (writes `.agy-at-home/questions/`, prints prompt without opening a browser).
2. Open `https://gemini.google.com/app` (optional `?authuser=<email>`), pick **Deeper analysis** (and Task mode), type `@` + connector name and select it, paste prompt, send.
3. Wait for `<folder>/.agy-at-home/answers/q<N>.md` to stop growing, then read it (click "Allow once" if prompted; use last chat message if no file is written).

If the Gemini web app's UI labels change, update `MODELS` or `start_chat` in `agy_at_home/bridge.py` and re-run `./install.sh`.

## Running a task

1. **Write the request** to a temp file (scratchpad or `/tmp`), or pass a short question as arguments. Include goal, paths, constraints, and answer format; don't paste large diffs/files.
2. **Run in the background** if supported (reviews take minutes; builds longer):
   ```bash
   agy-at-home ask -C "<folder>" -m deep --timeout 1800 < <request-file>
   ```
   The question can come from arguments, piped stdin, or both (piped stdin is wrapped in `<stdin>` tags).
   - `-C DIR` (default `.`): project root or scratch dir (holds `.agy-at-home/`).
   - `-m deep|fast|auto` (default `deep`): `deep` ("Deeper analysis"), `fast` ("Everyday help"), `auto` (current UI selection).
   - `-c`: continue the last `ask` session for that folder (references earlier `.agy-at-home/questions|answers/qN.md` files).
   - `--chat`: turn off Task mode (Task mode is on by default).
   - `--window MIN` (default `0`): keep one chat open for `MIN` minutes (`0` closes after each turn).
   - `--timeout SEC` (default `3600`): seconds to wait (`1800` reviews, `1800`–`3600` builds).
   - `--account EMAIL`: require a specific Google account.
   - `-q`: hide progress and tool-call lines on stderr.
   - Wait for completion (don't poll). Progress, tool lines, and chat URL go to stderr; answer goes to stdout.
   - **Exit codes:** `0` = answered; `1` = timeout, browser error, or account mismatch (report stderr; check folder on build timeouts); `2` = usage error; `3` = no tools even after auto-retry (connector or quota—report instead of looping; retry once if the server just restarted); `4` = `--inbox-only` found no open session (bridge); `130` = interrupted with Ctrl-C (run cancelled and tab closed). Per-chat tool limits mean large builds may need `-c` or a new session.
3. **Verify:** Check findings against code; for edits, check `git status`/`git diff`, created files, and run tests/build.
4. **Report:** conclusions/changes, what held up on verification, files created/modified, and chat URL. Offer suggested fixes; don't apply unasked.

## Review requests

Use git root (`git rev-parse --show-toplevel`) as `-C`, or working dir outside git. Check `git status --short`, `git diff --stat HEAD`, feature-branch base (`git merge-base HEAD origin/main` or `main`/`master`), and untracked files.

```markdown
Please review the recent changes in this project as a careful senior engineer and give a second opinion.

Context: <what the user asked for, and what was changed and why, in 2-5 sentences>
Changes to review: the uncommitted changes (`git diff HEAD`, plus untracked files <list>) <and/or: commits since <base>, `git diff <base>...HEAD`>.
Changed files: <list>

Look at the changed code in context (open the surrounding files and callers, not just the diff) and check:
- correctness and bugs, including edge cases and anything the change breaks elsewhere
- whether the change does what the context says it should
- security, error handling, and performance problems
- readability and consistency with the rest of the codebase
<any focus the user mentioned>

This is a review only. Don't change any files.

Answer format:
1. Verdict: "Looks good" or "Needs changes", with one sentence why.
2. Findings, most severe first. For each: severity (high/medium/low), file:line, what's wrong, why it matters, and a concrete fix.
3. Anything you couldn't check.
If you find nothing significant, say so plainly; don't invent issues.
```

## Tasks that change files

1. **Snapshot:** Record `git status --short` and `HEAD` (or folder contents). Ask before committing/stashing uncommitted work.
2. **Scope writes:** Explicitly permit edits, name the allowed folder, and forbid out-of-scope changes.
3. **Require a manifest:** Files created/modified/deleted, side-effect commands, how to run/test, and anything unfinished.
4. **No concurrent edits** to the same files while the task runs.
5. **Inspect after:** Diff, run tests/build, and check `systemctl --user list-units 'agy-at-home-bg-*'` for stray background units; report any stopped or left running.
6. **No unapproved destructive/external actions** (delete, push, deploy, messaging) without explicit user approval.

```markdown
<Goal: what to build or change, and why, in a few sentences.>

Where: work in <folder>. You may create and edit files under it. Don't modify anything outside it, and don't commit, push, deploy or delete anything.
Requirements:
- <stack, style, constraints>
- <acceptance criteria: how we'll know it works>

Run it/test it yourself before handing in, and fix what breaks.

Answer format:
1. What you did, in a few sentences.
2. Every file created, modified or deleted, with a one-line note each.
3. Commands with side effects (installs, background processes) and how to run or test the result.
4. Anything unfinished, assumed or unsure.
```
