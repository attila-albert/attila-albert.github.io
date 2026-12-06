---
layout: default
title: "Vibe coding a website uptime checker that pings you on Discord: a first project that alerts once, not fifty times"
description: "If you have a website, a shop, a portfolio or a small app, you've probably found out it was down from someone else. A tiny uptime checker fixes that: every"
---

# Vibe coding a website uptime checker that pings you on Discord: a first project that alerts once, not fifty times

*By Daniel Okafor, NBT*

If you have a website, a shop, a portfolio or a small app, you've probably found out it was down from someone else. A tiny uptime checker fixes that: every few minutes it visits your pages, and if one stops answering, your phone buzzes.

It's also a great first vibe coding project: small, real, and full of the traps (spam alerts, secrets in code, silent failures) that teach you to steer an AI agent. If the term is new to you, start with our explainer on [what is vibe coding](https://www.ninjabuilder.app/blog/what-is-vibe-coding), then come back.

You'll need: Python 3 (already on most Macs and Linux machines), an AI coding agent in a terminal or app, and a Discord server where you can create a webhook. The Discord facts below come from Discord's webhook API documentation, read on 6 December 2026.

## What you're building

One script, `check_sites.py`, that:

1. reads a list of URLs from `sites.txt`,
2. visits each one with a short timeout,
3. remembers which ones were up or down last time in `state.json`,
4. posts to a Discord channel only when something **changes**: up to down, or down to up.

Point 4 is the whole difference between a useful tool and one you mute on day two.

## Before you prompt: get a webhook URL

A Discord webhook is a special URL. Anything you send to it appears as a message in one channel. Create one for a channel in your server (Discord's help article "Intro to Webhooks" walks through the clicks) and copy the URL.

Treat it like a password: Discord's docs call the token inside it "the secure token of the webhook".

## Prompt 1: the plan, not the code

> I want a Python 3 script, check_sites.py, that checks if my websites are up and alerts me on Discord. Use only the standard library, no pip installs. Read URLs from sites.txt, one per line, ignoring blank lines and lines starting with #. Before writing code, describe the plan in five bullet points and list what could go wrong.

A plan lets you catch misunderstandings while they're cheap. A good one mentions timeouts, redirects and what counts as "down".

**Checkpoint:** the plan says "standard library only", reads `sites.txt`, and mentions a timeout. Then say "go ahead".

## Prompt 2: keep the secret out of the code

> Read the Discord webhook URL from an environment variable called DISCORD_WEBHOOK_URL. If it's missing, print a clear error and exit with code 1. Never print the full URL anywhere, including in error messages.

Agents love to paste the URL into the script "for testing", which is how webhook URLs end up on GitHub. The last sentence closes a sneakier leak: a crash message that prints the URL.

**Checkpoint:** search the script for `discord.com`. It should appear nowhere, or only in a comment.

## Prompt 3: what "down" means

> Treat a site as down if the request times out after 10 seconds, can't connect, or returns a status code of 500 or higher. Follow redirects. A 404 counts as up but should be reported once as a warning. Count a site as down only after 2 failed checks in a row, so one slow response doesn't alert me.

The two-in-a-row rule is the anti-spam trick: one hiccup is normal, two in a row is worth a buzz.

**Checkpoint:** ask the agent "where do you store the count of failed checks between runs?" The answer should be `state.json`. If it says "in a variable", the count resets every run and the rule does nothing.

## Prompt 4: alert on changes only, and make sure the alert arrived

> Save each site's status and failure count in state.json. Send a Discord message only when a site changes from up to down or from down to up. Use the webhook's execute endpoint with ?wait=true so Discord confirms the message was saved, and treat any other response as a failed alert: print it and exit with code 2. Keep each message under 2000 characters.

Two details from Discord's docs are behind this prompt:

- **`wait`**: the execute endpoint has a `wait` query parameter that defaults to `false`. With `false`, the docs say a message that isn't saved doesn't return an error. In other words, your alert can vanish and the script thinks it worked. With `wait=true`, Discord waits for confirmation and returns the created message.
- **2000 characters**: the `content` of a webhook message can be up to 2000 characters. If ten sites go down at once, a long message could be refused. One short line per site keeps you well under.

**Checkpoint:** state.json exists after the first run and lists every site.

## Prompt 5: an honest test

> Add a --test flag that sends one message saying "Uptime checker test" and exits. Then walk me through testing the down alert without breaking my real site.

A good answer suggests adding a fake URL to `sites.txt`, something like `https://does-not-exist.invalid`, running the script twice (remember the two-in-a-row rule), and checking that you get exactly one alert. Then remove the line, run twice more, and check you get exactly one "back up" message.

Run it:

```bash
export DISCORD_WEBHOOK_URL='paste-your-webhook-url-here'
python3 check_sites.py --test
python3 check_sites.py
python3 check_sites.py
```

**Checkpoint:** one test message, one down alert, no duplicates. If you got two down alerts, the state isn't being saved. Paste the output back to the agent and say exactly that.

## Step 6: run it every five minutes

On a Mac or Linux machine that stays on, cron is enough. Ask the agent to write the line for you, and to put the webhook URL in a small file only you can read rather than in the crontab itself. You'll end up with something like:

```
*/5 * * * * cd /home/you/uptime && . ./.env && /usr/bin/python3 check_sites.py >> checks.log 2>&1
```

Add `.env` and `state.json` to `.gitignore` if you put this in a git repo.

## Mistakes beginners make here, and the sentence that fixes each

| What happened | Tell the agent |
|---|---|
| Fifty alerts in an hour | "Only alert on a change of status, stored in state.json between runs." |
| Webhook URL in the code | "Read it from DISCORD_WEBHOOK_URL and never print it." |
| Script hangs forever on one site | "Use a 10-second timeout on every request." |
| No alerts, ever | "Use ?wait=true and exit with an error if Discord doesn't confirm." |
| One flaky site keeps alerting | "Two failed checks in a row before calling it down." |

That's the real lesson of vibe coding: you don't write the code, but you do describe the behaviour precisely.

Disclosure: we make Ninja Builder, a desktop app that runs AI coding agents for you. Its Schedules (Menu › Schedules) run a prompt on a timer, for example "every hour: check the build", each run in a chat of its own. That is handy for asking an agent to read checks.log once a day and summarise the outages.
