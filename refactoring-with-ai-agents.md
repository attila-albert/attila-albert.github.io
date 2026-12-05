---
layout: default
title: "Refactoring with AI agents: small steps, same behaviour"
---

# Refactoring with AI agents: small steps, same behaviour

A refactor changes the shape of code without changing what it does. AI agents are fast at the shape part and careless about the "without changing what it does" part. These habits keep refactors safe.

## Pin the behaviour before you move anything

If the code has no tests, the first task is not the refactor:

> Write characterisation tests for `orders/total.ts` that capture its current behaviour, including odd cases. Do not change the code. Run them.

Now any behaviour change shows up as a failing test.

## One kind of change per step

Rename, then move, then extract, then simplify. Each as its own commit. Mixing "rename and also fix this bug" in one step makes the diff unreadable and the bug fix untraceable.

## Say what "done" means

> Goal: `total.ts` under 150 lines, no function over 30 lines, same public API, all tests green. Stop when that is true.

Without a finish line, agents keep "improving".

## Keep the public interface

Callers should not change unless that is the point. Ask the agent to list every call site it touched and why.

## Watch for silent behaviour changes

- Reordered operations with side effects.
- Changed default values.
- "Simplified" conditions that drop an edge case.
- Swapped libraries ("I replaced moment with date-fns") nobody asked for.

## Big refactors: plan, then branch

Have the agent write a plan, work on a branch, and commit after each green step. If it goes wrong, you drop the branch, not your afternoon.

[Ninja Builder](https://ninjabuilder.app) keeps a checkpoint before every agent turn and shows each step in its Git client, which makes step-by-step refactors easy to review and to undo.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
