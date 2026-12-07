---
name: use-gemini-neon
description: Delegate reviews, research, or builds to Gemini's Neon model. Use when the user asks for Gemini or Neon.
---

# Use Gemini Neon

Hands a task to Gemini's Neon model via `ask-gemini` and [fatypc](https://github.com/Wizhill05/fatypc).

## When to use

- Run when the user asks for Gemini or Neon, or when their agent config specifies it.
- Suits plans, second-opinion reviews, and analysis on medium/hard tasks; build or edit only when asked.
- Never invoke unprompted, as a routine final step, on trivial tasks, or to orchestrate other work.

## Capabilities and limits

- **Tools (fatypc):** `list_files`, `read_file`, `search`, `write_file`, `edit_file`, `run_command` (network, max 600s, no sudo), `start_background`, `stop_background`.
- **Access:** Full mode reaches any user-accessible path. Hidden: fatypc dir, `~/.cloudflared`, `/run/user/<uid>`, Docker/LXD sockets. Read-only: `~/.ssh`, `~/.config/systemd`, shell startup files (`FATYPC_HIDDEN`/`FATYPC_READONLY` restrict more). Sandboxed mode sees one folder (optional network).
- **No UI visibility:** Runs in Chrome, not your session. You see only its answer file and disk changes, and can't watch or interrupt it—verify everything.
- **Writes:** The wrapper tells Neon not to change project files unless the request explicitly asks. Edit requests must grant write scope and name the folder.
- **Privacy & concurrency:** Anything Neon reads goes to Google; avoid secrets. One task per folder at a time (a new task closes that folder's tab). State lives in `<folder>/.gemini/` (auto-excluded in git).

## First-time setup

Run `command -v ask-gemini`. If found, skip to [Running a task](#running-a-task). Otherwise complete this checklist (**user** = user only):

1. Install [fatypc](https://github.com/Wizhill05/fatypc#quick-start). **user:** set up a public HTTPS URL and read its [security notes](https://github.com/Wizhill05/fatypc#security).
2. **user:** In Gemini Settings → Connectors (`gemini.google.com/u/<n>/customize/connectors`), add `https://<public-host>/mcp`, sign in with `./run.sh passphrase`, name it **Fatypc** (or set `GEMINI_APP_NAME`), and set tools to "Always allow". Needs Neon.
3. Ensure Chrome/Chromium (`command -v google-chrome chromium`) and `npm install -g agent-browser`.
4. In fatypc, run `(cd bridge && ./install.sh)` (sudo to `/usr/local/bin`; `PREFIX=~/.local/bin` skips sudo, but full-mode Gemini can edit it).
5. **user:** Sign in once: `google-chrome --user-data-dir=$HOME/.config/fatypc/chrome-profile https://gemini.google.com`, then close (headless needs VNC/virtual display once).
6. Export needed `GEMINI_*` vars (typically `GEMINI_ACCOUNT`, plus `GEMINI_DISPLAY` if headless).
7. Smoke test (expect `OK`; check `<tmpdir>/fatypc-chrome.log` on Chrome errors):
   ```bash
   mkdir -p /tmp/neon-test && echo "Connectivity test: don't read or change files, just hand in the single word OK." \
     | ask-gemini -C /tmp/neon-test --model neon --task --new --window 0 --timeout 600
   ```

## Browser setup

|Variable|Default|Purpose|
|---|---|---|
|`GEMINI_ACCOUNT`|browser default|Pin Google account (also `--account`); aborts on mismatch.|
|`GEMINI_CHROME_PROFILE`|`~/.config/fatypc/chrome-profile`|Chrome profile dir (one instance per profile).|
|`GEMINI_CDP_PORT`|`9226`|Debug port; reuses running Chrome if reachable.|
|`GEMINI_CHROME`|`google-chrome`, `google-chrome-stable`, `chromium`, `chromium-browser`|Browser binary.|
|`GEMINI_CHROME_ARGS`|none|Extra space-separated Chrome flags.|
|`GEMINI_DISPLAY`|unset|`DISPLAY` when shell has none (e.g. `:99`).|
|`GEMINI_AGENT_BROWSER`|`agent-browser`|`agent-browser` command.|
|`GEMINI_APP_NAME`|`Fatypc`|Connector name in Gemini's `@` menu.|
|`GEMINI_STRIP_PROXY`|off|`1` strips `http_proxy`/`https_proxy`/`all_proxy` from browser processes.|

**Using your own browser tools (`--print-prompt`):**
1. Run `ask-gemini -C "<folder>" --new --window 0 --print-prompt < <request-file>` (writes `.gemini/questions/`, prints prompt without opening Chrome).
2. Open `https://gemini.google.com/app` (optional `?authuser=<email>`), pick Neon (and Task mode), type `@` + connector name and select it, paste prompt, send.
3. Wait for `<folder>/.gemini/answers/q<N>.md` to stop growing, then read it (click "Allow once" if prompted; use last chat message if no file is written).

If Gemini UI labels change, update `MODELS` or `start_chat` in `ask_gemini.py`.

## Running a task

1. **Write the request** to a temp file (scratchpad or `/tmp`). Include goal, paths, constraints, and answer format; don't paste large diffs/files.
2. **Run in the background** if supported (reviews take minutes; builds longer):
   ```bash
   ask-gemini -C "<folder>" --model neon --task --new --window 0 --timeout 1800 < <request-file>
   ```
   - `-C`/`--project` (default `.`): project root or scratch dir (holds `.gemini/`).
   - `--model`: `neon`, `deep`, `hydrogen`, `fast`, `auto` (default: current UI selection).
   - `--task`: Task mode for multi-step work; omit for quick questions.
   - `--new`: fresh chat (avoids carrying over tool-call usage).
   - `--window` (default `10`): follow-up minutes (`0` = one-shot; omit `--new` for follow-ups).
   - `--timeout` (default `900`): wait seconds (`1800` reviews, `1800`–`3600` builds).
   - `--inbox-only`: queue for an open session without touching Chrome.
   - Wait for completion (don't poll). Progress/URL go to stderr; answer to stdout.
   - **Exit codes:** `0` = answered; `1` = timeout/browser error (report stderr; check folder on build timeouts); `3` = no tools even after auto-retry (quota likely exhausted—report instead of looping; retry once if fatypc just restarted); `4` = `--inbox-only` found no live session. Per-chat tool limits mean large builds may need a follow-up (`--window`) or new chat.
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
4. **No concurrent edits** to the same files while Neon runs.
5. **Inspect after:** Diff, run tests/build, and check `systemctl --user list-units 'mcp-bg-*'` for stray background units; report any stopped or left running.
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
