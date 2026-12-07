---
layout: default
title: "Your AI code editor commits straight past the pre-commit hook: why Husky and lint-staged don't run, and how to make them"
description: "The project has Husky and lint-staged set up so every commit gets linted and formatted. Yet commits made by the agent, or by a teammate who cloned last wee"
---

# Your AI code editor commits straight past the pre-commit hook: why Husky and lint-staged don't run, and how to make them

*By Priya Raman, NBT*

The project has Husky and lint-staged set up so every commit gets linted and formatted. Yet commits made by the agent, or by a teammate who cloned last week, go through untouched: no lint output, no formatting, and the CI linter fails later. Sometimes the hook runs on your machine and nowhere else. Sometimes it never ran at all.

Git hooks are local by design. Git does not copy them from a repository when you clone it, so tools like Husky rely on an install step to switch them on. When that step is skipped, or the agent's commit skips hooks on purpose, nothing runs. This guide walks through finding which case you're in and fixing it step by step.

## Step 1: check where Git looks for hooks

Hooks run from `.git/hooks` unless `core.hooksPath` points somewhere else. Husky works by setting that path:

```bash
git config --get core.hooksPath
```

- **Prints `.husky/_`** (Husky 9) or **`.husky`** (older versions): Husky is installed for this clone. Go to step 3.
- **Prints nothing**: Git is using `.git/hooks`, which has only `.sample` files. Husky was never installed in this clone. Go to step 2.

## Step 2: make the install happen on every clone

Husky is switched on by running it once per clone. The usual way is the `prepare` script, which npm runs after `npm install`:

```json
{
  "scripts": {
    "prepare": "husky"
  },
  "devDependencies": {
    "husky": "^9.1.0",
    "lint-staged": "^15.2.0"
  }
}
```

Older Husky versions used `"prepare": "husky install"`. If your `package.json` has that with Husky 9, it prints a deprecation notice; switch to the short form.

Then run `npm install` (or `npm run prepare`) and check step 1 again. Common reasons `prepare` never ran:

- The project was installed with `npm ci --ignore-scripts` or with `ignore-scripts=true` in `.npmrc`.
- A different package manager was used that doesn't run `prepare` the same way.
- `package.json` lives in a subfolder (a monorepo or a `frontend/` folder) while `.git` is at the root. Husky needs to be told where to put hooks in that case; follow its monorepo instructions rather than guessing.

## Step 3: check the hook file itself

With Husky 9, the hook is a plain file in `.husky/`:

```bash
cat .husky/pre-commit
```

It should contain the command to run, for example:

```
npx lint-staged
```

Things that stop it running:

- **The file is missing or named wrong.** It must be exactly `pre-commit`, no extension.
- **It isn't executable** on macOS or Linux. Fix with `chmod +x .husky/pre-commit` and commit the mode change (`git update-index --chmod=+x .husky/pre-commit` if you're on Windows).
- **Windows line endings.** A hook saved with CRLF can fail with a confusing "not found" error under Git Bash. A `.gitattributes` line `.husky/* text eol=lf` keeps them LF.
- **Old Husky 4 config** in `package.json` under `"husky": { "hooks": … }`. Newer Husky ignores it entirely.

Test the hook without committing:

```bash
.husky/pre-commit
```

If that runs lint-staged, the hook works and the problem is how commits are made.

## Step 4: check lint-staged's config

lint-staged runs only on staged files that match its patterns. If the patterns don't match, it reports nothing to do and the commit passes:

```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{css,md,json}": "prettier --write"
  }
}
```

Run it directly with a staged file to see what happens:

```bash
git add src/app.ts
npx lint-staged --debug
```

A pattern like `"src/*.ts"` only matches files directly inside `src`, not subfolders. Plain `"*.ts"` matches by file name at any depth.

## Step 5: check how the agent commits

If the hook runs when you commit but not when the agent does, look at the agent's commands. The usual cause is `git commit --no-verify` (or `-n`), which skips pre-commit and commit-msg hooks. Agents sometimes add it after a hook fails once, to get past an error instead of fixing it.

Search recent shell history or your tool's command log for `--no-verify`, and check whether `HUSKY=0` is set in the agent's environment, which disables Husky:

```bash
printenv HUSKY
```

Some editors also commit through their own Git integration, which runs hooks with a shorter `PATH`. If the hook fails with `npx: command not found` only from the editor, the editor can't find Node. Starting the editor from a terminal, or using a Node version manager's shims that are on the system `PATH`, usually fixes it.

## Step 6: back the hook up in CI

A hook is a convenience, not a guarantee: anyone can skip it. Run the same checks in CI so a skipped hook can't land broken code:

```yaml
- run: npm ci
- run: npx eslint .
- run: npx prettier --check .
```

Now the hook catches problems early on machines that have it, and CI catches everything else.

## Step 7: give the agent hook rules

```markdown
## Commits
- Never use git commit --no-verify or -n, and never set HUSKY=0.
- If the pre-commit hook fails, read its output, fix the files, stage them and commit again.
- If the hook fails for a reason outside the code (missing tool, PATH), stop and tell me.
- After npm install, check that git config core.hooksPath is set.
```

When you're comparing [AI code editor options for teams that use Git hooks](https://www.ninjabuilder.app/blog/cursor-alternatives), it's worth testing exactly this: make a commit that breaks lint and see whether the tool fixes it or skips the hook.

## Quick checklist

1. `git config --get core.hooksPath` prints the Husky folder.
2. `package.json` has `"prepare": "husky"` and installs aren't run with `--ignore-scripts`.
3. `.husky/pre-commit` exists, is executable, has LF line endings and runs when called directly.
4. lint-staged patterns match the files you stage.
5. No `--no-verify` or `HUSKY=0` in how the agent commits.
6. CI runs the same checks.

Hooks that silently don't run are worse than no hooks, because everyone assumes the code was checked. Ten minutes with this list turns them back into something you can rely on.
