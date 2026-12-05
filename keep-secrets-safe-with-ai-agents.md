---
layout: default
title: Keeping secrets safe when AI agents run commands
---

# Keeping secrets safe when AI agents run commands

Coding agents now read your files, run your terminal commands and push to your repos. That is what makes them useful, and it is also why a leaked API key is one careless step away. Here are the habits that keep secrets where they belong.

## Where leaks actually happen

- **Hard-coded keys.** The agent needs a key to test something and pastes it straight into the code "for now".
- **Committed env files.** A new project without a `.gitignore` entry for `.env`, and one `git add .` later it is on GitHub.
- **Logs and screenshots.** Debug output that prints the full request, headers and all.
- **Client-side bundles.** A server-only key used in front-end code ships to every visitor's browser.
- **Chat transcripts.** You paste a key into the chat to "help" the agent; now it lives in history you do not control.

## Habits that prevent most of it

1. **Create `.gitignore` before the first commit.** Include `.env*`, keep `.env.example` with names only.
2. **Give the agent names, never values.** "The Stripe key is in `STRIPE_SECRET_KEY`" is all it needs.
3. **Add a rule to your agent instructions:** never print, log or commit secret values; ask before adding any new secret.
4. **Separate public and server keys.** Only variables meant for the browser get the public prefix your framework uses.
5. **Scan before you push.** A secret scanner as a pre-commit hook catches what review misses.
6. **Use test keys locally.** If one leaks, it cannot charge a card or delete real data.

## Limit what the agent can touch

Agents should not need your production database password to build a settings page. Run them against local or staging services, and approve commands that reach outside the project folder. Many agent tools have a permission mode that asks before risky commands; keep it on for anything involving deploys, deletes or credentials.

## If a key leaks

Rotate it first, then clean up. Removing the commit does not help once it has been pushed; bots scan public repos within minutes. Revoke, issue a new key, update your env, and only then rewrite history if you must.

## A quick pre-deploy check

Before putting anything online, ask the agent to run a security pass: search for keys in the code, check the env file is ignored, check database access rules, and look for debug mode left on. [Ninja Builder](https://ninjabuilder.app) ships this as a ready-made check that agents run before a deploy, and its guardrails ask before risky commands. Whatever you use, make the check a habit, not an afterthought.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). Back to the [guides index](./).*
