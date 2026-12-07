---
layout: default
title: "How to use Claude Code when your commits show the wrong name or email: fix the Git identity, the old commits and the missing GitHub avatar"
description: "You push a few commits made with Claude Code and look at them on GitHub. Instead of your avatar, there's a grey placeholder. Or the author is 'root', or yo"
---

# How to use Claude Code when your commits show the wrong name or email: fix the Git identity, the old commits and the missing GitHub avatar

*By Daniel Okafor, NBT*

You push a few commits made with Claude Code and look at them on GitHub. Instead of your avatar, there's a grey placeholder. Or the author is "root", or your work email on a personal project, or something like `you@MacBook-Pro.local`. On a fresh machine, the commit may have failed entirely with:

```
Author identity unknown

*** Please tell me who you are.
```

Claude Code commits with whatever Git identity your machine is set up with. It doesn't have one of its own. So fixing this is about Git, and it's worth doing before the history gets long. Here are the steps.

## Step 1: See what Git thinks your name is

In the project folder:

```bash
git config user.name
git config user.email
git config --show-origin --get-all user.email
```

The last command shows every place an email is set and which file it comes from: the system file, your global `~/.gitconfig`, or the repository's own `.git/config`. The one set closest to the repository wins.

Then look at what was actually recorded:

```bash
git log -5 --format='%h %an <%ae> | committer: %cn <%ce>'
```

Git stores two people per commit: the author (who wrote the change) and the committer (who made the commit). GitHub links the avatar using the email.

## Step 2: Set the right identity, in the right place

For one identity on the whole machine:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

For a project that needs a different one (work vs personal), set it only in that repository:

```bash
git config user.name "Your Name"
git config user.email "you@company.com"
```

If you have many work repositories in one folder, a conditional include in `~/.gitconfig` saves doing it each time:

```
[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work
```

with the work email inside `~/.gitconfig-work`.

## Step 3: Make GitHub recognise the email

The grey avatar means GitHub doesn't connect the commit email to any account. Either:

- Add that email to your GitHub account (Settings › Emails) and verify it, or
- Use your GitHub no-reply address, shown on the same page. It looks like `12345678+username@users.noreply.github.com`.

If you've turned on "Block command line pushes that expose my email", pushes with your private email are rejected, and the no-reply address is the way to go.

## Step 4: Fix the commits you haven't pushed yet

If only the last commit is wrong:

```bash
git commit --amend --reset-author --no-edit
```

`--reset-author` takes the identity from your now-correct config. For several unpushed commits, rebase and reset each one:

```bash
git rebase -r <last-good-commit> --exec "git commit --amend --no-edit --reset-author"
```

This rewrites those commits, which is fine while they exist only on your machine.

## Step 5: Decide about commits already pushed

Rewriting pushed history changes every commit's ID and forces everyone else to re-sync. For a solo project or a branch only you use, it can be worth it; for a shared main branch, usually not.

If you do rewrite, `git filter-repo` with a mailmap is the cleanest tool. Back up first, then force-push with `--force-with-lease`.

Often the better choice is to leave history alone and add a `.mailmap` file at the root of the repository:

```
Your Name <you@example.com> <you@MacBook-Pro.local>
Your Name <you@example.com> root <root@localhost>
```

`git log`, `git shortlog` and blame then show the right name. GitHub's own avatar matching still uses the email in the commit, so adding the old email to your account (Step 3) is what fixes the avatar for past commits, if it's an address you can verify.

## Step 6: Watch for identities in containers and CI

Commits made inside a dev container, a Docker image, or a CI job use that environment's Git config, which is often empty or set to `root`. If Claude Code runs there, set the identity in the container's setup script or pass `GIT_AUTHOR_NAME`, `GIT_AUTHOR_EMAIL`, `GIT_COMMITTER_NAME` and `GIT_COMMITTER_EMAIL` as environment variables.

## Step 7: Tell the agent the rules

Add a few lines to `CLAUDE.md` so it doesn't "fix" the problem in a way you don't want:

```
Git identity:
- Never change git config user.name or user.email.
- Never use --author on commits.
- If git reports "Author identity unknown", stop and tell me.
- Don't rewrite pushed commits.
```

Without this, an agent that hits "Author identity unknown" may set a made-up identity in the repository just to get the commit through. More on setting it up in a real project is in this guide on [how to use Claude Code with the right Git identity](https://www.ninjabuilder.app/blog/what-is-claude-code) and other repository habits.

## Step 8: Multiple GitHub accounts

If you have a personal and a work GitHub account on one machine, the identity in commits and the login used to push are two separate things. You can push with your work login and still commit with your personal email, or the other way round. Check both: `git config user.email` for the commit, and the credential helper or SSH key for the push.

Disclosure: we make Ninja Builder, whose built-in Git window lets you pick which GitHub login to use for a repository and then commits as that account's name and email (or its no-reply address when the email is private), shown as "Commits as …" at the top of the account menu; it changes the identity for new commits only, so already-pushed commits still need Step 5.

## Checklist

- `git config --show-origin --get-all user.email` to see where the email comes from.
- Global for one identity; per-repository or `includeIf` for several.
- Add the email to GitHub, or use the no-reply address.
- Amend or rebase unpushed commits with `--reset-author`.
- Prefer `.mailmap` over rewriting shared history.
- Set identities in containers and CI.
- Write the rules into `CLAUDE.md`.
