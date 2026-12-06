---
layout: default
title: "Claude CLI on a remote server: sign in over SSH, keep sessions alive with tmux, and stay logged in"
description: "Running the Claude CLI on a remote Linux box is a common next step once you're comfortable with it locally. The project already lives on the server, the bu"
---

# Claude CLI on a remote server: sign in over SSH, keep sessions alive with tmux, and stay logged in

*By Daniel Okafor, NBT*

Running the Claude CLI on a remote Linux box is a common next step once you're comfortable with it locally. The project already lives on the server, the build tools are there, and you'd rather not copy a database dump to your laptop. The trouble starts with three small things: signing in when there's no browser on the server, keeping a long task running after your SSH connection drops, and noticing when the login quietly expires.

This guide covers all three. The login details come from Claude Code's "Authentication" page and the tmux settings from its "Terminal configuration" page (code.claude.com/docs, both checked 6 December 2026). If you haven't set it up on the server yet, follow our guide to [install Claude Code](https://www.ninjabuilder.app/install-claude-code) first, using the Linux steps.

## Step 1: Sign in without a browser on the server

On first launch, `claude` tries to open a browser to log in. On a headless server there's nothing to open, but the flow still works:

1. SSH into the server and run `claude` in your project folder.
2. If no browser opens, press `c` to copy the login URL to your clipboard. Paste it into the browser on your own computer.
3. Sign in there. If the browser shows a login code instead of redirecting back, paste that code into the server's terminal at the `Paste code here if prompted` prompt.
4. The terminal shows `Login successful` and asks you to press Enter.

If pressing `c` doesn't reach your local clipboard (that depends on your terminal and SSH setup), select the URL with the mouse and copy it the usual way.

Where the login ends up matters on a shared machine. The docs say that on Linux, Claude Code stores the login in `~/.claude/.credentials.json` with file mode `0600`, so only your user can read it. Don't run Claude under a shared account. Give each person their own Linux user.

You can also sign in before your first session from the shell with `claude auth login`.

## Step 2: For scripts and CI, use a token instead

Interactive login is fine when you're sitting at the session. For a cron job, a CI runner or anything else with no one to click a link, the docs describe `claude setup-token`:

```bash
claude setup-token
```

It runs the same browser authorisation once, then prints a one-year OAuth token in the terminal. It doesn't save the token anywhere, so copy it and set it where the job runs:

```bash
export CLAUDE_CODE_OAUTH_TOKEN=your-token
```

Three limits from the docs to know before you rely on it:

- It authenticates with a Claude subscription plan, so it needs one.
- It can't start Remote Control sessions or fetch claude.ai connectors. MCP servers you configure locally still work.
- Bare mode (`--bare`) doesn't read `CLAUDE_CODE_OAUTH_TOKEN`. If your script uses `--bare`, authenticate with `ANTHROPIC_API_KEY` or an `apiKeyHelper` instead.

Treat the token like a password: keep it in your CI's secret store, not in a file in the repo.

## Step 3: Keep the session alive with tmux

SSH connections drop. Laptops sleep. Wi-Fi changes. If `claude` runs directly in your SSH shell, a dropped connection usually ends the session mid-task. Running it inside tmux keeps it going on the server while you're away.

The basic loop:

```bash
tmux new -s claude        # start a named session
claude                    # run Claude inside it
# press Ctrl+B, then D, to detach and leave it running
tmux attach -t claude     # come back later, from any SSH connection
```

### Configure tmux so Claude behaves properly

Out of the box, two things go wrong inside tmux. The docs say Shift+Enter submits your message instead of inserting a newline, and desktop notifications don't reach your outer terminal. Add these lines to `~/.tmux.conf` on the server:

```bash
set -g allow-passthrough on
set -g focus-events on
set -s extended-keys on
set -as terminal-features 'xterm*:extkeys'
```

Apply them with `tmux source-file ~/.tmux.conf`. For Shift+Enter, the docs say to detach, attach again and restart Claude Code. For notifications to reach Ghostty, Kitty or iTerm2 from a visible pane, keep the `allow-passthrough` line and restart Claude Code. On tmux older than 3.3, which has no `allow-passthrough`, the docs suggest setting `preferredNotifChannel` instead.

One more note from the same page: if you use `/terminal-setup` to configure Shift+Enter in your local terminal app, run it in the host terminal on your own machine, not inside tmux or screen, because it needs to write to that terminal's own configuration.

## Step 4: Don't let the login expire mid-task

A long unattended session on a server is exactly where an expired login hurts most. The docs give you two ways to see it coming:

- **From the shell:** run `claude auth status --text`. On recent versions, a line starting with `Sign-in ends:` shows a date range. Sign in again before the earlier date. The docs are explicit that using Claude Code doesn't extend the login.
- **Inside a session:** `/status` shows a `Login` row. Once the login has lapsed it reads `Expired — log in again`.

Claude Code also warns at startup when the end is near, with a message like `Your login expires in 3 days · run /login to renew`. Run `/login` to renew. A habit that works: check `claude auth status --text` whenever you start a session you plan to leave running overnight.

## A remote-server checklist

```text
[ ] Own Linux user per person (credentials file is per user)
[ ] Logged in via copied URL + pasted code, or claude auth login
[ ] Long tasks run inside tmux, with the four config lines added
[ ] CI/cron uses CLAUDE_CODE_OAUTH_TOKEN from a secret store, not --bare
[ ] Checked claude auth status --text before leaving a session overnight
```

## When this setup is the right one

Use the Claude CLI on the server when the code, data or hardware you need is there and moving it is a pain. Keep local sessions for everything else; they're simpler. For a refresher on what the tool does once you're signed in, see our explainer on the [Claude CLI](https://www.ninjabuilder.app/blog/what-is-claude-code).
