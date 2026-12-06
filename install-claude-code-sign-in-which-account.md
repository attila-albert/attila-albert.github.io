---
layout: default
title: "You installed Claude Code. Now sign in with the right account: subscriptions, Console, cloud and tokens, and which one wins"
description: "Most guides to install Claude Code stop at the moment `claude --version` prints a number. The next step trips more people up than the install: signing in. "
---

# You installed Claude Code. Now sign in with the right account: subscriptions, Console, cloud and tokens, and which one wins

*By Tomás Herrera, NBT*

Most guides to install Claude Code stop at the moment `claude --version` prints a number. The next step trips more people up than the install: signing in. Claude Code accepts several kinds of accounts, and if more than one credential is on your machine, it picks one by a fixed order you may not expect. That order decides whose plan or bill your work lands on.

This guide covers what happens on first launch, which account type fits which situation, how to check what you're signed in with, and the precedence rules. If you haven't installed it yet, see our guide to [install Claude Code](https://www.ninjabuilder.app/install-claude-code) first.

## First launch: the browser sign-in

Run `claude` in a terminal. On first launch, Claude Code opens a browser window to log in. Three details from the docs help when it doesn't go smoothly:

- If the browser doesn't open, press `c` to copy the login URL and paste it into a browser yourself.
- If the browser shows a code instead of sending you back, paste it at the `Paste code here if prompted` prompt in the terminal.
- When it works, the terminal shows `Login successful` and asks you to press Enter.

You can also sign in before your first session with `claude auth login` in your shell.

## Which account type to choose

The authentication docs list these options:

| Account type | Who it's for | How you sign in |
|---|---|---|
| Claude Pro, Max or Ultra subscription | Individuals who want a monthly plan with usage limits | Your claude.ai account in the browser |
| Claude for Teams or Enterprise | People whose company invited them | The claude.ai account your admin invited |
| Claude Console | Pay per token, often for teams or API users | Console credentials, with or without creating an API key |
| Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry | Companies that buy models through their cloud | Set the provider's environment variables before running `claude`, or pick **3rd-party platform** at the login prompt |
| Claude apps gateway | Organisations running Anthropic's self-hosted gateway | Corporate SSO through `/login` |

For a solo developer, the choice is mostly between a subscription (fixed monthly price, usage limits) and a Console account (pay for what you use). For current plan prices, check claude.com/pricing on the day you sign up; prices and plan names change.

## Check what you're signed in with

Two commands tell you:

- Inside a session, `/status` shows the active credential. Its `Login` row reads `Expired — log in again` if your stored login has run out.
- In your shell, `claude auth status --text` shows, in Claude Code v2.1.318 or later, a line starting with `Sign-in ends:` with a date range for a claude.ai login.

The docs are specific about that date range: sign in again before the earlier date, and using Claude Code doesn't extend the login. When the earlier date arrives, Claude Code warns at startup (`Your login expires in 3 days · run /login to renew`), and `/login` renews it. This matters most for long unattended work: the docs note that a Remote Control session that outlives the login disconnects until you sign in again.

To sign out, type `/logout`. The docs mention this also resets first-launch setup, so the next `claude` walks you through login again.

## The precedence order: which credential wins

This is the part that causes surprise bills. If several credentials are present, Claude Code uses the first one it finds in this order (from the docs):

1. Cloud provider credentials, when `CLAUDE_CODE_USE_BEDROCK`, `CLAUDE_CODE_USE_VERTEX` or `CLAUDE_CODE_USE_FOUNDRY` is set.
2. The `ANTHROPIC_AUTH_TOKEN` environment variable, sent as a bearer token (used with LLM gateways and proxies).
3. The `ANTHROPIC_API_KEY` environment variable. In interactive mode you're asked once whether to use it, and your choice is remembered; you can change it later with the "Use custom API key" toggle in `/config`.
4. Output from an `apiKeyHelper` script.
5. The `CLAUDE_CODE_OAUTH_TOKEN` environment variable, a long-lived token from `claude setup-token`.
6. Anthropic profile and federation credentials.
7. Your subscription login from `/login`.

Notice that your subscription login is last. An `ANTHROPIC_API_KEY` left in your shell profile from an old script can quietly take over, and then your Claude Code usage is billed per token to that key's account instead of drawing from your plan. If your usage looks wrong, check your environment first:

```bash
env | grep -E 'ANTHROPIC|CLAUDE_CODE_USE|CLAUDE_CODE_OAUTH'
```

Then run `/status` to confirm which credential is active.

## CI and scripts: the long-lived token

A CI runner can't open a browser. For that, the docs describe `claude setup-token`: it runs the same browser sign-in on your machine and prints a one-year OAuth token. It doesn't save the token anywhere, so copy it straight into your CI system's secret store and expose it as `CLAUDE_CODE_OAUTH_TOKEN`. Never commit it.

## Work and personal accounts on one machine

To stay signed in to two accounts, give each its own configuration folder with `CLAUDE_CONFIG_DIR`. The docs' example is a shell alias:

```bash
alias claude-work='CLAUDE_CONFIG_DIR=~/.claude-work claude'
```

The first time you run `claude-work`, it walks you through login for that folder. Each folder has its own settings, session history and login. One limit the docs mention: separate folders don't keep two Console sign-ins made without an API key apart, because that kind of sign-in is stored outside the configuration folder.

## Where your login is stored

Good to know when you clean up a machine:

- **macOS**: the encrypted macOS Keychain. If the Keychain refuses the write (for example when it's locked in an SSH session), Claude Code falls back to `~/.claude/.credentials.json` with file mode `0600`.
- **Linux**: `~/.claude/.credentials.json`, mode `0600`.
- **Windows**: `%USERPROFILE%\.claude\.credentials.json`, protected by your user profile's access controls.

With `CLAUDE_CONFIG_DIR` set, the credentials file lives under that folder instead.

## Signing in from a desktop app instead

Disclosure: we make Ninja Builder, a desktop app for Claude Code and other coding agents. Its first-run **Choose an AI provider** window has a Claude option: if Claude isn't on your computer yet, the app gets it ready, then Anthropic's own sign-in page opens in your browser for your Claude account (Pro, Max, Team or Enterprise). You can add more accounts later. Underneath it's the same sign-in described above, so the precedence rules still apply to anything in your environment.

## A two-minute checklist after you install

1. Run `claude` and complete the browser sign-in.
2. Run `/status` and confirm the login is the account you meant.
3. Check your environment for stray `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN` values.
4. Note when your login ends (`claude auth status --text`).
5. For CI, make a token with `claude setup-token` and store it as a secret.

*Sources, checked 2026-12-06: Claude Code docs, "Authentication" (log in, account types, multiple accounts, credential management, login expiry, precedence, long-lived tokens). Product details from the Ninja Builder Guide.*
