---
layout: default
title: "Fixing bugs with AI agents: cause first, then the fix"
---

# Fixing bugs with AI agents: cause first, then the fix

Ask an AI agent to "fix this error" and it will usually make the error go away. That is not the same as fixing the bug. The most common result is a try/catch around the symptom or a special case for the exact input you showed. Here is the routine that gets real fixes.

## 1. Give it everything a developer would want

The exact error text, the steps to reproduce, what you expected, and when it started. If it used to work, say which version did.

## 2. Ask for the cause before any code

> Do not change any code yet. Find the cause of this bug and explain it in two or three sentences, with the file and line.

If the explanation does not make sense to you, it is probably wrong. Push back before a single line changes.

## 3. Reproduce it with a test

> Write a test that fails because of this bug. Run it and show me it failing.

Now the bug is pinned down and cannot come back unnoticed.

## 4. Fix with the smallest change

> Fix the cause with the smallest change. Do not refactor anything else. Run the new test and the related suite.

## 5. Check the neighbours

Ask: "Where else could the same mistake exist?" The same off-by-one or missing null check often appears in sibling functions.

## Signs the agent is guessing

- The fix adds a condition for the exact value in your example.
- Errors are caught and ignored.
- The diff touches many files for a one-line bug.
- Third attempt, still not fixed. Stop, roll back, and re-brief with what you learned.

## Regressions: let git do the search

If it worked last week, ask the agent to use `git bisect` with the repro steps. It finds the breaking commit faster than reasoning about the code.

[Ninja Builder](https://ninjabuilder.app) has a playbook for bug fixing that follows these steps, with checkpoints before every turn so a wrong guess is easy to undo.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
