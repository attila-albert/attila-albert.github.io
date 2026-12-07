---
layout: default
title: "Your AI code editor left a trailing comma and npm says 'Unexpected token': fix JSON vs JSONC config files"
description: "You ask your AI code editor to add a script to `package.json` and a path to `tsconfig.json`. Both edits look fine. Then `npm run dev` fails with something "
---

# Your AI code editor left a trailing comma and npm says "Unexpected token": fix JSON vs JSONC config files

*By Priya Raman, NBT*

You ask your AI code editor to add a script to `package.json` and a path to `tsconfig.json`. Both edits look fine. Then `npm run dev` fails with something like:

```
npm ERR! code EJSONPARSE
npm ERR! JSON.parse Unexpected token } in JSON at position 412
npm ERR! JSON.parse Failed to parse JSON data.
```

Meanwhile `tsconfig.json` has comments and trailing commas all over it, and TypeScript is perfectly happy. The confusion is that these files look alike but follow different rules. Some are strict JSON. Some are "JSON with comments" (JSONC). An editor, or an AI, that treats them the same will break the strict ones. Here's how to tell them apart, find the broken line, and stop it happening.

## Step 1: Know which files are strict JSON

Strict JSON allows no comments, no trailing commas, double-quoted keys and strings only, and no `undefined` or `NaN`. These are read with a strict parser:

- `package.json` and `package-lock.json`
- `composer.json`, `manifest.json` for web apps and browser extensions
- Most API payloads, data fixtures and `.json` files your own code reads with `JSON.parse`

These are commonly read as JSONC, with comments and (often) trailing commas allowed:

- `tsconfig.json` and `jsconfig.json`
- VS Code's `settings.json`, `launch.json`, `tasks.json`, `extensions.json`
- `devcontainer.json`
- Some linters' configs, when the tool's docs say so

The file extension doesn't tell you which. The program reading it decides. When in doubt, assume strict.

## Step 2: Find the exact line

"Position 412" is a character offset, which isn't much help. Get a line number instead:

```bash
node -e "JSON.parse(require('fs').readFileSync('package.json','utf8'))"
```

Recent Node versions print the line and column in the error. If yours doesn't, `jq` gives a clear location:

```bash
jq empty package.json
# jq: error: Expected another key-value pair at line 18, column 3
```

`jq empty` parses the file and prints nothing when it's valid, which also makes it a handy check in scripts. Python works if you have it: `python3 -m json.tool package.json > /dev/null`.

## Step 3: Fix the usual suspects

Almost every broken edit is one of these:

**Trailing comma after the last item:**

```json
"scripts": {
  "dev": "vite",
  "build": "vite build",
}
```

Remove the comma after `"vite build"`. AI edits cause this when they delete the last line of an object or paste a new line above it.

**A comment:**

```json
"dependencies": {
  // added for charts
  "chart.js": "^4.4.0"
}
```

Strict JSON has no comment syntax. Move the note to the commit message or README. Some projects use a `"//"` key as a comment, which parses, but tools may warn or rewrite it.

**Single quotes or unquoted keys:**

```json
{ name: 'my-app' }
```

Use `{ "name": "my-app" }`. This happens when an assistant writes JavaScript object syntax into a `.json` file.

**Two objects glued together** after a merge or a bad paste:

```json
{ "a": 1 }
{ "b": 2 }
```

Merge them into one object.

## Step 4: Let your editor know which is which

Most editors pick JSON or JSONC by file name, and you can tell them explicitly. In VS Code-style editors, add to `.vscode/settings.json`:

```json
{
  "files.associations": {
    "tsconfig*.json": "jsonc",
    ".eslintrc.json": "jsonc"
  }
}
```

With the right language mode, the editor underlines a trailing comma in `package.json` immediately, before any tool runs. Check the language label in the status bar when you open a file; if `package.json` says "JSON with Comments", something has overridden it.

## Step 5: Add a check that catches it in seconds

A small script validates every strict JSON file in the repository and skips the JSONC ones:

```bash
#!/usr/bin/env bash
# scripts/check-json.sh
set -euo pipefail
status=0
while IFS= read -r f; do
  case "$f" in
    *tsconfig*.json|*jsconfig*.json|.vscode/*|.devcontainer/*) continue ;;
  esac
  if ! jq empty "$f" 2>/dev/null; then
    echo "Invalid JSON: $f"; jq empty "$f" || true; status=1
  fi
done < <(git ls-files '*.json')
exit $status
```

Run it before committing (as a pre-commit hook or in CI). It takes well under a second on most projects and points at the exact file and line.

For JSONC files, the tool that reads them is the best validator: `npx tsc --showConfig` fails if `tsconfig.json` can't be parsed, and prints the final merged config when it can.

## Step 6: Tell the AI the rule

Agents get this right when they're told. Add to your project instructions:

```markdown
## JSON files
- package.json and other .json data files are strict JSON:
  no comments, no trailing commas, double quotes only.
- tsconfig.json and .vscode/*.json are JSONC; comments are fine there.
- After editing any .json file, run scripts/check-json.sh.
```

The last line is what makes the difference. An AI that runs the check sees the error and fixes the comma in the same turn, instead of you finding it at the next `npm install`.

## Step 7: Prefer tools that edit JSON for you

For `package.json`, let npm make the change when it can: `npm pkg set scripts.lint="eslint ."` or `npm install chart.js` write valid JSON every time. For bigger edits, `jq` can transform a file safely:

```bash
jq '.scripts.test = "vitest run"' package.json > tmp.json && mv tmp.json package.json
```

Structured edits can't leave a stray comma behind. Different editors handle this with varying care; see [a comparison of AI code editor choices](https://www.ninjabuilder.app/blog/cursor-alternatives) if you're weighing them.

## Quick checklist

- `package.json` is strict JSON; `tsconfig.json` is JSONC.
- Get a line number with `jq empty` or a recent Node.
- Look for trailing commas, comments, single quotes and glued objects.
- Set `files.associations` so the editor flags mistakes early.
- Add a `check-json.sh` script and run it before commits.
- Prefer `npm pkg set` and `jq` for structured edits.
