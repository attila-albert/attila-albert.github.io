---
layout: default
title: "Your AI code editor shows TypeScript errors that `tsc` doesn't (or the other way round): line up versions, tsconfigs and the agent's check"
description: "The agent finishes a change and reports 'type check passes'. You open the file and the editor is full of red squiggles. Or the opposite: the editor is clea"
---

# Your AI code editor shows TypeScript errors that `tsc` doesn't (or the other way round): line up versions, tsconfigs and the agent's check

*By Priya Raman, NBT*

The agent finishes a change and reports "type check passes". You open the file and the editor is full of red squiggles. Or the opposite: the editor is clean, the agent says it's clean, and CI fails with twenty type errors.

Both happen because "TypeScript" in your editor and "TypeScript" on the command line can be two different things: a different compiler version, a different config file, or a different set of files. Until they agree, the agent's "it passes" means very little.

This guide gives you a fixed order of checks.

## Step 1: find out what each side is actually running

On the command line, check the project's compiler version:

```bash
npx tsc -v
```

`npx tsc` uses the TypeScript installed in the project's `node_modules`. If that's missing, it may fetch or find a different one, so make sure `typescript` is in `devDependencies`.

In the editor, find the version it uses. In VS Code and editors built on it, open a `.ts` file and run the command **TypeScript: Select TypeScript Version** from the command palette. It shows whether the editor is using its own bundled version or the workspace version, and which numbers each one is.

If they differ by a major or minor version, that alone can explain it: newer versions add checks, change how some types are inferred, and support settings older ones reject.

## Step 2: make the editor use the project's version

Pick **Use Workspace Version** in that menu. To make it stick for everyone who opens the project, add this to `.vscode/settings.json`:

```json
{
  "typescript.tsdk": "node_modules/typescript/lib",
  "typescript.enablePromptUseWorkspaceTsdk": true
}
```

The second line makes the editor offer the workspace version when someone opens the folder, so the choice isn't silently skipped. Other editors have their own setting for the TypeScript path; the idea is the same.

## Step 3: check which tsconfig the file belongs to

The editor decides which `tsconfig.json` applies to a file by looking upward from it and checking whether the file is included. If no config includes the file, the editor still checks it, but with default settings. Defaults are less strict in some ways and stricter in others, so you get different errors.

In VS Code, run **TypeScript: Go to Project Configuration** with the file open. It opens the config that file belongs to, or tells you there isn't one.

Common surprises:

- A test or script folder isn't in `include`, so the editor uses defaults and `tsc` ignores the file entirely.
- The project has `tsconfig.app.json` and `tsconfig.node.json` referenced from a root `tsconfig.json`. The editor follows the references; a plain `tsc` run may not.

## Step 4: watch out for a root config that checks nothing

Many current templates (Vite's React template is a well-known example) ship a root `tsconfig.json` like this:

```json
{
  "files": [],
  "references": [
    { "path": "./tsconfig.app.json" },
    { "path": "./tsconfig.node.json" }
  ]
}
```

`"files": []` means the root config itself contains no files. If the agent runs `npx tsc --noEmit` at the root, it checks nothing and reports success. The editor, meanwhile, checks your files using `tsconfig.app.json`, and shows real errors.

The fix is to run the same thing the template's build runs, usually build mode:

```bash
npx tsc -b
```

or check one config directly:

```bash
npx tsc --noEmit -p tsconfig.app.json
```

Look at the `build` or `typecheck` script in `package.json` and use exactly that.

## Step 5: restart the language server when it's stale

Editors keep a TypeScript server running in the background. After installing packages, changing `tsconfig.json`, switching branches, or the agent rewriting many files at once, it can hold on to old information: errors for code that's gone, "cannot find module" for a package you just installed.

Run **TypeScript: Restart TS Server** before you trust (or distrust) the red squiggles. If the errors vanish, nothing was wrong with the code.

## Step 6: check types and packages the editor can't see

In monorepos and workspaces, a package's `@types` may be installed in one folder while the editor or `tsc` resolves from another. Symptoms: `Cannot find name 'describe'` in tests, `Cannot find module 'react'` in one package only.

Check:

```bash
npm ls typescript @types/node
```

Every package that uses TypeScript should resolve the same version, and test types (`@types/jest`, `vitest/globals`) should be listed in the `types` array of the config that covers the test files.

Also look for `skipLibCheck`. If CI has it and your local config doesn't (or the reverse), errors from inside `node_modules` appear on one side only.

## Step 7: give the agent one check command

The agent's "type check passes" is only useful if it ran the same check as CI. Add a script:

```json
{
  "scripts": {
    "typecheck": "tsc -b"
  }
}
```

and a rule in the project instructions:

```
TypeScript:
- After editing .ts/.tsx files, run npm run typecheck and
  report the result. Never run tsc at the root without -b or -p.
- Don't add @ts-ignore, @ts-expect-error or "any" to make
  errors go away; fix the type or ask.
- If editor errors and typecheck disagree, say so; don't
  guess which one is right.
```

The second rule matters. When an agent can't make errors go away, it sometimes silences them; that keeps the check green while making it meaningless.

If you're choosing tools around this workflow, it's worth looking at how each editor handles the workspace TypeScript version and the agent's checks; here's a piece [comparing AI code editor options](https://www.ninjabuilder.app/blog/cursor-alternatives) for real projects.

## Checklist

1. `npx tsc -v` vs the editor's version: same?
2. Editor set to the workspace version, saved in `.vscode/settings.json`.
3. **Go to Project Configuration**: is the file covered by a config?
4. Root config with `"files": []`? Use `tsc -b` or `-p`.
5. Restart the TS server after big changes.
6. One `typecheck` script, used by you, the agent and CI.

When the editor, the agent and CI run the same compiler on the same files with the same config, they agree. Every disagreement is one of the steps above.
