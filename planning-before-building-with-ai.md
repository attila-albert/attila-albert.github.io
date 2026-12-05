---
layout: default
title: "Plan first, build second: getting AI agents to think before they code"
---

# Plan first, build second: getting AI agents to think before they code

The single biggest improvement in my results with AI coding agents came from not letting them start coding straight away. A five-minute plan saves an hour of undoing a confident wrong approach.

## What a good plan contains

- **Goal** in one sentence, in user terms.
- **Files** that will change and any new ones.
- **Steps** in order, each small enough to check.
- **Risks**: data changes, breaking APIs, performance.
- **How it will be verified**: which tests, what to look at in the app.
- **Open questions** for you.

## The prompt

> Before writing code, write a short plan: goal, files to change, steps, risks, how you will verify it, and questions for me. Wait for my OK.

## How to review a plan in two minutes

1. Does the goal match what you meant?
2. Are there files in the list you did not expect? Ask why.
3. Is anything risky (migrations, deleting, auth) without a safety step?
4. Is verification real ("run the checkout test, place an order in the preview") or vague ("make sure it works")?

## When to skip planning

Typos, copy changes, one-line fixes. Planning a one-line change is overhead.

## Keep the plan alive

For bigger work, have the agent save the plan to a file and tick steps off as it goes. If a step turns out wrong, it updates the plan before continuing, not silently.

## Split big plans

If the plan has more than about seven steps, split it into separate tasks you can test one by one. Agents do better on several small tasks than one large one.

[Ninja Builder](https://ninjabuilder.app) has agents that plan, build and check as separate roles, so the plan is written and approved before the building agent starts.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
