---
layout: default
title: "How to use Claude Code to connect a local project to a new GitHub repo when Git says 'refusing to merge unrelated histories'"
description: "You built a project locally with an AI agent, committed as you went, and now you want it on GitHub. You create a new repository on github.com, tick 'Add a "
---

# How to use Claude Code to connect a local project to a new GitHub repo when Git says "refusing to merge unrelated histories"

*By Daniel Okafor, NBT*

You built a project locally with an AI agent, committed as you went, and now you want it on GitHub. You create a new repository on github.com, tick "Add a README" because it seemed polite, then run:

```bash
git remote add origin git@github.com:you/my-app.git
git push -u origin main
```

Git refuses: the remote contains work you don't have. So you pull, and get:

```
fatal: refusing to merge unrelated histories
```

Your local repository and the GitHub one each have their own first commit. They share no ancestor, so Git won't join them without being told to. This guide shows what's going on, the three clean ways out, and how to ask your agent to handle it safely.

## Step 1: Confirm what each side has

Before choosing a fix, look at both histories:

```bash
git fetch origin
git log --oneline -5 main
git log --oneline -5 origin/main
git merge-base main origin/main || echo "no common ancestor"
```

`git merge-base` prints nothing and the echo runs when the histories are unrelated. Then see what the remote actually contains:

```bash
git ls-tree -r --name-only origin/main
```

Usually it's one commit with `README.md`, maybe a `LICENSE` or a `.gitignore` from GitHub's template. That tells you which fix fits.

## Step 2: Choose a fix

**Option A: The remote only has GitHub's starter files, and you don't need them.** Replace the remote with your history:

```bash
git push --force-with-lease -u origin main
```

`--force-with-lease` only overwrites the remote if it still looks the way it did at your last fetch. If someone pushed in the meantime, it refuses instead of deleting their work. Don't use plain `--force`.

**Option B: You want to keep the remote's files.** Merge them in, telling Git the unrelated histories are expected:

```bash
git pull origin main --allow-unrelated-histories --no-rebase
```

If both sides have a `README.md` or `.gitignore`, you'll get conflicts in those files. Resolve them (usually keep yours and add the license line or ignore rules you wanted from GitHub's version), then:

```bash
git add README.md .gitignore
git commit
git push -u origin main
```

Your history now has two roots joined by one merge commit. That's normal and harmless.

**Option C: You want a straight line of history with your work on top.** Rebase your commits onto the remote's starter commit:

```bash
git rebase origin/main
```

This rewrites every local commit, which is fine because none of them have been pushed yet. With a long local history, resolving the same README conflict once is still easy; resolving a conflict in each of fifty commits isn't, so prefer Option B there.

## Step 3: Avoid it next time

The simplest prevention: when you create the GitHub repository for an existing local project, leave "Add a README", ".gitignore" and "license" unticked. GitHub then shows the commands to push an existing repository, and the first push just works.

If you use the GitHub CLI, it can create the repository and push in one step from inside your project:

```bash
gh repo create my-app --private --source=. --push
```

## Step 4: Other places you'll meet this error

The same message shows up in a few other situations, and the diagnosis from Step 1 still applies:

- **You ran `git init` again** in a folder that already had history somewhere else, or the agent re-initialised a broken repo. Check whether you have two separate repos for one project before merging them.
- **You cloned, deleted `.git`, and re-initialised** to "start fresh". Your new history has no link to the old one. Usually you want to go back to the original clone instead.
- **The wrong remote.** `git remote -v` shows a different repository than you expected, perhaps a template or someone else's fork. Fix the URL with `git remote set-url origin <url>` instead of forcing a merge.

`--allow-unrelated-histories` is the right tool only when you really mean to join two separate histories.

## Step 5: Ask your agent to do it, with guard rails

This is a good task for a coding agent as long as it can't make the destructive choice on its own. A prompt that works:

> "Connect this repo to git@github.com:you/my-app.git. First fetch and show me both logs and the list of files on origin/main. Don't force-push or use --allow-unrelated-histories until I choose an option."

Add a standing rule to `CLAUDE.md`:

```markdown
## Git
- Never force-push without asking. If needed, use --force-with-lease.
- Never use --allow-unrelated-histories without asking.
- Never delete .git or re-run git init in an existing repo.
```

Claude Code asks before running commands you haven't allowed, so you'll see the exact push command before it runs. Read it; if it says `--force`, ask why.

Disclosure: we make Ninja Builder, a desktop app that runs Claude and other coding agents. Its Git window pulls with fast-forward only by default, so when the two sides have both gained commits it says so and changes nothing, and a failed push shows one plain line with Git's own message under Details. You still pick from the options above yourself. If you're new to the agent, start with [how to use Claude Code on your first project](https://www.ninjabuilder.app/blog/what-is-claude-code).

## Quick checklist

- The error means two repos with no shared first commit.
- `git merge-base main origin/main` confirms it.
- Starter files only: `git push --force-with-lease -u origin main`.
- Keep both: `git pull --allow-unrelated-histories --no-rebase`, fix README conflicts.
- Linear history: `git rebase origin/main` for short local histories.
- Create GitHub repos empty for existing projects, or use `gh repo create --source=. --push`.
- Check `git remote -v` before joining histories.
