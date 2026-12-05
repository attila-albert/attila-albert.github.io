---
layout: default
title: "Checkpoints and undo with AI coding agents: never lose a good state"
---

# Checkpoints and undo with AI coding agents: never lose a good state

The scariest moment with a coding agent is when a working app stops working and you are not sure which of the last six changes did it. The fix is cheap: save a known-good state often, and make going back a habit, not an emergency.

## Three layers of undo

1. **Per-turn checkpoints.** A snapshot of the files before each agent turn. Undo one turn without touching anything else. Some tools do this for you; otherwise a `git stash`-style snapshot script works.
2. **Commits at working states.** Every time the app works and you would be sad to lose it, commit. Small commits, plain messages.
3. **Branches for experiments.** Anything you might throw away ("try a new layout") goes on a branch.

## When to roll back instead of fixing forward

Roll back when:

- The agent has tried twice to fix its own bug and the diff keeps growing.
- You cannot explain what changed in the last turn.
- Unrelated things broke.

Fix forward only when the problem is small and you understand it.

## Rolling back well

Going back is half the job. Then tell the agent what went wrong:

> I reverted your last change. It moved the validation into the component and broke the form on mobile. Try again keeping validation in `lib/validate.ts`, and test on a 375 px wide screen.

The second attempt is usually better because the agent now knows what not to do.

## Watch out for things outside the files

Checkpoints restore files. They do not undo a database migration that ran, an email that was sent, or a package that was published. For those, the agent should ask first.

## A simple routine

- Before a big request: commit.
- After each turn: glance at the diff.
- Working again: commit.
- Two failed fixes in a row: roll back and re-brief.

[Ninja Builder](https://ninjabuilder.app) takes a checkpoint before every agent turn and has a built-in Git client, so rolling back a turn or a whole afternoon is one click.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
