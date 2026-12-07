---
name: use-gemini-neon
description: Hand a task to Gemini's Neon model in the Gemini web app and get its answer back. Neon has full access to the machine through the fatmpc-mcp connector, so it can read and write files, run commands and build things, not only review code. Use it for second-opinion code reviews, plans, research and analysis, or builds, when the user asks for Gemini or Neon (or the user's own agent config says to). Its work does not show up in the agent's UI. Includes first-time setup.
---

# Use Gemini Neon

Sends a task to Gemini's Neon model in a new chat in a Chrome the bridge controls, and returns its answer. Neon works through the [fatmpc-mcp](https://github.com/Wizhill05/fatmpc-mcp) server, so it acts directly on this machine. It is useful when the user has access to Neon in the Gemini app (for example through a free Google AI Pro account) but not in their coding tools.

## When to use it

- Use it when the user asks for Gemini or Neon: "get Neon to review this", "ask Gemini to look into X", "have Neon build Y".
- It suits plans, second opinions, reviews and analysis on medium and hard tasks. Use it as a builder only when the user asks for that.
- If the user's own agent config says when to use Neon (a model-selection policy, for example), follow that. Otherwise don't reach for it on your own initiative, as a routine last step, or on trivial tasks.
- Don't use it to orchestrate other work.

## What Neon can do

fatmpc-mcp gives Gemini eight tools: `list_files`, `read_file`, `search`, `write_file`, `edit_file`, `run_command`, `start_background` and `stop_background`. In practice:

- **Read anything on the machine.** The whole filesystem is visible, not only the project folder.
- **Write and edit files.** Same reach: any path the user account can write.
- **Run shell commands** with network access: git, package managers, compilers, test runners, curl, scripts. No sudo. A command is limited to 10 minutes, but `start_background` keeps dev servers and watchers running.
- **Build things.** It can scaffold a project, install dependencies, write code, run it and fix it.
- **Off limits:** the fatmpc-mcp folder and `~/.cloudflared` are hidden, and `~/.ssh`, `~/.config/systemd` and the shell startup files are read-only. The user can protect more paths with `FATMPC_HIDDEN` and `FATMPC_READONLY`.

If the server runs in sandboxed mode instead (one folder, optional network), Neon only sees that folder.

Two things to keep in mind:

- **None of this shows up in your own UI.** Neon runs in a Chrome tab, not in your agent session (in T3 Code, for example, there is no thread, no tool-call stream, no file-edit cards). You only see what it hands back in its answer, and whatever it left on disk. You can't watch it or interrupt it from here, so treat what it did as unverified until you check.
- **It has real write access, and it only writes when told to.** The wrapper prompt tells Gemini not to change project files unless the request explicitly asks it to. A request that wants changes must say so, and should say where.

## First-time setup

