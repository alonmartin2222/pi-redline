# pi-redline

> Redline your pi sessions. An overlay TUI for [pi](https://github.com/badlogic/pi-mono) that shows every file the agent changed in the current session, with syntax-highlighted full-file diffs, line numbers, per-line selection, fix/explain annotations, and a one-key flow to send the marked-up review back to the session as a prompt.

```
/session-diff   ── overlay opens over your live pi session ──

╭─ session-diff ─────────────────────────────────────────────────────────╮
│ ★ pi-favorites-commands           │ 1│★ /code  /jira  /session-diff …│
│  main                             │ 2│★ /jira    ……                 │
│  ~/git/pi-extensions/pi-favorites │ 3│★ /session-diff               │
│   ✎2  README.md                   ├──┴──────────────────────────────│
│   ✎0  extensions/slash-favorites…│  ▌  42  43 │ + const star = …    │
│ ─                                 │      44  44 │   description: c.d…│
│ kms-cross-account                 │      45  45 │ };                  │
│  feat/IN-2170                     │  ▌SELECT   ↑↓ extend · a fix · …│
│  ~/git/…/kms-cross-account        │                                  │
│   ✎1  src/handler.py              │                                  │
╰─ ↑↓ navigate · → focus diff · q close ──────────────────────────────╯
```

## Why

You just had pi edit ten files across three repos in one session. Now you want to **walk every change, leave a few notes on lines that need follow-up, and have pi act on those notes** — all without leaving the terminal, without opening a PR, and without losing your scroll position.

## Features

- 📁 **Session-scoped file list** grouped by repo. Tracks every successful `edit`/`write`/`multiedit` tool result, retroactively on `/reload` too. Handles multiple repos and worktrees in one session.
- 🌈 **Syntax-highlighted full-file diffs** (not just hunks) using pi's own highlighter, with line numbers and red/green gutters for added/removed lines.
- ✎ **Per-line annotations** — `v` to enter select mode, space to drop an anchor, ↑↓ to extend, then `a` for a fix note or `x` to ask pi to explain. Yellow gutter marker on annotated lines.
- 📋 **Cross-file review pane** (`A`) lists every annotation across every file with kind badges (`fix` / `explain`), jump-to-line, and per-row delete.
- 🚀 **One-key submit** (`S`) sends a single markdown-formatted prompt back to the session with all annotations grouped by kind — pi gets a clean review packet with diff snippets and your notes.
- 🪟 **True overlay** — your pi session stays visible behind the panel.
- ⌨️ Two-step esc, persistent annotations across overlay open/close, and a footer that surfaces the right hotkeys per mode.

## Install

```bash
pi install npm:pi-redline
# /reload  (or restart pi)
```

## Usage

```bash
/session-diff
```

### Keys

| Mode      | Key      | Action                                            |
| :-------- | :------- | :------------------------------------------------ |
| Left pane | `↑↓`     | navigate repos / files                            |
|           | `→ / ⏎`  | focus diff pane                                   |
|           | `←`      | collapse repo / jump to repo header               |
| Diff pane | `↑↓/jk`  | scroll                                            |
|           | `space`  | page down · `Ctrl+B` page up                      |
|           | `←`      | return focus to file list                         |
|           | `v`      | enter SELECT mode                                 |
|           | `A`      | open review pane                                  |
|           | `S`      | submit annotations as prompt                      |
| SELECT    | `↑↓`     | move cursor; extends selection once anchor set    |
|           | `space`  | first press drops anchor, second press → annotate |
|           | `o`      | swap cursor and anchor                            |
|           | `a / ⏎`  | annotate as **fix** (note required)               |
|           | `x`      | annotate as **explain** (note optional)           |
|           | `esc`    | drop in-progress range / exit SELECT              |
| Review    | `↑↓`     | navigate annotations                              |
|           | `⏎`      | jump to annotated line                            |
|           | `d`      | delete annotation                                 |
|           | `S`      | submit                                            |
| Anywhere  | `q / esc` | close overlay (annotations persist)              |

### Submission

`S` builds a markdown prompt and sends it via `pi.sendUserMessage()`. It groups annotations by kind:

```markdown
I'm reviewing the changes you made in this session...

## Fixes requested
### src/handler.py (repo: ~/git/kms-cross-account)

**L45-48** — handle the case where the role chain returns no creds
```diff
   def assume_role(arn):
+      session = boto3.Session()
       ...
```

## Explanations requested
### src/util.py
**L12** — what does this regex actually match?
```

The agent picks it up as your next user turn.

## How it works

- **Tracking**: subscribes to `pi.on('tool_result')` for successful `edit`/`write`/`multiedit` tools and absolutizes the path against `ctx.cwd`. Persists each new path as a custom session entry (`customType: "session-diff:touched"`) so it survives `/reload`. On `session_start`, also scans historical `toolResult` entries paired with their preceding `AssistantMessage.toolCall.arguments` to rebuild the touched-file map retroactively (useful when installed mid-session).
- **Repo grouping**: walks each touched file up to its `.git` root. For worktrees uses `git rev-parse --git-common-dir` to resolve the canonical project name so siblings of one repo group under a single header. Files outside any git repo are diffed via `git diff --no-index /dev/null <file>`.
- **Full-file diffs**: every diff is computed with `git diff --unified=999999` so the entire file is shown, not just hunks — context lines stay neutral, only `+`/`-` lines are colored.
- **Syntax highlighting**: pi exposes `getLanguageFromPath()` and `highlightCode()` from its theme module; context lines are fully highlighted, `+`/`-` lines keep the highlight + a dark green/red background tint.
- **Overlay rendering**: uses `ctx.ui.custom(factory, { overlay: true, overlayOptions: { width: '90%', maxHeight: '85%', anchor: 'center' } })` so the live pi session is visible behind the panel.

## Requirements

- pi ≥ 0.74 (uses `ctx.ui.custom` overlay options and the syntax-highlighting helpers)
- Node ≥ 20
- `git` on `$PATH`

## License

MIT — see [LICENSE](./LICENSE).
