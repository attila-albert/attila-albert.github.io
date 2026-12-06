---
layout: default
title: "An AI code editor that keeps working after you close the laptop: Claude Code cloud sessions with --cloud and --teleport"
description: "Most AI code editors stop when your computer does. Close the lid in the middle of a long refactor and the agent waits until you open it again. Claude Code "
---

# An AI code editor that keeps working after you close the laptop: Claude Code cloud sessions with --cloud and --teleport

*By Daniel Okafor, NBT*

Most AI code editors stop when your computer does. Close the lid in the middle of a long refactor and the agent waits until you open it again. Claude Code has a second mode for that situation: a cloud session, which runs on a virtual machine Anthropic manages, keeps going after you close the laptop, and can be checked on from a browser or phone.

This guide is about using cloud sessions from the terminal you already work in: sending a task up with `--cloud`, steering it while it runs, reviewing what it changed, and pulling it back down with `--teleport`. Every fact comes from Anthropic's "Use Claude Code in the cloud" page, fetched on 6 December 2026. If you're still choosing a tool, our [AI code editor comparison of Claude Code vs Cursor](https://www.ninjabuilder.app/claude-code-vs-cursor) covers the local side.

## What a cloud session is, and what it costs

A cloud session is a Claude Code session that runs on cloud infrastructure instead of your machine. You can start one from claude.ai/code in a browser, the Code tab in the Claude mobile app, the desktop app, or the terminal with `claude --cloud`.

On cost, the docs say it counts toward your plan's usage limits alongside the rest of your Claude and Claude Code usage, and there's no separate charge for the VM. Cloud sessions are available on paid Claude plans; the page lists which ones, and Enterprise seats need the right seat type. Parallel cloud tasks share your account's rate limits, so running five at once uses limits five times as fast.

## Before you start: GitHub access

The cloud VM needs your code. There are two ways to give it access:

- **The Claude GitHub App**, authorised during web onboarding. It covers public repositories and private ones the app is installed on, and it's required for auto-fix on pull requests.
- **`/web-setup`** in your terminal, which sends your local `gh` CLI token to your Claude account. It covers any repository your `gh` token can reach.

In Anthropic-hosted environments, your GitHub credentials stay encrypted on Anthropic's servers and never enter the session's VM; a proxy attaches them on the server side.

If your code isn't on GitHub, `claude --cloud` can bundle your local repository and upload it instead, but cloning and pull request creation in Anthropic-hosted environments require GitHub, and a bundled non-GitHub repository can't push results back.

## Step 1: plan locally

The docs suggest a pattern worth copying: plan on your machine, execute in the cloud. Start in plan mode, where Claude reads files and proposes a plan without editing source code:

```bash
claude --permission-mode plan
```

Agree on the approach, have Claude save the plan to a file in the repo, then commit and push. The cloud VM clones your GitHub remote at your current branch, not your local checkout, so anything unpushed won't be there.

## Step 2: send it up

```bash
claude --cloud "Execute the migration plan in docs/migration-plan.md"
```

This creates a new cloud session on claude.ai for your current repository and prints a link. `--cloud` works with one repository at a time, and the task runs while you carry on locally. (The older `--remote` spelling still works as an alias. Don't confuse either with `--remote-control`, which lets you steer a session that runs on your own machine.)

## Step 3: steer it without opening a browser

You can queue messages into a running cloud session from the CLI:

```bash
claude -p --cloud <session-id> "Also update the API docs for the renamed fields"
```

The CLI queues the message and exits without waiting. The session ID can be the bare ID or the session's claude.ai/code URL. You can also pipe the message in on stdin. This makes it easy to steer from a script, or to line up the next step while the current one finishes.

If Claude asks a question and the session sits idle, you can answer when you come back, up to the point where the environment expires.

## Step 4: review the changes

When Claude pushes to a branch, the Changes card beside the chat on claude.ai/code shows the lines added and removed. Click the counts to open the diff view, where you can leave inline comments on specific lines and send them to Claude with your next message, or compare against a branch other than the base.

From there you can create a pull request. If the Claude GitHub App is installed, you can also turn on **Auto-fix** for that PR so Claude responds to CI failures and review comments. From the terminal, `/autofix-pr` on the PR's branch does the same in one step.

## Step 5: pull it back down

When you want to finish the work locally, teleport the session into your terminal:

```bash
claude --teleport            # pick from a list
claude --teleport <session-id>
```

Inside a running CLI session, `/teleport` (or `/tp`) opens the same picker. `--resume` won't find it, because that only lists this machine's local history.

Teleport checks a few things first: your git state must be clean (commit or stash), you must be in a checkout of the same repository (not a fork), and the session's branch must have been pushed. After teleporting, the terminal has its own copy: new work there stays local and doesn't show up in the cloud session.

## Things that catch people out

- **Sessions expire when idle.** The VM is reclaimed after a period of inactivity. Reopening from claude.ai/code restores the conversation, but shell commands, subagents and session-scoped scheduled tasks that were still running are not restored. Claude is told which ones stopped, so you can ask it to rerun them.
- **Waiting for approval counts as idle.** A session waiting for you to approve a connector tool call or sign in to an MCP server can expire during that wait.
- **Network access is limited by default.** In Anthropic-hosted environments, the VM's network access is restricted, and can be turned off. The cloud environments page lists the access levels and allowed domains.
- **Setup scripts have a time budget.** A setup script is cached only when it finishes in roughly five minutes.
- **Some organizations can't use it.** Those with zero data retention or the HIPAA configuration can't use `/web-setup` or cloud sessions, and neither can organizations using customer-managed encryption keys.

## When to use it

Use a cloud session for well-defined, long tasks with a written plan: migrations, dependency upgrades, test backfills, anything you'd otherwise leave running overnight. Keep interactive, exploratory work local, where you can see every step. The useful AI code editor setup isn't one or the other: it's planning at your desk, executing in the cloud, and teleporting back when it's time to finish by hand.