Check first: `command -v ask-gemini`. If it prints a path, setup is done; skip to [Steps](#steps). If not, work through this list. Do the parts you can do yourself, and ask the user for the parts only they can do (marked **user**).

1. **Run the fatmpc-mcp server.** Follow the [README](https://github.com/Wizhill05/fatmpc-mcp#quick-start). In short:
   ```bash
   git clone https://github.com/Wizhill05/fatmpc-mcp.git && cd fatmpc-mcp
   ./install.sh https://<public-host>            # full access; add a folder path for sandboxed mode
   ```
   It needs `uv`, `bubblewrap` and systemd user services. **user:** decide how the machine gets a stable public https URL (a Cloudflare named tunnel on their own domain is what the README walks through; any tunnel works) and read the security section, since this is whole-machine access.
2. **Add the connector in Gemini.** **user:** in the Gemini web app, go to Settings → Connectors (`gemini.google.com/u/<n>/customize/connectors`), add a custom app with the URL `https://<public-host>/mcp`, and enter the passphrase on the login page that opens (`./run.sh passphrase` in the fatmpc-mcp folder prints it). Name it **Fatmpc Mcp** (or set `GEMINI_APP_NAME` to whatever name they chose). Set its tools to "Always allow" so unattended runs don't stall on permission prompts. The account needs Neon in its model picker.
3. **Install the browser tooling.**
   - Chrome or Chromium: `command -v google-chrome chromium`.
   - [agent-browser](https://www.npmjs.com/package/agent-browser), which the bridge uses to drive Chrome: `npm install -g agent-browser`.
4. **Install the bridge** from the fatmpc-mcp folder: `(cd bridge && ./install.sh)`. It puts `ask-gemini` and `gemini-inbox` in `/usr/local/bin` as root-owned files (sudo). `PREFIX=~/.local/bin ./install.sh` installs without sudo, but then Gemini can edit those files in full-access mode.
5. **Sign in to Google once** in the bridge's Chrome. **user:** start the browser the bridge will use, with `google-chrome --user-data-dir=$HOME/.config/fatmpc-mcp/chrome-profile https://gemini.google.com` (adjust the executable and profile to match `GEMINI_CHROME` and `GEMINI_CHROME_PROFILE`), sign in with the Google account that has Neon, then close it. The login stays in that profile. A headless machine needs a way to see the browser once (VNC, a remote desktop, or a virtual display).
6. **Set the configuration** (see the table below) in the shell profile or wherever your agent's environment is set. Usually only `GEMINI_ACCOUNT` is worth setting, plus `GEMINI_DISPLAY` on a headless machine.
7. **Smoke test**, in an empty scratch folder:
   ```bash
   mkdir -p /tmp/neon-test && echo "Connectivity test: don't read or change files, just hand in the single word OK." \
     | ask-gemini -C /tmp/neon-test --model neon --task --new --window 0 --timeout 600
   ```
   It should print `OK` after about a minute. If it doesn't, see [Troubleshooting](#troubleshooting).

## Adapting to your setup

The defaults assume `ask-gemini` starts its own Chrome with a dedicated profile and drives it with agent-browser. Everything about how the browser is reached can be changed without editing code:

| Variable | Default | Use it to |
|---|---|---|
| `GEMINI_ACCOUNT` | browser's default account | Pin the Google account. The run stops if Gemini shows another one. |
| `GEMINI_CHROME_PROFILE` | `~/.config/fatmpc-mcp/chrome-profile` | Reuse a Chrome profile you're already signed in to. Only one Chrome can own a profile, so close it first or point at the one that's running. |
| `GEMINI_CDP_PORT` | `9226` | Attach to a Chrome that is already running with remote debugging on this port. If something answers on the port, `ask-gemini` reuses it instead of starting Chrome. |
| `GEMINI_CHROME` | first of `google-chrome`, `chromium`, … | Pick the executable. |
| `GEMINI_CHROME_ARGS` | none | Extra Chrome flags (proxy, `--no-sandbox` if a container needs it). |
| `GEMINI_DISPLAY` | not set | The X display for a headed Chrome on a headless machine, such as `:99`. |
| `GEMINI_AGENT_BROWSER` | `agent-browser` | The agent-browser command, if it's installed elsewhere or wrapped. |
| `GEMINI_APP_NAME` | `Fatmpc Mcp` | The connector's name in Gemini. |
| `GEMINI_STRIP_PROXY` | off | `1` removes `http_proxy`-style variables from the browser processes. |

If your agent has its own native way to reach a browser session (a browser MCP, a computer-use tool, a logged-in profile you already manage), you can use that instead of the bundled driver:

1. Write the request as usual and run `ask-gemini -C "<folder>" --new --window 0 --print-prompt < <request-file>`. It writes the question to `<folder>/.gemini/questions/` and prints the exact prompt for Gemini without touching any browser.
2. With your browser tools, open `https://gemini.google.com/app` (add `?authuser=<email>` to pick an account), choose the Neon model in the mode picker, optionally switch to Task mode, type `@` followed by the connector name and pick the connector, paste the prompt and send it.
3. Wait for `<folder>/.gemini/answers/q<N>.md` to appear and stop growing, then read it. If the permission prompt "Allow once" appears in the chat, click it. If Gemini ends its turn without writing the file, take its last chat message as the answer.

Gemini's interface changes. If a label moves, `ask-gemini` fails while selecting the model, the mode or the connector. The model labels live in the `MODELS` map and the page selectors in `start_chat` in `ask_gemini.py`; they are short and easy to adjust.

## Steps

1. **Pick the kind of task.**
   - *Review or second opinion*: read-only, see "Review requests" below.
   - *Research, analysis, explanation*: read-only. Say what to look at and what answer shape you want.
   - *Write, edit or build*: Neon changes files. Follow "Tasks that change files" below.

2. **Write the request** to a temporary file (your scratchpad, or `/tmp`). Be specific, because Neon doesn't see your conversation. Give it:
   - the goal, in plain terms, and why the user wants it
   - the paths it needs (project root, key files), so it doesn't waste tool calls hunting
   - constraints: language, framework, style, things not to touch
   - what to hand back (see the answer format in each section)

   Don't paste large diffs or file contents; Neon reads them itself.

3. **Run it in the background**, if your harness can. A Neon task takes several minutes, builds longer:

   ```bash
   ask-gemini -C "<folder>" --model neon --task --new --window 0 --timeout 1800 < <request-file>
   ```

   - `-C` is the folder Gemini is pointed at and where `.gemini/` is kept. Use the project root (the git root, or the working folder). For work that isn't tied to a project, use a scratch or output folder you create. Gemini can still reach other paths by absolute path.
   - `--model neon` selects Neon.
   - `--task` uses Gemini's Task mode, which suits multi-step work. Drop it for a quick one-off question.
   - `--new` starts a fresh chat, so one task's tool-call usage doesn't carry into the next.
   - `--window 0` makes it a single answer with no follow-up loop. Use `--window <minutes>` instead when you expect follow-up questions: the session stays open, and the next `ask-gemini -C "<folder>" "question"` without `--new` goes to it.
   - `--timeout` is seconds to wait for the answer. Use 1800 for reviews and 1800 to 3600 for builds.
   - Wait for the completion notification rather than polling. Progress, including the chat URL, goes to stderr; the answer goes to stdout.

   Exit codes: `0` means the answer is printed. `3` means Gemini says it has no tool calls available even in a new chat, so its quota is probably used up; tell the user and suggest trying later rather than retrying in a loop. `1` means a timeout or browser error; report the stderr log. A timeout on a build doesn't mean nothing happened, so look at the folder before saying it failed.

4. **Check the result before reporting.** Gemini can be wrong, and it can claim work it didn't do.
   - For findings, open the code for each one and decide whether it holds.
   - For changes, look at what is actually on disk: `git status`, `git diff`, the files it says it created. Run the tests or the build yourself.

5. **Report to the user:**
   - what Neon did or concluded
   - what you verified, and what held up or didn't
   - for tasks that changed files, the list of files created or modified
   - the chat URL (the user can open it to see what Neon did, since your UI won't show it)

   Don't apply Neon's suggested fixes unless the user asks; offer to.

## Review requests

Use the git root (`git rev-parse --show-toplevel`) as `-C`, or the working folder if it isn't a git repo. Run `git status --short` and `git diff --stat HEAD`. On a feature branch, also find the base (`git merge-base HEAD origin/main`, or `main`/`master`) and include committed changes since then. Note untracked files that belong to the work. Run it normally after you've finished and checked a revision.

Template:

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

Because you can't see what Neon does, set it up so the outcome is easy to inspect and undo.

1. **Snapshot first.** In a git repo, note `git status --short` and the current commit so you can diff afterwards. If the repo has uncommitted work you care about, tell the user, and commit or stash it first only if they agree. Outside git, note what's in the target folder.
2. **State the scope in the request.** Say explicitly that it may create and edit files, which folder it may write in, and what it must not touch. For example: "You may create and edit files under `<folder>`. Don't touch anything outside it. Don't commit, push, deploy or delete anything."
3. **Ask for a manifest** in the answer: every file created, modified or deleted, every command with side effects (installs, servers started with `start_background`), how to run or test the result, and anything unfinished.
4. **Don't edit the same files yourself while it works.** Concurrent edits get overwritten.
5. **Afterwards**, diff, run the tests or build, and check for stray background processes (`systemctl --user list-units 'mcp-bg-*'`). Tell the user about any you leave running or stop.
6. Anything destructive or outward-facing (deleting data, pushing, deploying, sending messages) needs the user's say-so in the request itself. Don't hand Neon that authority on your own.

Template:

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

## Troubleshooting

- **`Gemini opened as <other account>`:** the Chrome profile isn't signed in to `GEMINI_ACCOUNT`. Sign in, or change the variable.
- **`Chrome didn't come up on the debugging port`:** check `GEMINI_CHROME`, `GEMINI_DISPLAY` (a headed Chrome needs a display), and the log `fatmpc-chrome.log` in the temp folder. Another Chrome may already own the profile.
- **Stops while picking the model, mode or connector:** Gemini's interface changed, or the connector name doesn't match `GEMINI_APP_NAME`. See "Adapting to your setup".
- **Gemini says it has no tools ("0 tool calls remaining"):** `ask-gemini` retries once in a new chat. This usually happens on the first use after the fatmpc-mcp server restarts: Gemini reuses a stale MCP session, reconnects without its token and loses the connector for that turn. If both attempts fail, run the task once more before concluding Gemini is rate-limited (exit code `3`).
- **Stalls on a permission prompt:** `ask-gemini` clicks "Allow once". If that keeps happening, set the connector's tools to "Always allow" in Gemini's connector settings.
- **Neon's tool calls are limited per chat**, so a large build may not finish in one go. Ask it to say what's left, then continue with a follow-up (`--window`) or a new chat that starts from the files already on disk.

## Notes

- Only one task per project folder at a time; each folder gets its own Chrome tab, and starting a new task closes that folder's previous tab.
- Questions and answers are kept in `<folder>/.gemini/questions` and `.gemini/answers`. In git repos these are added to `.git/info/exclude`. Neon is told to leave `.gemini` alone.
- Anything Neon reads goes to Google's servers as part of the chat. Don't point it at folders with secrets you wouldn't send there.
