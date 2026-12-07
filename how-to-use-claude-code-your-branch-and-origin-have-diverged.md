---
layout: default
title: "How to use Claude Code when 'Your branch and 'origin/main' have diverged': choose merge, rebase or reset without losing anyone's work"
description: "You leave the agent working on `main`, a teammate pushes a fix in the meantime, and the next `git status` says:"
---

# How to use Claude Code when "Your branch and 'origin/main' have diverged": choose merge, rebase or reset without losing anyone's work

*By Daniel Okafor, NBT*

You leave the agent working on `main`, a teammate pushes a fix in the meantime, and the next `git status` says:

```
On branch main
Your branch and 'origin/main' have diverged,
and have 3 and 2 different commits each, respectively.
  (use "git pull" if you want to integrate the remote branch with yours)
```

Then `git pull` either stops with "fatal: Need to specify how to reconcile divergent branches" or quietly makes a merge commit, and `git push` is rejected. None of this is broken. Both sides added commits since they last agreed, and Git wants you to decide how to combine them. This guide shows how to look before you choose, which option fits which situation, and how to set up the agent so it happens less.

## Step 1: see what each side has

Get the latest state from the remote first, without changing your files:

```bash
git fetch origin
```

Then list the commits only you have, and the ones only the remote has:

```bash
git log --oneline origin/main..main     # yours, not on the remote
git log --oneline main..origin/main     # theirs, not on your branch
```

And check which files both sides touched, because that's where conflicts will be:

```bash
git diff --stat main...origin/main
git diff --stat origin/main...main
```

Now you know: three of your commits (maybe the agent's), two of theirs, and whether they overlap.

## Step 2: decide which situation you're in

There are four common cases:

1. **Your commits are good and not pushed anywhere.** Rebase them on top of the remote. History stays a straight line.
2. **Your commits are good, but other people already have them** (you pushed them to another branch, or someone pulled from you). Merge, so nobody's history is rewritten.
3. **Your local commits are junk** (an experiment the agent made that you don't want). Reset to the remote and drop them.
4. **The remote was force-pushed** by someone else, and their commits replace earlier ones you also have. Talk to them first; don't guess.

Case 1 is the most common for agent work on a local branch.

## Step 3a: rebase your commits on top

```bash
git rebase origin/main
```

Git replays your three commits one by one on top of the remote's two. If a commit conflicts, Git stops and shows the files:

```bash
git status                  # lists files with conflicts
# edit the files, keep the right lines, remove the <<<<<<< markers
git add path/to/file
git rebase --continue
```

If it gets messy, `git rebase --abort` returns you exactly to where you started. After a clean rebase, run the tests, because code that merged without conflicts can still break when two changes meet. Then push normally:

```bash
npm test
git push
```

No force push is needed: your branch now contains everything the remote has, plus your commits on top.

## Step 3b: merge instead

```bash
git merge origin/main
```

This makes one merge commit that joins both lines. Conflicts are resolved once, in that commit, rather than commit by commit. It's the safer choice when your commits are already shared, and it's what `git pull` does by default on older Git setups.

## Step 3c: drop your local commits

Only when you're sure you don't want them. Save a pointer first, so they're recoverable:

```bash
git branch backup-before-reset
git reset --hard origin/main
```

`reset --hard` also throws away uncommitted changes in your working folder, so run `git status` first and stash or commit anything you want to keep. The backup branch keeps the dropped commits; delete it once you're sure.

## Step 4: set a default for pull

The "Need to specify how to reconcile divergent branches" message appears because Git doesn't want to choose for you. Pick a default once:

```bash
git config --global pull.ff only      # stop and ask whenever branches diverge
# or
git config --global pull.rebase true  # always rebase local commits on pull
```

`pull.ff only` is the cautious choice: `git pull` succeeds only when it can simply move your branch forward, and otherwise stops so you can look (step 1) and decide (step 2).

Disclosure: we make Ninja Builder, whose Git window has a ▾ next to Pull to pick Fetch All, fast-forward if possible, fast-forward only (the default, which changes nothing when both sides have new commits) or rebase (which changes nothing and suggests the merge option if it hits a conflict); choosing between them is still the decision in step 2.

## Step 5: keep the agent off a shared main

Divergence happens most when the agent commits on the same branch other people push to. A short branch per task avoids most of it:

```bash
git switch -c fix/login-redirect
# agent works and commits here
git fetch origin
git rebase origin/main
git push -u origin fix/login-redirect
```

Then merge through a pull request. The branch only lives for the length of one task, so it rarely drifts far.

## Step 6: write the rules down

Put this in `CLAUDE.md` so the agent handles it the same way every time:

```markdown
## Git
- Work on a branch per task, never directly on main.
- Before pushing: git fetch origin, then git rebase origin/main, then run the tests.
- If a rebase hits conflicts in files you didn't change in this task, stop and ask.
- Never run git push --force on main. On a task branch, use --force-with-lease only after a rebase.
- Never run git reset --hard without making a backup branch first.
```

The guide on [how to use Claude Code alongside teammates' pushes](https://www.ninjabuilder.app/blog/what-is-claude-code) covers more of how the agent works with an existing repository.

## Quick decision table

| Your commits | Pushed anywhere? | Do this |
|---|---|---|
| Wanted | No | `git rebase origin/main`, test, push |
| Wanted | Yes | `git merge origin/main`, test, push |
| Unwanted | No | backup branch, then `git reset --hard origin/main` |
| Remote was force-pushed | Either | ask whoever pushed before doing anything |

## Summary

"Diverged" means both sides moved. Fetch, look at both lists of commits, decide whether yours should be replayed, merged or dropped, and test after combining. Set `pull.ff only` so Git always stops to ask, and give the agent its own branch per task so it doesn't collide with teammates in the first place.
