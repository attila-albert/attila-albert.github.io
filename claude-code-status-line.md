---
layout: default
title: "How to use Claude Code's status line: see model, context and cost at a glance"
description: "Three questions come up again and again in a long Claude Code session: which model am I on, how full is the context window, and what has this session cost "
---

# How to use Claude Code's status line: see model, context and cost at a glance

*By Tomás Herrera, NBT*

Three questions come up again and again in a long Claude Code session: which model am I on, how full is the context window, and what has this session cost so far? You can type `/model`, `/context` and `/usage` to find out, or you can have the answers sitting at the bottom of the screen the whole time.

That's the status line: a line (or several) under the prompt that runs a script of yours and shows whatever it prints. This guide sets one up step by step, based on Anthropic's "Customize your status line" page, read on 6 December 2026.

## The fast way: let Claude write it

The `/statusline` command takes a plain-language description:

```
/statusline show model name and context percentage with a progress bar
```

Claude Code generates a script in `~/.claude/` and updates your settings. Approve the file edit prompts and you're done. To remove it later: `/statusline delete`.

That's enough for most people. Read on if you want to know what it built, or to build your own.

## How it works

Claude Code runs your script and sends it a JSON object on standard input describing the session. Whatever the script prints to standard output appears as the status line. The docs note it runs locally and doesn't use API tokens.

The script runs when a session starts or resumes, and again when a new assistant message arrives, when `/compact` finishes, when the permission mode changes, and on a few other events. Updates are debounced at 300 ms, so a burst of changes triggers one run.

## Build one by hand in three steps

### 1. Write the script

Save this as `~/.claude/statusline.sh`. It uses `jq` to read the JSON, so install that first if you don't have it.

```bash
#!/bin/bash
input=$(cat)
MODEL=$(echo "$input" | jq -r '.model.display_name')
DIR=$(echo "$input" | jq -r '.workspace.current_dir')
PCT=$(echo "$input" | jq -r '.context_window.used_percentage // 0' | cut -d. -f1)
COST=$(echo "$input" | jq -r '.cost.total_cost_usd // 0')
printf '[%s] %s | %s%% context | $%.2f\n' "$MODEL" "${DIR##*/}" "$PCT" "$COST"
```

The `// 0` is a `jq` fallback for when a field is null, which happens at the start of a session before the first reply.

### 2. Make it executable

```bash
chmod +x ~/.claude/statusline.sh
```

### 3. Point your settings at it

In `~/.claude/settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh"
  }
}
```

Start a session and you'll see something like `[Sonnet] my-app | 34% context | $0.42`.

## The fields worth showing

The JSON has dozens of fields. These are the ones I'd consider, with what the docs say about each:

| Field | What it is |
|---|---|
| `model.display_name` | The current model |
| `context_window.used_percentage` | Pre-calculated share of the context window in use |
| `cost.total_cost_usd` | Estimated session cost, computed on your machine at list price. The docs warn it may differ from your actual bill |
| `cost.total_lines_added`, `cost.total_lines_removed` | Lines changed this session |
| `effort.level` | The reasoning effort set for the session |
| `rate_limits.five_hour.used_percentage` | How much of the 5-hour limit you've used (subscription users) |
| `rate_limits.five_hour.resets_at` | When that window resets, in Unix seconds |
| `session_name` | The name you gave with `--name` or `/rename`, or the generated title |
| `workspace.git_worktree` | The worktree name, if you're in a linked worktree |
| `pr.number`, `pr.review_state` | The open pull request for this branch and its review status |
| `vim.mode` | `NORMAL`, `INSERT` and so on, if Vim mode is on |

My suggestion: show what changes your behaviour. Context percentage tells you when to `/compact` or start fresh. The 5-hour usage tells you whether to switch to a lighter model before you hit the limit. Cost matters most if you're on an API key. A clock or the Git branch is nice, but you probably know those already.

## Make it better

**Colour the context number.** The script can print ANSI colour codes. A simple rule: green under 50%, yellow under 80%, red above. Red means "wrap up this task or compact now".

**Two lines.** Each `echo` or `printf` that ends in a newline becomes its own row. Keep the model and context on line one, Git and PR status on line two.

**Clickable links.** OSC 8 escape sequences make text clickable in terminals that support them, such as iTerm2, Kitty and WezTerm. The docs include an example that links the repository.

**Fit the width.** Claude Code passes the terminal width in the `COLUMNS` environment variable. To avoid the line being cut off with `…`, keep it at least four columns narrower than the terminal, and count an emoji as two columns.

**Keep it fast.** The script runs often. If you call something slow, like `git status` in a huge repo or a network request, cache the result in a temp file and refresh it every few seconds.

**Time-based data.** If you show a clock or something that changes while Claude is idle, add `"refreshInterval": 5` to the `statusLine` block to re-run the script every 5 seconds as well as on events.

## When it doesn't show up

From the troubleshooting section of the docs, in the order I'd check:

1. **Not executable.** Run `chmod +x` again.
2. **Script errors.** Run it yourself with sample input: `echo '{"model":{"display_name":"Test"}}' | ~/.claude/statusline.sh`.
3. **Empty values or `--`.** Fields can be null early in a session; use fallbacks.
4. **Workspace trust.** The status line needs the workspace to be trusted; accept the trust prompt.
5. **It disappears sometimes.** That's expected: it hides during some interface moments, such as permission prompts and the help menu.

On Windows, the docs have PowerShell and Git Bash versions of the setup.

## Why bother

A status line is one of those small things that changes how you work. When you can see the context filling, you stop being surprised by compaction. When you can see the 5-hour usage, you plan around it instead of hitting a wall. It's ten minutes of setup that pays back every day.

If you're still getting started, our guide on [how to use Claude Code](https://www.ninjabuilder.app/blog/what-is-claude-code) walks through a first session from install to a finished task.
