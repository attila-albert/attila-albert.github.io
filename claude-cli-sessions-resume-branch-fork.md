---
layout: default
title: "Claude CLI sessions: continue, resume, name, branch and fork without losing work"
description: "Close the terminal and your Claude Code conversation isn't gone. Every session is saved, and the Claude CLI has a set of commands for getting back into one"
---

# Claude CLI sessions: continue, resume, name, branch and fork without losing work

*By Priya Raman, NBT*

Close the terminal and your Claude Code conversation isn't gone. Every session is saved, and the Claude CLI has a set of commands for getting back into one, splitting it to try another idea, or running a copy on the side. Most people only learn `claude -c` and miss the rest. This page is a practical guide to all of them: what each does, when to reach for it, and the habits that make old sessions easy to find. The flags and commands come from the official CLI reference and commands list, read on 6 December 2026.

## The quick reference

| You want to… | Use |
|---|---|
| Pick up the last conversation in this folder | `claude -c` |
| Choose from a list of past sessions | `claude -r` (or `/resume` inside a session) |
| Reopen a specific session | `claude -r "<name or ID>"` |
| Start a session with a name | `claude -n "invoice-export"` |
| Name the current session | `/rename invoice-export` |
| Try another approach without losing this one | `/branch` |
| Hand a copy off to run in the background | `/fork "<prompt>"` |
| Reopen an old session as a new copy | `claude -r "<name>" --fork-session` |
| Start fresh but keep the old one findable | `/clear <name>` |
| Find sessions tied to a pull request | `claude --from-pr 123` |

Here's when each one earns its place.

## Continue: `claude -c`

`--continue` (`-c`) loads the most recent conversation in the current folder. It's the right default after a break or a reboot: `cd` into the project, run `claude -c`, and you're back where you were.

Two details from the reference:

- It **skips** sessions created with `claude -p` (print mode) or the Agent SDK, and sessions whose first prompt was `/loop`. So a script you ran in the meantime won't "steal" your continue. If you do want those, `claude -p --continue` includes them.
- It's tied to the **folder**. Run it from a different directory and you'll get that directory's last session, or none.

You can also send a message straight away: `claude -c -p "Check for type errors"` continues the conversation in print mode, which is handy in scripts.

## Resume: `claude -r` and `/resume`

`--resume` (`-r`) with no argument opens an interactive picker of past sessions. With an argument, it opens a specific session by **ID or name**:

```bash
claude -r "auth-refactor" "Finish this PR"
```

The second argument is sent as your first message, so you can resume and give an instruction in one line.

When you pass an ID, Claude Code searches the current project and its git worktrees first, then every other project on the machine. You can even pass the absolute path to a session's `.jsonl` transcript file.

Inside a running session, `/resume` does the same: give it a name or ID, or open the picker.

## Name your sessions: the habit that makes resume useful

The picker is only as good as your session names. Two ways to set one:

- **At start:** `claude -n "invoice-export"` sets a display name, shown in `/resume` and in the terminal title.
- **Mid-session:** `/rename invoice-export`. It also shows the name on the prompt bar. Run `/rename` with no name and Claude Code generates one from the conversation.

Good names describe the *task*, not the date: `invoice-export`, `fix-login-redirect`, `upgrade-react-19`. Then `claude -r invoice-export` brings back exactly the work you mean, days later.

A related habit: when you switch tasks, pass a name to `/clear`, as in `/clear invoice-export`. It labels the previous conversation in the picker and starts a fresh one with empty context.

## Branch: try a different direction safely

You're halfway through a solution and want to see what a completely different approach looks like, without spoiling the conversation you have. That's `/branch`:

```text
/branch try-websocket-version
```

It creates a branch of the conversation at this point and switches you into it. The original is kept, and you get back to it with `/resume`. If the experiment fails, resume the original and carry on as if nothing happened.

Note that this branches the *conversation*, not your files. If the experiment edits code, commit or stash your work first, or the original conversation will come back to files the experiment changed.

## Fork: run a copy on the side

`/fork` is for when you want both directions to keep going at once. It copies the current conversation into a new **background** session, and you keep working where you are:

```text
/fork write integration tests for the export endpoint
```

With a prompt, the copy starts on it right away. Without one, it waits for its first prompt. Unless the copy is set to edit in place, Claude Code tells it to create its own git worktree before changing code, so the two sessions don't overwrite each other's files.

For a side task that should report back into *this* conversation, rather than live as its own session, the docs point to `/subtask`, which hands the work to a subagent.

## Fork an old session from the command line

`--fork-session` works with `--resume` or `--continue`. It reopens a past session under a **new** session ID instead of reusing the original:

```bash
claude -r "auth-refactor" --fork-session
```

Use it when an old session is a good starting point, for example one where you explained the whole architecture, but you don't want new work mixed into its history. The original stays exactly as it was.

## Find the session behind a pull request

`claude --from-pr 123` opens the picker filtered to sessions linked to that pull request. It accepts a PR number or a GitHub, GitHub Enterprise, GitLab or Bitbucket URL. Sessions are linked automatically when Claude creates the pull request. When a reviewer asks "why did you do it this way?", this gets you back to the conversation that decided it.

## A simple routine

1. Start each task with `claude -n "<task>"`.
2. Before switching tasks, `/clear <task>` instead of opening a new terminal.
3. Next morning, `claude -c` in the same folder, or `claude -r` if you switched projects.
4. Before a risky change of direction, `/branch`.
5. For parallel work, `/fork` with a clear prompt.

## New to the CLI?

If sessions are the first thing you're learning, back up a step. Our guide to [what is Claude Code](https://www.ninjabuilder.app/blog/what-is-claude-code) covers a first session from start to finish. Disclosure: we make Ninja Builder, a desktop app that runs Claude and other coding agents. If the app closes while chats are working, it offers to resume them the next time it opens, and a long chat can continue in a new one with a hand-off summary.
