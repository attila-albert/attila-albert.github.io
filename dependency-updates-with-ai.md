---
layout: default
title: Updating dependencies with an AI agent without breaking your app
---

# Updating dependencies with an AI agent without breaking your app

Dependency updates are a perfect job for an AI agent: tedious, well documented, and easy to verify if you have tests. They also go badly when done all at once. Here is a safe routine.

## Patch and minor updates: batch them

Ask the agent to update all patch and minor versions together, run the full test suite and the build, and report anything that changed behaviour. These rarely break.

## Major updates: one at a time

> Update only `<package>` from v4 to v5. Read its migration guide first and list the breaking changes that affect our code, with file references. Wait for my OK, then apply them.

Reading the migration guide first is the key step. Without it, the agent fixes compile errors one by one and misses the behaviour changes that do not cause errors.

## Watch for these

- **Lockfile churn**: a huge lockfile diff for one package means many transitive updates. Fine, but test well.
- **Peer dependency warnings**: do not silence them with force flags.
- **New install scripts** in a package: check before running.
- **Removed defaults**: options that used to be on by default and now are not.

## Supply-chain hygiene

- Do not let the agent add a new dependency without saying why and what it replaces.
- Prefer well-maintained packages with recent releases.
- Never run a package's install command from a random README without checking it.

## Verify like a user

After a major update, click through the main paths in the running app: sign in, the core action, payments. Build tools and UI libraries often break visuals without failing a test.

## Commit per package

One commit per major update makes it easy to revert one without losing the rest.

[Ninja Builder](https://ninjabuilder.app) includes a supply-chain risk check in its Builder Kit and a Git client that shows each update's diff on its own.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
