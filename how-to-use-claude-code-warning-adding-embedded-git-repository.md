---
layout: default
title: "How to use Claude Code when it scaffolds an app inside your repo: fix 'warning: adding embedded git repository' and the empty grey folder on GitHub"
description: "You ask Claude Code to add a frontend to your project. It runs a scaffolding command (`create-next-app`, a framework CLI, a template clone) into a `web/` f"
---

# How to use Claude Code when it scaffolds an app inside your repo: fix "warning: adding embedded git repository" and the empty grey folder on GitHub

*By Daniel Okafor, NBT*

You ask Claude Code to add a frontend to your project. It runs a scaffolding command (`create-next-app`, a framework CLI, a template clone) into a `web/` folder, then commits. Somewhere in the output there's a line that's easy to miss:

```
warning: adding embedded git repository: web
hint: You've added another git repository inside your current repository.
hint: Clones of the outer repository will not contain the contents of
hint: the embedded repository and will not know how to obtain it.
```

Everything looks fine on your machine. Then you push, open GitHub, and `web` is a grey folder icon you can't click into. A teammate clones the repo and gets an empty `web/` folder. Your deploy fails with "no package.json found".

This guide explains what happened and how to fix it without losing any work.

## What happened

Many scaffolding tools run `git init` in the folder they create, and some make a first commit there too. Now `web/` has its own `.git` folder: it's a separate repository inside yours.

When the outer repository runs `git add web`, Git doesn't add the files. It records a single pointer: "here is another repository, at commit abc123". That pointer is called a gitlink. Without a `.gitmodules` file it isn't even a proper submodule, so nobody who clones the outer repo can get the files.

## Step 1: confirm it

Two checks. First, look for nested `.git` folders:

```bash
find . -mindepth 2 -name .git -not -path "./node_modules/*"
```

Second, ask Git how it stored the folder:

```bash
git ls-files -s web
```

A normal folder lists many files with mode `100644`. An embedded repository shows one line with mode `160000`:

```
160000 3f2a9c1e... 0	web
```

Mode `160000` means "pointer to another repository". `git status` may also show `modified: web (new commits)` when you change files inside it, which is another giveaway.

## Step 2: check whether the inner repository has anything you need

Before deleting anything, look at the inner history:

```bash
git -C web log --oneline | head
git -C web status
```

Usually it's one "Initial commit from Create Next App" and nothing else, and you can throw it away. If the agent made several commits inside `web/` (it sometimes does, because commands run there act on the inner repo), decide whether that history matters. In most cases the files matter and the commit messages don't.

Also check for uncommitted work inside: `git -C web status` should be clean, or you should know what's there. The next steps keep files on disk, but it's good to know.

## Step 3: turn it into a normal folder

Remove the pointer from the outer index, delete the inner `.git`, and add the files properly:

```bash
git rm --cached web
rm -rf web/.git
git add web
git status
```

Note: `git rm --cached web` with no trailing slash. With `--cached` it only removes the entry from Git's index; your files stay on disk.

`git status` should now list the real files under `web/`. Check that `node_modules`, `.next`, `dist` and `.env` files aren't among them. The inner repo had its own `.gitignore`; now that file sits in `web/` and still applies, but check before committing anyway.

Then commit:

```bash
git commit -m "Track web/ as a normal folder instead of an embedded repo"
```

Push, and refresh GitHub: `web` should be a normal folder you can open.

## Step 4: if you wanted the history after all

If the inner repository had real work in it, you can bring its commits along instead of deleting them. The usual tool is `git subtree add` from a local path, or fetching the inner repo as a remote and merging it into a subfolder. Both take more care than step 3. For a fresh scaffold, it isn't worth it.

## Step 5: if you actually wanted a submodule

Sometimes a separate repository is the right design: a shared library several projects use, or a theme you pull updates from. In that case make it a real submodule so clones can fetch it:

```bash
git rm --cached web
git submodule add <url-of-the-web-repo> web
git commit -m "Add web as a submodule"
```

That writes a `.gitmodules` file. People cloning then need `git clone --recurse-submodules`, or `git submodule update --init` afterwards. Only choose this if you'll maintain the inner repo separately; for a single app it adds work without benefit.

## Step 6: stop it happening again

Most scaffolding tools have a way to skip `git init`. Some have a flag for it (Create Next App, for example, has an option to disable Git initialisation); others skip it automatically when they detect they're inside an existing repository. Check the tool's help text, or just delete the inner `.git` right after scaffolding.

Then add a rule for the agent in `CLAUDE.md`:

```
Git:
- This is a single repository. Never create a nested repo.
- After any scaffolding command, run:
    find . -mindepth 2 -name .git -not -path "./node_modules/*"
  and delete any .git it finds before staging.
- Before committing a new folder, run git ls-files -s <folder>;
  mode 160000 means an embedded repo: stop and tell me.
```

And look at what's about to be committed before you commit it. Disclosure: we make Ninja Builder, whose Git window lists the changed files with their diffs and lets you stage only the ones you want before clicking Commit, which is a good moment to notice a whole new folder arriving; the `git ls-files -s` check above is what tells you whether that folder is an embedded repository.

There's more on giving the agent rules like these in this guide on [how to use Claude Code in an existing repository](https://www.ninjabuilder.app/blog/what-is-claude-code).

## Quick reference

| You see | It means | Do |
|---|---|---|
| `warning: adding embedded git repository` | the folder has its own `.git` | steps 1-3 |
| grey, unclickable folder on GitHub | a gitlink without a submodule | steps 1-3 |
| `160000` in `git ls-files -s` | pointer to another repo | `git rm --cached`, remove inner `.git`, re-add |
| empty folder after cloning | same | same |

The whole fix is four commands. The trick is noticing the warning in the first place, and the `find` check in the agent's rules does that for you.
