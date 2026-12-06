---
layout: default
title: "Your AI code editor added it to .gitignore, and Git still tracks it: fix ignore rules step by step"
description: "You ask your AI code editor to 'stop committing the .env file and the build folder'. It adds two lines to `.gitignore`. You make a change, run `git status`"
---

# Your AI code editor added it to .gitignore, and Git still tracks it: fix ignore rules step by step

*By Tomás Herrera, NBT*

You ask your AI code editor to "stop committing the .env file and the build folder". It adds two lines to `.gitignore`. You make a change, run `git status`, and there they are again: `modified: .env`, `modified: dist/app.js`. The editor tries again, adds `/dist/` and `**/.env`, and nothing changes.

The rules are probably fine. Git's ignore file has one property that trips up people and AI tools alike: it only applies to files Git isn't tracking yet. Once a file has been committed, `.gitignore` does nothing for it. This guide covers how to tell which rule applies, how to untrack files the right way, and the pattern details that cause most of the remaining confusion.

## Step 1: Ask Git which rule matches, if any

Don't guess from the file. Git can tell you exactly which line in which ignore file matches a path:

```bash
git check-ignore -v .env
git check-ignore -v dist/app.js
```

If a rule matches, you see the file, line number and pattern:

```
.gitignore:3:.env	.env
```

If nothing prints, no rule matches and the pattern needs fixing (Step 4). There's one more case: `check-ignore` by default also doesn't report tracked files. Add `--no-index` to test the rules regardless of tracking:

```bash
git check-ignore -v --no-index .env
```

If that prints a rule but plain `git status` still lists the file, the file is tracked. That's Step 2.

## Step 2: Confirm the file is tracked

```bash
git ls-files --error-unmatch .env
```

If it prints the path, Git tracks the file, and `.gitignore` will never hide changes to it. To see every tracked file that your ignore rules would otherwise exclude:

```bash
git ls-files --cached --ignored --exclude-standard
```

This list is usually the real to-do list: build output, logs, editor settings and local config that were committed before the ignore rules existed.

## Step 3: Untrack without deleting your copy

Remove the files from the index (Git's record of what's tracked) but keep them on disk:

```bash
git rm --cached .env
git rm -r --cached dist/
git commit -m "Stop tracking .env and build output"
```

`--cached` is the important part. Without it, `git rm` deletes the files from your working folder too. Be explicit with an AI editor here: ask for `git rm --cached` by name, and check the command before it runs.

Two things to know:

- When teammates pull this commit, Git removes those files from their working folders, because from Git's point of view they were deleted. For a `.env`, make sure people have a copy (or a `.env.example` to start from) before they pull.
- The files remain in history. If `.env` ever held real secrets, untracking doesn't make them safe. Rotate those keys, and only then think about rewriting history.

## Step 4: Fix the patterns that don't match

If `check-ignore` showed no rule, the pattern itself is wrong. The common mistakes:

- **Leading slash.** `/dist` matches only `dist` at the repo root. `dist/` matches a folder named `dist` anywhere.
- **Trailing slash.** `logs/` matches only folders. A file named `logs` isn't ignored.
- **Middle slash.** A pattern with a slash in the middle, like `config/local.json`, is relative to the `.gitignore` file's own folder.
- **Negation after a folder.** If you ignore `build/`, a later `!build/keep.txt` can't bring the file back, because Git doesn't look inside an ignored folder. Ignore the contents instead: `build/*` then `!build/keep.txt`.
- **Trailing spaces.** A pattern with an invisible trailing space won't match. Your editor's "trim trailing whitespace" setting helps here.
- **Wrong file.** Rules in a `.gitignore` in a subfolder apply only below that folder.

After editing, run `git check-ignore -v --no-index <path>` again until the right line shows.

## Step 5: Put personal rules in the right place

Not every ignore rule belongs in the shared `.gitignore`. Your own editor folders and OS files can go in two other places:

- `.git/info/exclude`: rules for this clone only, never committed.
- A global ignore file, set with `git config --global core.excludesFile ~/.gitignore_global`, for things like `.DS_Store` on every repo you touch.

This keeps the project's file short and focused on things every contributor produces.

## Step 6: Know the "pretend it didn't change" flags, and why not to use them

Search results often suggest `git update-index --assume-unchanged` or `--skip-worktree` to hide changes to a tracked file. They're local-only flags with surprising behaviour on pull and checkout, and they're easy to forget about. They exist for specific cases (like a large tracked config you edit locally), not as a fix for a missing ignore. Prefer untracking plus an example file.

## Step 7: Give the editor a checklist

Add this to the project's instructions so the next "ignore this file" request goes right first time:

```markdown
## Ignoring files
- Before editing .gitignore, run `git check-ignore -v --no-index <path>`.
- If the file is tracked (`git ls-files --error-unmatch <path>`),
  untrack it with `git rm --cached` and tell me before committing.
- Never run `git rm` without `--cached` to stop tracking.
- Keep a committed `.env.example` with every variable name and no values.
```

## A short checklist

- `git check-ignore -v --no-index <path>` shows which rule matches.
- `.gitignore` never affects tracked files; check with `git ls-files`.
- Untrack with `git rm --cached`, commit, and warn teammates.
- Secrets that were committed need rotating, not just untracking.
- Fix slashes, negations under ignored folders and trailing spaces.
- Personal rules go in `.git/info/exclude` or a global ignore file.

Getting small Git details like this right is a good test when you're choosing tools. This overview of [AI code editor options worth comparing](https://www.ninjabuilder.app/blog/cursor-alternatives) covers how different editors handle your repository.
