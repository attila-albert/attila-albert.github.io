---
layout: default
title: Keeping an eye on your AI agents from your phone
---

# Keeping an eye on your AI agents from your phone

Long agent tasks have an awkward shape: ten minutes of work, then a question that blocks everything until you answer. If you are away from your desk, the agent waits for an hour. A phone that can see and answer the agent fixes that.

## What you actually need on the phone

Not a full IDE. Three things:

1. **Notifications** when an agent finishes, gets stuck or asks a question.
2. **Reading** the last messages and what changed.
3. **Answering**: approve a plan, pick option A or B, say "continue".

## What to keep on the desktop

Reviewing large diffs, debugging, and anything involving secrets. The phone is for steering, not for deep work.

## Set agents up to work well remotely

- Ask for plans up front and approve them before you leave, so the agent can run longer alone.
- Tell it to batch questions instead of stopping at every small one.
- Have it finish with a short summary: what was done, what is left, what it needs from you.

## Security

Your phone is now a remote control for something that can change code. Use the device lock, keep the connection end-to-end encrypted, and avoid typing secrets into a mobile chat.

## A day with it

Start a feature before lunch with an approved plan. Get a notification that tests are failing on one step and the agent proposes two fixes. Pick one from the phone. Come back to a finished branch and review the diff properly at your desk.

[Ninja Builder](https://ninjabuilder.app) has an iPhone companion app: see every chat, get notified when agents finish or ask something, and reply by text from anywhere.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
