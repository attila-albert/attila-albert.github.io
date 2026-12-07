---
layout: default
title: "How to use Claude Code with git stash: get back changes that 'disappeared' and stop the agent hiding work"
description: "You leave an agent to try something, come back, and your half-finished edits are gone. The working folder is clean. Scrolling up, you see a line like `git "
---

# How to use Claude Code with git stash: get back changes that "disappeared" and stop the agent hiding work

*By Daniel Okafor, NBT*

You leave an agent to try something, come back, and your half-finished edits are gone. The working folder is clean. Scrolling up, you see a line like `git stash` in the agent's commands: it wanted a clean tree to test on the original code, or to switch branches, and never brought your changes back. Or it ran `git stash pop`, hit a conflict, and stopped.

The changes are almost always still there. Here is how to find them, bring them back safely, and set rules so stashing stops being a surprise when you use Claude Code day to day.

## Step 1: don't panic-run more commands

Before anything else, avoid commands that throw work away: `git checkout -- .`, `git reset --hard`, `git clean -fd`, `git stash clear`. Then look:

```bash
git status
git stash list
```

`git stash list` shows entries like:

```
stash@{0}: WIP on main: 4c1d2e0 Add pricing table
stash@{1}: On feature/search: before trying new parser
```

The newest is `stash@{0}`. The message tells you which branch it was made on and the last commit at the time. A message starting with "WIP on" means it was made without a description, which is typical of an agent.

## Step 2: look inside before applying

See which files a stash holds, then the actual changes:

```bash
git stash show stash@{0}
git stash show -p stash@{0}
```

One catch: by default `git stash` doesn't include new, untracked files, and older Git versions don't show them in `stash show` even when they were stashed with `-u`. If you're missing a new file, check whether the stash has a third parent holding untracked files:

```bash
git show --stat stash@{0}^3
```

If that command errors, the stash has no untracked part: the new files were either never stashed (and are still in the folder, or were deleted by something else) or are somewhere else.

## Step 3: apply, don't pop, the first time

`git stash pop` applies the changes and removes the stash. `git stash apply` applies them and keeps the stash. When you're recovering, use apply:

```bash
git switch main          # the branch named in the stash message, if different
git stash apply stash@{0}
```

Check the result with `git status` and `git diff`. When you're happy, delete the entry:

```bash
git stash drop stash@{0}
```

If you prefer to keep the recovered work separate, turn the stash into a branch instead. It checks out the commit the stash was made on and applies it there, which avoids conflicts with newer work:

```bash
git stash branch recover-wip stash@{0}
```

## Step 4: when apply or pop hits a conflict

If Git reports a conflict, the stash is **not** removed, even with pop. Your files now contain conflict markers. Resolve them like any merge conflict: edit the files, then `git add` them. Note that after a stash conflict, the resolved files end up staged; `git restore --staged .` unstages them if you want a normal working state. Only then drop the stash.

If it gets messy, you can undo the attempt: `git restore .` on the conflicted files (careful, this discards uncommitted edits in those files) and try `git stash branch` instead.

## Step 5: rescue a dropped stash

If a stash was dropped or cleared, its commit usually still exists for a while, unreferenced. Find it:

```bash
git fsck --unreachable | grep commit | cut -d" " -f3 | \
  xargs git log --no-walk --oneline --grep="WIP on" --grep="On "
```

Look for the stash message, check one with `git show <sha>`, and apply it:

```bash
git stash apply <sha>
```

This works until Git's garbage collection removes unreachable objects, so do it soon.

## Step 6: give the agent better options than stash

Agents usually stash for one of three reasons. Each has a safer alternative:

- **"I need to compare with the original code."** Use `git diff`, `git show HEAD:path/to/file`, or a second working folder with `git worktree add ../compare HEAD`. Nothing in your folder moves.
- **"I need to switch branches."** Commit the work in progress on the current branch (`git commit -m "wip: ..."`) and amend it later, or use a worktree.
- **"I need a clean tree to run something."** Same as above: a worktree gives a clean tree without touching yours.

## Step 7: write the rules down

Put this in `CLAUDE.md`:

```
Git stash rules:
- Don't run git stash, stash pop, stash drop or stash clear unless I ask.
- To compare with committed code use git diff / git show HEAD:<file>,
  or git worktree add ../compare HEAD.
- If you must stash, use: git stash push -u -m "agent: <reason>"
  then tell me the stash name, and restore it with git stash apply
  before you finish. Never leave a stash behind without saying so.
```

The `-u` keeps new files with the stash, and the message makes it obvious later who made it and why. For more habits like this, see [how to use Claude Code, from setup to daily habits](https://www.ninjabuilder.app/blog/what-is-claude-code).

Disclosure: we make Ninja Builder, whose Git window has Stash and Pop buttons (Stash sets aside all uncommitted changes, new files too) and a STASHES list showing each stash's message, branch and age, with Apply to bring one back while keeping it; a stash that doesn't apply cleanly is kept rather than lost, which suits the apply-first habit above.

## Checklist

1. Stop; don't run reset, clean or stash clear.
2. `git stash list`, then `git stash show -p` to find your work.
3. Check `stash@{n}^3` for untracked files.
4. `git stash apply` (or `git stash branch`), check, then drop.
5. On conflict, the stash is kept: resolve, unstage, drop.
6. Dropped stash: `git fsck --unreachable`, then apply by hash.
7. Give the agent diff, show and worktree, and write stash rules into `CLAUDE.md`.

With the rules in place, a stash becomes something you asked for, labelled, and brought back on purpose.
