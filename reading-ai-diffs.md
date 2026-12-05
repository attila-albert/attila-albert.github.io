---
layout: default
title: How to review an AI agent's diff in five minutes
---

# How to review an AI agent's diff in five minutes

You do not need to read every line an agent writes. You need to read the right lines. This is the routine I use after every agent task.

## 1. Look at the file list first

Before any code, look at which files changed. Ask: did I expect each of these? A surprise file (a config, a lockfile, a test you did not mention) is where problems hide. Open those first.

## 2. Check the size against the task

A one-line request should produce a small diff. If it is ten times bigger than you expected, stop and ask why before reading further.

## 3. Read deletions before additions

Removed code is riskier than added code. Look for deleted validation, deleted error handling, deleted or skipped tests, and loosened types (`any`, `# type: ignore`).

## 4. Search for the usual suspects

- Hard-coded secrets, URLs or user IDs.
- `TODO` and `for now` comments: the agent is telling you it cut a corner.
- Catch blocks that swallow errors.
- New dependencies.

## 5. Run it

Read the test output, not the summary. Open the changed page. Two minutes of running beats twenty of reading.

## When to read everything

Payments, authentication, data deletion and migrations. For these, read every line, or ask a second agent to review the diff with a fresh context and compare the findings.

## Make it easier next time

Small tasks make small diffs. A rule like "change only what the task asks; list other problems at the end" keeps diffs reviewable.

[Ninja Builder](https://ninjabuilder.app) shows each agent turn's changes in its built-in Git client and keeps a checkpoint before every turn, so a bad diff is one click from undone.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
