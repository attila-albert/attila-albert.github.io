---
layout: default
title: "AI coding tools and dependency upgrades: one package, one major version, one commit at a time"
description: "'Update all our dependencies' is one of the most tempting prompts to give an AI coding tool, and one of the worst. The agent bumps forty packages, three of"
---

# AI coding tools and dependency upgrades: one package, one major version, one commit at a time

*By Tomás Herrera, NBT*

"Update all our dependencies" is one of the most tempting prompts to give an AI coding tool, and one of the worst. The agent bumps forty packages, three of them jump a major version, the build breaks in two places, and the fix for one hides the cause of the other. You end up with a large diff nobody can review and a vague feeling that something changed in how dates are parsed.

Dependency upgrades are a good job for an agent. They're repetitive, they need reading changelogs, and the checks are clear. They just need a routine that keeps each step small. This guide uses npm and `npm outdated`; the same pattern works for pip, Cargo or Go modules.

## Step 1: get the real picture with npm outdated

Before any prompt, run:

```bash
npm outdated
```

The npm docs explain the columns:

- **Wanted** is the highest version that satisfies the semver range in your `package.json`.
- **Latest** is the version tagged `latest` in the registry.
- **Location** is where the package sits in the installed tree.
- **Depended by** shows which package depends on it.

And the colours: red means a newer version matches your semver range, "so you should update now". Yellow means a newer version is above your range, usually a new major (or a new 0.x minor), so proceed with caution.

That split is the whole plan. Red rows are low-risk updates you can batch. Yellow rows are one-at-a-time jobs. For a machine-readable list to hand the agent, `npm outdated --json` prints the same data as JSON. By default you only see your direct dependencies; `--all` lists everything.

## Step 2: write the rules once

Put this in your project's instruction file so every session follows it:

```markdown
## Dependency upgrades
- Start from `npm outdated --json`.
- Batch 1: all updates within the current semver range (Wanted), one commit.
- Then one package per commit for anything that needs a new major.
- Before a major bump, read that package's changelog or migration guide
  for every version in between and list the breaking changes that touch our code.
- After each step: `npm ci`, the full test suite, the type check and the build.
- Never change a test to make an upgrade pass without asking first.
- Commit message: "deps: <package> <old> -> <new>" plus the breaking changes handled.
```

The "never change a test" line is there because the quickest way for an agent to turn a failing upgrade green is to adjust the assertion. Sometimes that is right. You should be the one deciding.

## Step 3: the safe batch first

Prompt:

> Run npm outdated --json. Update every package to its Wanted version only, no new majors. Then run npm ci, the tests, the type check and the build. Show me the list of packages that changed and the check results. Commit if everything passes.

This clears out most of the noise in one reviewable commit. If something breaks here, it's a bug in a package that claims to be compatible, and the list of suspects is short.

## Step 4: majors, one at a time

Now take the yellow rows in order, starting with the ones fewest other packages depend on. For each:

> Upgrade `<package>` from `<current>` to `<latest>`. First, read its changelog or migration guide for every major version in between and list each breaking change, with the files in our repo that it affects (search for the APIs). Wait for my OK on the list. Then make the change, run the checks, and commit.

The pause for your OK is deliberate. The list of breaking changes is a short document you can check in two minutes, and it's where a wrong assumption is cheapest to catch. An agent that says "no breaking changes affect us" for a package whose removed function appears in your code has shown you it skipped the reading.

## Step 5: when an upgrade fails

Give the agent a clear way out instead of letting it try fixes indefinitely:

> If the checks still fail after two attempts, revert this package's change, and write a short note in docs/upgrades.md: package, target version, what failed, and your best guess why. Then move on to the next package.

You end the session with a set of clean commits for what worked and a written list of what didn't, instead of one big tangled branch.

## Step 6: review the lockfile, not just package.json

The real change lives in `package-lock.json`. Two quick checks in review:

1. Run `npm outdated` again. The rows you upgraded should be gone or show the new version.
2. Skim the lockfile diff for packages you didn't expect to change. A major bump of one library can pull new versions of its own dependencies; that's normal, but a surprising new package deserves a look.

## Why small steps beat a big bang

- **Bisectable.** If production breaks next week, `git bisect` lands on one package instead of forty.
- **Reviewable.** Each commit has one reason and one list of breaking changes.
- **Revertible.** You can undo one upgrade without losing the others.
- **Honest.** The agent has to show its reading before it touches code.

## A prompt to start with today

> Run npm outdated and sort the results into: safe now (Wanted), majors (Latest above Wanted), and anything with a 0.x version. Don't change anything yet. For each major, tell me how many files in our code import it.

That alone tells you whether this is a one-hour job or a week of careful steps, and gives the agent its plan.

These habits transfer between tools. If you're comparing [AI coding tools](https://www.ninjabuilder.app/claude-code-vs-cursor) for this kind of maintenance work, our Claude Code vs Cursor comparison looks at how each one runs commands and checks its own work.

*Sources, checked 2026-12-06: npm Docs, "npm outdated" (columns, colour meaning, --json and --all).*
