---
layout: default
title: Hitting your AI plan's usage limit mid-task: how to avoid it
---

# Hitting your AI plan's usage limit mid-task: how to avoid it

Every AI subscription has limits, usually a rolling window plus a weekly cap. Hitting one in the middle of a feature is the most annoying way to lose an afternoon. Most of it is avoidable.

## Where the tokens go

- **Long chats.** Every reply re-reads the whole conversation. A chat that has run for hours costs far more per message than a fresh one.
- **Reading big files** the task did not need.
- **Retries.** Five attempts at the same fix cost five times as much.
- **Large tool outputs**: full test logs, huge JSON, entire build output.

## Habits that stretch a plan

1. Start a new chat per task, with a short summary instead of the old history.
2. Tell the agent which files matter, so it does not read the whole repo.
3. Ask for test output trimmed to failures.
4. Stop a reply the moment it goes the wrong way.
5. Use a cheaper or local model for chores: renames, commit messages, explanations.

## Watch the meter

Know where you are in the window before starting something big. Starting a large refactor with 10% left is asking for a half-finished change.

## When you do hit the limit

Commit or checkpoint what works, write a handoff note, and pick it up when the window resets, or continue on another provider you already pay for.

[Ninja Builder](https://ninjabuilder.app) shows your plan's usage in the top bar for each account and lets you continue a chat on another provider you are signed in to, such as ChatGPT, Gemini or a local model.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
