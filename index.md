---
layout: default
title: Memory for AI coding agents
---

# Memory for AI coding agents: what to save and what to forget

Every new chat with a coding agent starts from zero. It does not remember that your dates are stored in UTC, that the last time it touched the payment code it broke refunds, or that you hate modal dialogs. So you repeat yourself, and it repeats its mistakes.

"Memory" features try to fix this. Done badly, they fill the context with stale trivia. Done well, they are the difference between an intern and a colleague.

## Three kinds of memory

**1. Project rules.** Stable facts and hard rules: stack, commands, conventions, never-do-this. These belong in a file in the repo (`AGENTS.md` or `CLAUDE.md`) so they are versioned and shared with your team.

**2. Lessons.** Things learned from mistakes: "The deploy script needs the VPN", "Run migrations before seeding". Short, specific, written right after the mistake.

**3. Preferences.** How you like to work: "Show me a plan before big changes", "Plain language, no jargon". These are about you, not the project, and can follow you across projects.

## What not to save

- Long summaries of past chats. They go stale and waste context.
- Anything you can derive from the code. If the agent can read it, do not memorise it.
- Temporary state ("currently fixing the login bug"). Put that in a task list, not memory.

## Keep memory honest

Memory is only useful if it is true. A few habits:

1. Date each entry so old ones can be reviewed.
2. When a memory turns out wrong, delete it instead of adding a correction next to it.
3. Keep an index: one line per memory, so the agent can load only what is relevant.

## A simple setup

Start with a rules file in the project root. Add a `lessons` section you append to every time you undo an agent change. Review it monthly and prune.

Tools are starting to automate this. [Ninja Builder](https://ninjabuilder.app) keeps a per-project and a personal memory that agents read at the start of each chat and update when they learn something, while your rules file stays in the repo where you can review it. Whatever you use, the goal is the same: never teach the agent the same lesson twice.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More guides on the [Ninja Builder blog](https://ninjabuilder.app/blog).*
