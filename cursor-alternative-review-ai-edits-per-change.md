---
layout: default
title: "A Cursor alternative that still lets you accept AI edits one change at a time"
description: "Ask people what they'd miss after leaving Cursor and many won't name a model. They'll name the review flow: the agent proposes changes, you go through them"
---

# A Cursor alternative that still lets you accept AI edits one change at a time

*By Tomás Herrera, NBT*

Ask people what they'd miss after leaving Cursor and many won't name a model. They'll name the review flow: the agent proposes changes, you go through them, and you keep the good ones and drop the rest without rewriting anything. The fear of losing that keeps a lot of people from trying a Cursor alternative, even when the alternative suits them better in other ways.

You don't have to lose it. This guide shows three ways to review an AI agent's edits one change at a time with Claude Code: in the VS Code extension, with checkpoints when a whole turn went wrong, and with plain git in the terminal. If you're still choosing where to go, our [Cursor alternative](https://www.ninjabuilder.app/blog/cursor-alternatives) roundup compares the options. Claude Code details here come from its VS Code documentation, fetched on 6 December 2026.

## First, decide when you want to review

Every agent makes you choose between reviewing *before* a change lands and reviewing *after*. Claude Code makes this an explicit setting, the permission mode, shown at the bottom of the prompt box in VS Code:

- **Manual**: Claude shows you each edit before it's written and asks for permission.
- **Accept edits** or **Auto**: Claude edits most files in your workspace without asking, and you review afterwards.

If you liked Cursor's flow, start in Manual. You can change the default for new conversations with the extension's `initialPermissionMode` setting (`default`, `plan`, `acceptEdits` or `bypassPermissions`. `manual` is accepted as another name for `default`).

## Method 1: per-change review in the VS Code diff

In Manual mode, when Claude wants to edit a file, the extension opens a side-by-side diff of the original and the proposed version and asks what to do. You can accept, reject, or tell Claude what to do instead.

The part that matches Cursor most closely is per-change review. Under each change in the diff there are **Accept this change** and **Reject this change** buttons:

- **Reject** reverts that change in the proposed content.
- **Accept** marks it as reviewed.
- Accepting or rejecting the whole file finishes the review.

It needs Claude Code v2.1.275 or later. If you work from the keyboard, the same actions are in the editor's context menu and in the Command Palette as **Claude Code: Accept Change at Cursor** and **Claude Code: Reject Change at Cursor**. Bind those two to keys and you can move through a diff without touching the mouse.

Two details make this better than a simple yes or no:

1. **You can edit the proposal before accepting.** If a change is almost right, fix it in the diff view. Claude is told you modified it, so it won't assume the file matches what it proposed.
2. **Big diffs fall back to whole-file review.** A diff with more than 100 changes opens without the per-change buttons. If that happens often, the request was too big. Ask for smaller steps, which you'll want for reviewing anyway.

A good routine for each file: reject anything outside the scope you asked for first (renamed variables, reformatted blocks, "while I was here" fixes), then read what's left. Rejecting scope creep before you read the logic keeps the real change small enough to understand.

## Method 2: checkpoints, when the whole turn went wrong

Per-change review is for edits you're looking at now. Sometimes you notice three prompts later that the agent went the wrong way. For that, the extension has checkpoints. Hover over any earlier message to see the rewind button, which offers three choices:

- **Fork session from here**: a new conversation branch from that message, with code changes kept.
- **Rewind code to here**: file changes go back to that point, and the conversation history stays.
- **Fork session and rewind code**: a new branch with the files reverted.

"Rewind code to here" is the one Cursor users usually want. It undoes the files, but Claude still remembers what you tried, so your next prompt can say "that approach broke the import order, try it without touching `index.ts`." The documentation has a separate checkpointing page on what checkpoints don't track. Read it before you rely on them for anything outside the files Claude edited.

## Method 3: git in the terminal, for review after the fact

If you run Claude Code in the terminal, or let it work in Accept edits mode, git does the same job and works with any agent. Before you start a task, make sure the working tree is clean. Afterwards:

```bash
git diff --stat          # which files changed, and how much
git add -p               # go through each hunk: y to keep, n to skip
git restore -p .         # throw away hunks you skipped, one at a time
git diff                 # whatever is left unstaged
```

`git add -p` is a per-change review: each hunk appears with a prompt, and you stage the ones you accept. `git restore -p` then lets you discard the rest hunk by hunk. Commit what you staged, and tell the agent what you dropped and why, so it doesn't add it back on the next turn.

This takes a bit longer than clicking buttons, but you get the same review whether the change came from Claude Code, Codex or anything else.

## Which method for which job

- **Small, focused edits you want to steer:** Manual mode with per-change review.
- **Several turns of exploration you might throw away:** let it run, then use checkpoints to rewind or fork.
- **Long unattended tasks:** Accept edits mode with a clean git tree, then `git add -p` at the end.

## The same idea in a desktop app

If you'd rather not live in an editor or a terminal at all, some desktop apps offer per-file review after each reply. Disclosure: we make Ninja Builder, a desktop app that runs Claude for you. Every reply that changed files ends with a card such as "3 files changed +42 −7 · Review". It opens a file-by-file view with **Keep** and **Undo** for each file, and warns you before an undo that could lose later edits. It's per file rather than per hunk, so use git when you need finer control.

Whichever tool you pick, the habit matters more than the button. Review every change before you build on it, and keep each request small enough that review stays quick.
