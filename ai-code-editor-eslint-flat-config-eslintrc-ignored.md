---
layout: default
title: "Your AI code editor mixed old and new ESLint configs: fix 'couldn't find an eslint.config.js' and rules that never run"
description: "ESLint changed its configuration format. Version 9 uses a single `eslint.config.js` (the 'flat config'); the older `.eslintrc.json`, `.eslintrc.js` and `.e"
---

# Your AI code editor mixed old and new ESLint configs: fix "couldn't find an eslint.config.js" and rules that never run

*By Priya Raman, NBT*

ESLint changed its configuration format. Version 9 uses a single `eslint.config.js` (the "flat config"); the older `.eslintrc.json`, `.eslintrc.js` and `.eslintignore` files are the legacy format. A lot of the code AI models learned from uses the old one, so an AI code editor asked to "add linting" or "add this rule" will often write an `.eslintrc` file into a project that runs ESLint 9, or paste old-style keys into a new-style file.

The symptoms:

```
ESLint couldn't find an eslint.config.(js|mjs|cjs) file.
```

or no error at all, but rules you added never fire, ignored folders get linted, or `window is not defined` shows up in every browser file. This guide walks through finding which config ESLint is really reading, converting the old pieces, and making the editor check its edits.

## Step 1: Find out which ESLint and which config

Start with facts rather than guesses:

```bash
npx eslint --version
ls -a | grep -iE "eslint"
grep -n "eslint" package.json
```

You're looking for the version and every config-like file: `eslint.config.js`, `.mjs`, `.cjs`, `.ts`, `.eslintrc.*`, `.eslintignore`, and an `eslintConfig` key inside `package.json`.

On version 9 and later, ESLint looks for the flat config by default and ignores the `.eslintrc` files. If both exist, the `.eslintrc` is dead weight that confuses people and AI tools alike.

Then ask ESLint what it actually applies to one file:

```bash
npx eslint --print-config src/main.js > /tmp/eslint-effective.json
```

If a rule you expect isn't in that output, it isn't on, whatever the config files look like.

## Step 2: Convert the old file

ESLint publishes a migration helper that reads an old config and writes a flat one:

```bash
npx @eslint/migrate-config .eslintrc.json
```

It produces an `eslint.config.mjs`. Read it, run it, and then delete the old `.eslintrc.*` and `.eslintignore` files in the same commit so there's only one source of truth.

If you prefer to write it by hand, or the helper's output looks complicated, the core pieces translate like this:

| Old (`.eslintrc`) | New (`eslint.config.js`) |
|---|---|
| `"extends": ["eslint:recommended"]` | `js.configs.recommended` from `@eslint/js` |
| `"env": { "browser": true }` | `languageOptions.globals` from the `globals` package |
| `"parserOptions"` | `languageOptions` (`ecmaVersion`, `sourceType`, `parser`) |
| `"overrides": [{ "files": [...] }]` | separate objects in the array, each with `files` |
| `.eslintignore` | an object with only `ignores` |
| `"plugins": ["react"]` | `plugins: { react: reactPlugin }`, imported |

## Step 3: Write a small, correct flat config

A typical config for a browser front end with a Node build script:

```js
// eslint.config.js
import js from "@eslint/js";
import globals from "globals";

export default [
  { ignores: ["dist/", "coverage/", "**/*.min.js"] },

  js.configs.recommended,

  {
    files: ["src/**/*.js"],
    languageOptions: {
      ecmaVersion: "latest",
      sourceType: "module",
      globals: globals.browser,
    },
    rules: {
      "no-unused-vars": ["warn", { argsIgnorePattern: "^_" }],
    },
  },

  {
    files: ["scripts/**/*.js", "*.config.js"],
    languageOptions: { globals: globals.node },
  },
];
```

Three details trip up AI-written versions most often:

- **Ignores need their own object.** An object with only `ignores` applies to everything. Put `ignores` next to `files` and rules, and it only narrows that one object.
- **Order matters.** Later objects override earlier ones for the files they match. Put shared presets first and your own rules after.
- **Plugins are imported objects**, not strings. Install the package, import it, and register it under a name.

If `package.json` doesn't have `"type": "module"`, name the file `eslint.config.mjs` or use `require` and `module.exports` in an `.cjs` file.

## Step 4: Bring along old shareable configs

Some older plugins and company presets only ship the legacy format. ESLint's `@eslint/eslintrc` package provides a compatibility helper (`FlatCompat`) that wraps them for the flat config. Ask the AI to use it only for presets that have no flat version, and to note each one in a comment so you can drop the wrapper when the package catches up.

TypeScript projects usually go through `typescript-eslint`, which has its own flat-config setup in its docs. Point the editor at those docs rather than letting it improvise the parser settings.

## Step 5: See what applies to which file

When a rule seems to be ignored, check the file is actually matched. ESLint has a config inspector that shows, file by file, which config objects match and what rules result:

```bash
npx @eslint/config-inspector
```

It opens a local page in your browser. Combined with `--print-config`, it settles almost every "why isn't this rule running" question in a minute.

## Step 6: Clean up the scripts and the editor

After the switch:

- Update `package.json` scripts. Old `--ext .js,.jsx` flags aren't how file selection works any more; the `files` patterns in the config do that job. Something like `"lint": "eslint ."` is usually enough.
- Restart the ESLint extension in your editor so it reloads the new config.
- Remove `ESLINT_USE_FLAT_CONFIG=false` if someone added it as a stopgap; it only postpones the migration.

## Step 7: Make the AI code editor check its own edits

Add a project rule so the next "add a lint rule" request doesn't bring the old format back:

> This project uses ESLint 9 flat config in `eslint.config.js`. Never create `.eslintrc.*` or `.eslintignore` files, never add an `eslintConfig` key to package.json. After editing the config, run `npx eslint --print-config src/main.js` to confirm the rule is on, then `npm run lint`, and show me the result.

Different editors handle project rules and checks differently, which is worth weighing when you pick one; there's an overview in [AI code editor choices for real projects](https://www.ninjabuilder.app/blog/cursor-alternatives).

## Quick checklist

1. `eslint --version` and list every config file.
2. `--print-config` shows what's really applied.
3. Convert with `@eslint/migrate-config`, then delete the old files.
4. Ignores in their own object; order matters; plugins imported.
5. `FlatCompat` only for presets without a flat version.
6. Config inspector for "why isn't this rule running".
7. Update scripts and editor, and write the rule for the AI.
