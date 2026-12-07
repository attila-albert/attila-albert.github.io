---
layout: default
title: "How to use Claude Code when Git says 'You are in 'detached HEAD' state': keep the commits and get back on a branch"
description: "You asked the agent to check how a feature worked in an older version. It ran `git checkout` with a commit hash, made a fix while it was there, committed, "
---

# How to use Claude Code when Git says "You are in 'detached HEAD' state": keep the commits and get back on a branch

*By Daniel Okafor, NBT*

You asked the agent to check how a feature worked in an older version. It ran `git checkout` with a commit hash, made a fix while it was there, committed, and moved on. Later you switch back to `main` and Git prints something like this:

```
Warning: you are leaving 1 commit behind, not connected to
any of your branches:

  4f2c9a1 Fix rounding in invoice totals

If you want to keep it by creating a new branch, this may be a good time
to do so with:

 git branch <new-branch-name> 4f2c9a1
```

Or you run `git status` and see `HEAD detached at 3b7e0d2`. Either way, commits made in that state belong to no branch, and Git will eventually clean them up. Nothing is lost yet. This guide shows how to check where you are, rescue the commits, and set the agent up so it doesn't leave work there.

## What detached HEAD means

`HEAD` is Git's pointer to what you have checked out. Normally it points at a branch name, and the branch points at a commit. When you commit, the branch moves forward and `HEAD` follows.

When you check out a commit hash, a tag, or a remote branch like `origin/main` directly, `HEAD` points at a commit with no branch in between. You can look around, build, run tests and even commit. But new commits hang off that point with no name, and when `HEAD` moves elsewhere, nothing refers to them.

Common ways an agent ends up there:

- `git checkout 3b7e0d2` to "look at the old version"
- `git checkout v1.2.0` to reproduce a bug in a release
- `git checkout origin/feature-x` instead of `git switch feature-x`
- a `git rebase` that stopped on a conflict (status shows "interactive rebase in progress" as well)
- `git bisect`, which detaches on purpose while it tests commits

## Step 1: see where you are

```bash
git status
git log --oneline --graph --decorate -10 --all
```

`git status` tells you if `HEAD` is detached and whether a rebase or bisect is running. The graph shows your commits and which branch names point where. Commits above the detached point that carry no branch label are the ones at risk.

If a rebase or bisect is in progress, finish or abort that first (`git rebase --continue` / `--abort`, `git bisect reset`). Don't make a rescue branch in the middle of either.

## Step 2: still detached? Make a branch where you stand

If you haven't switched away yet, this is the whole fix:

```bash
git switch -c fix/invoice-rounding
```

Your commits now belong to `fix/invoice-rounding`. Nothing is copied or rewritten; the branch name simply points at the current commit.

## Step 3: already switched away? Find the commit

If Git printed the warning, the hash is in it: `git branch fix/invoice-rounding 4f2c9a1`.

If the message has scrolled away, use the reflog, Git's diary of where `HEAD` has been:

```bash
git reflog -20
```

You'll see lines like:

```
9d1e44b HEAD@{0}: checkout: moving from 4f2c9a1 to main
4f2c9a1 HEAD@{1}: commit: Fix rounding in invoice totals
3b7e0d2 HEAD@{2}: checkout: moving from main to 3b7e0d2
```

The commit you want is the last one before "moving from … to main". Name it:

```bash
git branch fix/invoice-rounding 4f2c9a1
git log --oneline -3 fix/invoice-rounding
```

The reflog is local to your machine and kept for a while (90 days by default for reachable entries, less for unreachable ones), so rescue sooner rather than later. If you work in a separate worktree, each worktree has its own `HEAD` reflog: run the command there.

## Step 4: bring the fix where it belongs

The rescued branch starts from the old commit, not from today's `main`. Pick one:

- **Just the fix, on main:**
  ```bash
  git switch main
  git cherry-pick 4f2c9a1
  ```
- **A branch for review, rebased onto current main:**
  ```bash
  git switch fix/invoice-rounding
  git rebase main
  ```
- **A fix for the old release itself:** create a maintenance branch from the tag (`git switch -c release/1.2 v1.2.0`) and cherry-pick onto that.

Run the tests after either. A fix made against old code can conflict with, or quietly undo, newer changes.

## Step 5: use the commands that don't detach

Most of the time the agent only needs to read old code, not check it out:

```bash
git show v1.2.0:src/invoice.ts      # one file at an old version
git diff v1.2.0 main -- src/        # what changed since
git log -p -S "roundTotal" -- src/  # when a line appeared or changed
```

When it really needs a working copy of an old version, a separate worktree keeps your main folder on its branch:

```bash
git worktree add ../app-v1.2 v1.2.0
```

`git switch` refuses to detach unless you pass `--detach`, so prefer it to `git checkout`.

## Step 6: give the agent rules

Put these in the project's `CLAUDE.md`:

```
Git:
- Use git switch for branches. Never check out a commit, tag or origin/* directly unless I ask.
- To read old code, use git show <rev>:<path> or git diff; for a full old copy, use git worktree add.
- Before committing, run git status. If HEAD is detached, stop and tell me; create a branch first.
- Never run git gc, git prune or git reflog expire.
```

A Claude Code `PreToolUse` hook on Bash that blocks `git commit` when `git symbolic-ref -q HEAD` fails backs this up.

Disclosure: we make Ninja Builder, a desktop app that runs Claude and other coding agents. Its Git window shows branch and tag names on the commits in its graph and a ✓ on the checked-out branch, and its Branch button makes a new branch and switches to it, so a commit with no label above your branches stands out and step 2 is one click. The reflog rescue in step 3 still happens in the terminal.

If you're still finding your way around the agent itself, start with [how to use Claude Code day to day](https://www.ninjabuilder.app/blog/what-is-claude-code).

## Checklist

1. `git status`: detached? rebase or bisect running?
2. Still there: `git switch -c <name>`.
3. Switched away: find the hash in the warning or `git reflog`, then `git branch <name> <hash>`.
4. Cherry-pick or rebase onto current `main`, then test.
5. Read old code with `git show`, `git diff` or a worktree.
6. Write the rules into `CLAUDE.md`.
