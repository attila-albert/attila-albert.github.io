---
layout: default
title: "How to use Claude Code to review a teammate's pull request locally, without touching your own branch"
description: "Reviewing a pull request in the browser works for small changes. For anything bigger you want the code on your machine: run the tests, try the feature, fol"
---

# How to use Claude Code to review a teammate's pull request locally, without touching your own branch

*By Daniel Okafor, NBT*

Reviewing a pull request in the browser works for small changes. For anything bigger you want the code on your machine: run the tests, try the feature, follow a call into a file the diff doesn't show. The usual way is to stash your work, check out their branch, install dependencies, review, then switch back and hope nothing leaked between the two.

Claude Code can make this cleaner. It can check out a pull request into its own git worktree, a separate folder with its own branch, so your current work never moves. Then you can use it as a second reader that has already run the tests by the time you look. Here's the routine. The worktree details come from Anthropic's worktrees documentation as it read on 6 December 2026.

New to the tool? Start with our guide on [what Claude Code is and how to use it](https://www.ninjabuilder.app/blog/what-is-claude-code).

## Step 1: open the pull request in its own worktree

From your main checkout, pass the PR number to `--worktree` with a `#`. Put it in quotes, because your shell treats an unquoted `#` as the start of a comment:

```bash
claude --worktree "#1234"
```

Claude Code fetches that pull request's head commit from `origin` and creates the worktree at `.claude/worktrees/pr-1234`. On github.com it fetches `pull/1234/head`; on gitlab.com, `merge-requests/1234/head`. You can also paste the full PR URL instead of the number.

Your own branch, your uncommitted changes and your running dev server stay exactly where they were.

Two one-time things to know:

- **Trust first.** An interactive `--worktree` run needs workspace trust. If you've never run `claude` in this repository, run it once and accept the trust prompt.
- **The fetch never asks for a password.** If git or ssh would prompt for a password, a key passphrase or a new host confirmation, the fetch fails with `Failed to fetch PR/MR #1234`. Load your key into `ssh-agent` and run `git fetch` once by hand, then try again.

Add `.claude/worktrees/` to `.gitignore` too, so review checkouts never show up as untracked files in your main folder.

## Step 2: set up, and get a baseline

A worktree is a fresh checkout: no `node_modules`, no virtualenv, no `.env`. If your project needs ignored files like `.env` to run, list them in a `.worktreeinclude` file at the project root (same syntax as `.gitignore`), and Claude Code copies them into every new worktree.

Then make the first prompt about facts, not opinions:

> Install dependencies. Run the linter, the type checker and the full test suite, and report each result. Don't change any files.

You now know whether the PR is green on your machine, which isn't always the same as green in CI.

## Step 3: ask for a map before a verdict

The most useful thing an agent does in a review isn't spotting bugs. It's reading the parts of the codebase the diff doesn't show. Ask for that explicitly:

> Compare this branch with main. Summarise what the PR changes in plain language, file by file. Then list every caller of each function whose signature or behaviour changed, including callers outside the diff. Don't change any files.

This is where reviews in the browser fall short. The diff shows that `calculateTax()` now returns cents instead of euros. It doesn't show the three places that still divide by 100.

## Step 4: review against your team's rules

Give it the standard your team actually uses. If your repository has a `CLAUDE.md` or `AGENTS.md`, Claude already reads it. Add the review-specific parts in the prompt:

> Review this PR as a careful senior teammate. Check: error handling on every new external call, tests for each new branch of logic, no secrets or debug output, migrations are reversible, public API changes are documented. For each finding give the file and line, why it matters, and a severity: blocker, should-fix or nit. Don't change any files.

Ask for severities, or the one blocker hides among twenty nits.

## Step 5: check the claims yourself

Treat the findings like a colleague's first pass, not a verdict:

- For each **blocker**, open the file and read the lines yourself. Agents sometimes flag something that's handled two lines below.
- For anything about behaviour, ask for proof instead of an argument:

> Write a failing test that demonstrates the bug you described in finding 2. Put it in a scratch file and run it. Don't commit it.

A test that fails is evidence. An explanation isn't. This step also catches false alarms: if the agent can't make the test fail, the finding probably goes.

## Step 6: write the review in your own words

Ask for a draft, then edit it:

> Draft my review comment: one short paragraph summary, then the blockers and should-fix items as a list with file:line. Skip the nits. Friendly, direct tone.

Post it yourself, in your own name, after reading it. A teammate should get your judgement, helped by the agent, not a pasted wall of model output.

## Step 7: leave cleanly

Type `/exit`. Because you didn't change anything, there's nothing to keep. If you started Claude Code without naming the session, it removes the clean worktree and its branch automatically. A named session asks first, so you can keep the worktree for when the author pushes fixes.

If you did write scratch tests, Claude Code asks whether to keep or remove the worktree. Remove deletes the folder and its branch with everything in them, which is what you want for throwaway review files. One caution from the docs: gitignored files don't count as work, so anything in an ignored path inside the worktree is removed without a prompt.

When the author pushes changes, run `claude --worktree "#1234"` again. If the old worktree still exists, Claude Code opens it rather than creating a new one, and you can pick up where you left off.

## A review prompt you can save

Put this in your project as a reusable prompt or skill, so every review asks the same questions:

```markdown
Review the current branch against main. Do not modify tracked files.
1. Run lint, type check and tests; report results.
2. Summarise the change per file in plain language.
3. List callers of every changed function, inside and outside the diff.
4. Findings with file:line, reason, severity (blocker / should-fix / nit).
5. For each blocker, write and run a scratch test that proves it.
```

## Why this works

You get the tests run on your machine, the code the diff doesn't show, and proof for each serious finding, while your own work never leaves its branch. The final call stays with you.

Disclosure: we make Ninja Builder, a desktop app for Claude Code and other coding agents. Its Git window has a PULL REQUESTS section that lists the repository's open pull requests with their number, author and branches. Click one to see its description and whether its checks passed, failed or are still running, before you decide which one to review locally.
