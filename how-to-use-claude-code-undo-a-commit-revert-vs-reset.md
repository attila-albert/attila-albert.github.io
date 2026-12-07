---
layout: default
title: "How to use Claude Code when the agent committed something you don't want: git revert, reset or amend, and which one is safe"
description: "You asked Claude Code to make a change and commit it. It did, and now you've looked closer and don't want it: the wrong approach, a file that shouldn't be "
---

# How to use Claude Code when the agent committed something you don't want: git revert, reset or amend, and which one is safe

*By Daniel Okafor, NBT*

You asked Claude Code to make a change and commit it. It did, and now you've looked closer and don't want it: the wrong approach, a file that shouldn't be there, or a commit that bundles three unrelated things. Maybe it was pushed already. Maybe there are commits on top of it.

Git has several ways to take a commit back, and they're not interchangeable. Pick the wrong one and you can lose work or break the branch for everyone else who pulled it. This guide gives you a short decision path, the commands for each case, and the rules to give the agent so it picks the safe one.

## Step 1: Look before you undo

Get a clear picture first. These commands only read:

```bash
git status
git log --oneline --graph -10
git show --stat HEAD
git status -sb   # the first line shows if you're ahead of or behind the remote
```

Answer three questions:

1. **Which commit** do you want gone? Note its short hash from the log.
2. **Has it been pushed?** If `git status -sb` says `ahead 1` and that's the commit, it hasn't. `git branch -r --contains <hash>` lists remote branches that already have it.
3. **Do you want the changes gone, or just the commit?** Sometimes you want to keep the edits and redo the commit properly.

Also check that the working tree is clean. If you have uncommitted changes, commit or stash them before any reset, so a mistake can't wipe them.

## Step 2: Already pushed, or not the latest commit? Use revert

`git revert` makes a **new** commit that does the opposite of the old one. History stays as it was, plus one commit:

```bash
git revert <hash>
```

Git opens an editor for the message; the default "Revert ..." is fine, or add the reason. Then push as normal.

This is the safe choice whenever:

- the commit is already on the remote;
- other people (or other agent sessions, or CI) might have pulled it;
- there are later commits you want to keep.

Reverting a merge commit needs one more piece, which parent to keep: `git revert -m 1 <merge-hash>` keeps the branch you merged into. Ask the agent to explain the result before pushing, because reverting a merge has side effects if you later merge the same branch again.

If revert stops with a conflict, later commits touched the same lines. Fix the files, `git add` them, then `git revert --continue`. `git revert --abort` puts everything back.

## Step 3: Latest commit, not pushed, keep the edits? Reset soft

If you only want to redo the commit, for example to split it or fix the message:

```bash
git reset --soft HEAD~1
```

The commit disappears, and all its changes stay staged, exactly as they were. Now you can unstage some (`git restore --staged <file>`), commit them in two parts, or commit again with a better message.

To just change the message or add a forgotten file to the latest unpushed commit, `git commit --amend` is shorter:

```bash
git add forgotten-file.js
git commit --amend
```

## Step 4: Latest commit, not pushed, throw it away? Reset hard, carefully

```bash
git reset --hard HEAD~1
```

This removes the commit **and** its changes from your files. It also discards any uncommitted changes in tracked files, which is why Step 1 said to commit or stash first.

If you do it by mistake, the commit is still recoverable for a while:

```bash
git reflog
git reset --hard <hash-from-reflog>
```

Uncommitted edits that `--hard` discarded are not in the reflog. That's the real risk of this command.

## Step 5: Already pushed and you must rewrite? Stop and decide

Rewriting a pushed branch (reset, then force-push) is sometimes right: a password got committed to your own feature branch, nobody else uses it, and you'll rotate the password anyway. Even then:

- use `git push --force-with-lease`, which refuses if someone else pushed in the meantime;
- never do it on a shared main branch without agreement;
- remember the old commit is still on any clone and may be cached by the host.

For anything shared, revert is almost always the answer.

## Step 6: Undo only part of a commit

Sometimes the commit is mostly fine and one file is wrong. Bring that file back to how it was before the commit, then commit the fix:

```bash
git restore --source=<hash>~1 -- path/to/file.js
git commit -m "Restore file.js to its state before <hash>"
```

This leaves history alone and touches only that path.

## Step 7: Give Claude Code rules for undoing

Put this in the project's CLAUDE.md so the agent follows the same path you would:

> To undo a commit: if it's pushed or not the latest, use `git revert <hash>`. If it's the latest and unpushed, use `git reset --soft HEAD~1` and show me the staged changes. Never run `git reset --hard`, `git push --force` or `git push --force-with-lease` without asking me first and showing what would be lost. Before any undo, show `git status -sb` and `git log --oneline -5`.

It helps to also allow only safe Git commands without a prompt in your permission settings, so a reset or force-push always stops for your approval.

Disclosure: we make Ninja Builder, whose per-reply Review has an Undo for each file a reply changed; when that change is already committed, it warns first that undoing will leave a change reversing that commit rather than removing it, which is the same distinction as revert versus reset above.

For more on working with the agent day to day, see [how to use Claude Code without losing track of your commits](https://www.ninjabuilder.app/blog/what-is-claude-code).

## Quick checklist

1. Read first: status, log, `show --stat`, ahead/behind.
2. Pushed or buried: `git revert <hash>`.
3. Latest and unpushed, keep edits: `reset --soft HEAD~1` or `--amend`.
4. Latest and unpushed, discard: `reset --hard HEAD~1`, after stashing; reflog if needed.
5. Rewriting shared history: avoid; `--force-with-lease` only on your own branch.
6. One bad file: `git restore --source=<hash>~1`.
7. Write the rules into CLAUDE.md and require approval for destructive commands.
