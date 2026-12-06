---
layout: default
title: "A Claude Code IDE without the IDE: a working setup for the desktop app's Code tab"
description: "Most people who want a 'Claude Code IDE' mean one of two things. Either they want Claude inside the editor they already use (VS Code, JetBrains, Zed), or t"
---

# A Claude Code IDE without the IDE: a working setup for the desktop app's Code tab

*By Daniel Okafor, NBT*

Most people who want a "Claude Code IDE" mean one of two things. Either they want Claude inside the editor they already use (VS Code, JetBrains, Zed), or they want a window built around the agent, where the chat is the main thing and the editor is a side panel. This article is about the second kind, using the Code tab in Anthropic's own Claude desktop app.

It's not a feature tour. It's a setup: the five choices to make before your first message, the panes worth keeping open, and the review loop that keeps you in charge of what lands in your repo. For a wider look at the options, including other desktop apps, see our roundup of [Claude Code IDE and desktop apps](https://www.ninjabuilder.app/blog/claude-code-gui-apps-compared). Facts about the Code tab come from Anthropic's desktop documentation, read on 6 December 2026.

## Install and open

The Claude desktop app is available for macOS (one build for Intel and Apple Silicon), Windows (x64, with a separate ARM64 installer) and, in beta, Linux via apt or a .deb package for Ubuntu and Debian. Install it, sign in, and click the **Code** tab. The same app also has chat and Cowork. The Code tab is where Claude Code lives.

Each conversation in the Code tab is a **session** with its own chat history and project folder. The sidebar lists them, and you can run several at once.

## The five choices before your first message

Under the prompt box is a row of controls. Set them on purpose, because they decide what happens next.

1. **Environment**: where Claude runs. Your machine, the cloud, or a remote machine over SSH.
2. **Project folder**: the folder Claude works in. For a cloud session, you pick repositories instead.
3. **Worktree**: in a Git repository, turn this on to give the session its own isolated copy of the project. It's off by default, which means Claude works in your real project folder. Turn it on whenever you'll run more than one session on the same repo. Worktrees go in `<project-root>/.claude/worktrees/` unless you change **Worktree location** in Settings.
4. **Permission mode**: how much Claude does without asking. The choices are Manual (asks before edits and commands, so you approve each change), Accept edits, Plan, Auto (when available), and Bypass permissions.
5. **Model**: pick from the model picker. You can change it mid-session.

The docs' own tip is a good default: start a complex task in **Plan**, read the plan, then switch to **Accept edits** or **Manual** to carry it out.

If you always want the same starting mode, set `permissions.defaultMode` in your settings file. A mode you pick in a local session is remembered per folder, so check the selector before your first message.

## Lay out the panes like an IDE

The Code tab lets you arrange panes side by side: chat, diff, browser, terminal and file editor. A layout that works for most web projects:

- **Chat** on the left, always visible.
- **Diff** in the middle, to watch changes arrive.
- **Terminal** at the bottom. Open it with **Ctrl+`** on macOS or Windows. It opens in the session's folder and shares Claude's environment, so `npm test` and `git status` see exactly the files Claude is editing.
- **Browser** on the right for web apps. Claude can start a dev server, open it there, take screenshots, click through the page and fix what it finds. If your project uses a custom dev command, edit `.claude/launch.json`.

You can also edit files yourself in the file pane. In a local session, edits save on their own unless you turn off **Auto save** in the pane's menu. A few files, such as `.mcp.json` and `.claude/settings.json`, are view-only there. To jump to your full editor, right-click any file path and choose **Open in**, then VS Code, Cursor, Zed or another installed editor.

## The review loop

This is where a desktop setup beats a terminal for many people.

**1. Read the diff.** Click the line counts (such as `+12 -1`) in the **Changes** card to open the diff view. Go file by file.

**2. Comment on lines.** Hover over a line, click the **+** beside its number, and type your feedback. Add as many comments as you like, then send them all at once with **Cmd+Enter** (macOS) or **Ctrl+Enter** (Windows). Claude makes the changes, and they come back as a new diff to review.

**3. Run a review pass.** Type `/code-review` in the prompt box before you commit. In local sessions, the findings arrive as a **Code review** card grouped by file. **Walk through in changes** steps through them one at a time, each with **Fix this one**. **Apply fixes** asks Claude to fix everything still open.

**4. Watch the pull request.** After you open a PR, it shows in the Changes card with its CI status. **Auto-fix** has Claude address failing checks. **Merge when ready** turns on GitHub's auto-merge. Both need the GitHub CLI (`gh`) installed and signed in.

## Run things in parallel without collisions

Press **Cmd+N** (macOS) or **Ctrl+N** (Windows) for a new session, and **Ctrl+Tab** to switch between them. To see two at once, hold **Option** (macOS) or **Alt** (Windows) and click a session in the sidebar for split view.

The rule that saves you: one task per session, and **Worktree** on for every session that shares a repo. Without worktrees, two sessions edit the same files, and the second one's changes land on top of the first one's.

If a worktree needs gitignored files like `.env`, list them in a `.worktreeinclude` file at the project root.

## Make the transcript as quiet or loud as you need

Press **Ctrl+O** to cycle view modes: **Normal** (tool calls collapsed, full replies), **Thinking** (adds Claude's reasoning) and **Verbose** (every tool call and file read). Normal for daily work, Verbose when you want to know why Claude did something odd.

## When the desktop app is the right "IDE", and when it isn't

It suits you if you spend more time directing and reviewing than typing code, if you work on web apps and want the browser beside the chat, or if you run several tasks in parallel. If you mostly write code yourself and want suggestions as you type, an extension inside your editor fits better.

Disclosure: we make Ninja Builder, a desktop app that runs Claude for you. It takes a similar chat-first approach. One difference is in review: every reply that changed files ends with a small card, such as "3 files changed +42 −7 · Review", that opens exactly what that reply did, file by file, with **Keep** or **Undo** for each file. Whichever app you choose, the habit that matters is the same: read the diff before it lands.

## Quick setup checklist

1. Install, sign in, open the **Code** tab.
2. Pick the folder, turn **Worktree** on, start in **Plan**.
3. Open chat, diff, terminal and browser side by side.
4. Review with line comments, then `/code-review`, then commit.
5. One task per session, and a worktree for each.
