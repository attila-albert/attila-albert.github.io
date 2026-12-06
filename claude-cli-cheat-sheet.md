---
layout: default
title: "Claude CLI cheat sheet: flags and slash commands"
description: "The Claude Code CLI flags, print-mode options and slash commands worth memorising, grouped by job, with five copy-paste recipes."
---

# Claude CLI cheat sheet: the flags and slash commands worth memorising

The `claude` command has grown a long list of flags and subcommands. Most people use three of them. This cheat sheet covers the ones that change how you work day to day, grouped by job, plus a few one-line recipes. Everything here is from the official CLI and commands reference at code.claude.com, checked on 6 December 2026.

If you haven't set it up yet, start with how to [install Claude Code](https://www.ninjabuilder.app/install-claude-code); the rest assumes `claude --version` prints a version.

## Start, continue, resume

| Command | What it does |
|---|---|
| `claude` | Start an interactive session in the current folder |
| `claude "explain this project"` | Start a session with a first prompt already sent |
| `claude -c` | Continue the most recent conversation in this folder |
| `claude -r "auth-refactor"` | Resume a session by ID or name (no argument opens a picker) |
| `claude -n "auth-refactor"` | Give the new session a name you can resume later |
| `claude -r abc123 --fork-session` | Resume, but as a new session ID, so the original stays untouched |

Naming sessions is the cheapest habit on this page. `claude -n billing-bug` today means `claude -r billing-bug` tomorrow instead of scrolling a picker.

## One-shot mode (`-p`) for scripts and pipes

`-p` (or `--print`) runs one query and exits, which makes Claude Code usable from shell scripts, git hooks and CI.

| Command | What it does |
|---|---|
| `claude -p "explain this function"` | Answer and exit |
| `cat logs.txt \| claude -p "explain"` | Feed piped content as context |
| `claude -c -p "check for type errors"` | Continue the last conversation non-interactively |
| `claude -p "..." --output-format json` | Machine-readable output (`text`, `json` or `stream-json`) |
| `claude -p "..." --max-turns 5` | Cap the number of agent turns (print mode only) |
| `claude -p "..." --max-budget-usd 2` | Stop once estimated API spend reaches the cap (print mode only) |

Safety note from the permissions docs: `claude -p` never shows the workspace trust dialog. Before running it in a repository you didn't write, add `--bare` (skips the project's hooks, skills, commands, subagents and `.mcp.json` servers) or `--setting-sources user` (ignores the project's settings files).

## Model, effort and prompt

| Flag | Example |
|---|---|
| `--model` | `claude --model opus` (aliases: `sonnet`, `opus`, `haiku`, `fable`, or a full model name) |
| `--effort` | `claude --effort high` (`low`, `medium`, `high`, `xhigh`, `max`; availability depends on the model) |
| `--append-system-prompt` | `claude --append-system-prompt "Always use TypeScript"` |
| `--append-system-prompt-file` | Same, from a file |

Prefer the `append` variants over `--system-prompt`, which replaces Claude Code's whole default prompt.

## Permissions from the command line

| Flag | What it does |
|---|---|
| `--permission-mode plan` | Start in plan mode: read and explore, no edits to source files |
| `--permission-mode acceptEdits` | Accept file edits and common filesystem commands in the working directory |
| `--allowedTools "Bash(npm run *)"` | Let matching tools run without a prompt |
| `--disallowedTools "Bash(git push *)"` | Deny rule for this session |
| `--add-dir ../shared` | Give access to another directory |

Inside a session, `Shift+Tab` cycles permission modes, and `/permissions` opens the allow, ask and deny rules.

## Slash commands you'll use every day

| Command | Use it when |
|---|---|
| `/init` | First session in a repo: writes a `CLAUDE.md`. If it finds Codex or Gemini CLI configuration, it offers to carry it over |
| `/plan fix the auth bug` | You want a plan before any edits |
| `/context` | You want to see what's filling the context window |
| `/compact focus on the API changes` | Long session: summarise and keep going |
| `/clear` | New task: start with empty context (the old one stays in `/resume`) |
| `/rewind` | Undo: roll back the conversation and/or code to an earlier point (aliases `/checkpoint`, `/undo`) |
| `/model` | Switch model mid-session (left/right arrows adjust effort where supported) |
| `/usage` | Session cost, plan usage limits and activity |
| `/btw what does this flag do?` | A side question that isn't added to the conversation |
| `/memory` | Edit `CLAUDE.md` files and auto memory |
| `/add-dir ../shared` | Add a working directory without restarting |

`/compact` vs `/clear` is the distinction worth remembering: compact keeps a summary of the current task, clear starts fresh. Switching to an unrelated task with `/compact` drags the old task's summary along.

## Maintenance commands (run in your shell, not in a session)

| Command | What it does |
|---|---|
| `claude update` | Update to the latest version |
| `claude doctor` | Read-only diagnostics: install health, settings validation errors |
| `claude auth status` | Signed-in state as JSON (`--text` for readable); exit code 0 if logged in |
| `claude mcp` | Configure MCP servers |
| `claude -v` | Print the version |

`claude auth status` is handy in scripts because of the exit code: `claude auth status >/dev/null || echo "Sign in first"`.

## Five recipes

**Commit message from staged changes:**

```bash
git diff --staged | claude -p "Write a one-line conventional commit message for this diff. Output only the message."
```

**Explain a failing CI log:**

```bash
cat ci.log | claude -p "What failed and why? Name the file and line if you can."
```

**A plan you can read before anything changes:**

```bash
claude --permission-mode plan "Add rate limiting to the login endpoint"
```

**Bounded review in CI, with JSON output:**

```bash
claude -p --bare --max-turns 5 --output-format json "Review the diff against main for obvious bugs"
```

**Pick up yesterday's named session with a new instruction:**

```bash
claude -r "billing-bug" "Run the tests again and summarise what still fails"
```

## Where to go next

For a gentler introduction (what the tool is, a first session and the basic commands), read [what is Claude Code](https://www.ninjabuilder.app/blog/what-is-claude-code) on our blog.

We make Ninja Builder, a desktop app that runs Claude Code for you with its own chat window, so you need fewer of the flags above there. For scripting Claude Code, the CLI is still the fastest route.

*Ninja Builder Team*
