---
layout: default
title: "Your AI code editor wrote a .env file and the value comes out wrong: fix quotes, spaces, # and multi-line keys"
description: "The app reads its settings from `.env`. Your AI code editor added a few lines, the app starts, and something is off: the database password is rejected, the"
---

# Your AI code editor wrote a .env file and the value comes out wrong: fix quotes, spaces, # and multi-line keys

*By Priya Raman, NBT*

The app reads its settings from `.env`. Your AI code editor added a few lines, the app starts, and something is off: the database password is rejected, the API returns "invalid key", a URL ends early, or a private key fails to parse. You print the value and find quotes inside it, a missing half, or `\n` where a line break should be.

`.env` looks like a standard format, but it isn't one. Each tool that reads it (dotenv for Node, python-dotenv, Docker Compose, Node's own `--env-file`, Vite, your shell's `source`) has its own rules for quotes, comments and spaces. A line that works in one can break in another. Here's how to find which rule bit you and write lines that every reader agrees on.

## Step 1: print what the app really received

Don't trust the file; check the value after loading, with its length and visible edges:

```js
// Node, after your env loading code
const v = process.env.DB_PASSWORD ?? "";
console.log(JSON.stringify(v), v.length);
```

```python
import os
v = os.environ.get("DB_PASSWORD", "")
print(repr(v), len(v))
```

`JSON.stringify` and `repr` show quotes, spaces, `\r` and `\n` that `console.log` hides. Delete this line after; never log real secrets to shared logs.

## Step 2: find out who reads the file

Search the project for the loader:

```bash
grep -rnE "dotenv|env_file|--env-file|load_dotenv|loadEnv|source \.env" \
  --include=*.{js,ts,mjs,py,yml,yaml,json,sh} --include=Dockerfile .
```

Often there are two: the app loads `.env` with dotenv, and Docker Compose loads the same file with `env_file:` or for `${VAR}` substitution. If the value is right when you run `npm run dev` and wrong in the container, that's the cause.

## Step 3: the usual breakages and the safe way to write each

**Spaces around the equals sign.**

```
# risky
API_URL = https://api.example.com
# safe
API_URL=https://api.example.com
```

Some loaders trim the spaces, but `source .env` in a shell treats `API_URL` as a command and fails. Write `KEY=value` with no spaces.

**A value with spaces.** Quote it:

```
APP_NAME="Order Desk"
```

**A # in the value.** Unquoted, many loaders treat ` #` (space then hash) as the start of a comment, and some treat any `#` that way. A password like `p@ss#2024` can arrive as `p@ss`. Quote it:

```
DB_PASSWORD='p@ss#2024'
```

**A $ in the value.** Docker Compose and shells expand `$NAME` and `${NAME}` inside unquoted and double-quoted values; dotenv-expand does the same if the project uses it. A password `ab$c9` may become `ab9`. Use single quotes, which most of these leave alone, or `$$` for Compose:

```
DB_PASSWORD='ab$c9'
```

**Quotes inside the value.** Don't add quotes "to be safe" in tools that don't strip them. Compose's `environment:` list in YAML, for example, passes `"secret"` with the quotes if you write `- KEY="secret"`. In `.env` files the loaders strip one matching pair, so `KEY="secret"` gives `secret`; in other files, check.

**Multi-line values (PEM keys, certificates).** The most fragile case. Two approaches:

```
# 1. Real line breaks inside double quotes (supported by dotenv and python-dotenv)
PRIVATE_KEY="-----BEGIN PRIVATE KEY-----
MIIEvQIBADANBgkqhkiG9w0BAQEFAASC...
-----END PRIVATE KEY-----"

# 2. One line with \n, converted in code
PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nMIIEvQ...\n-----END PRIVATE KEY-----"
```

Approach 1 is clear but not every reader handles it (Compose's env-file reading has historically been stricter). Approach 2 works almost everywhere, but your code must turn `\n` into real newlines if the loader doesn't:

```js
const key = process.env.PRIVATE_KEY.replace(/\\n/g, "\n");
```

A third option avoids the problem: base64-encode the key into one line and decode it in code. Many hosts' environment settings UIs handle that best too.

**Windows line endings.** A `.env` saved with CRLF can leave `\r` at the end of every value. The length check in step 1 shows it (one more than expected). Set the file to LF, and add `.env* text eol=lf` to `.gitattributes`.

**`export` at the start of lines.** `export KEY=value` lets you `source` the file in a shell; dotenv and python-dotenv accept it, but some other readers don't. Pick one style for the project and stick to it.

**Duplicate keys.** If a key appears twice, some loaders keep the first, others the last. And most loaders don't overwrite a variable already set in the environment, so an old `export` in your terminal can win over the file. Run `env | grep DB_` to check.

## Step 4: write a small check

Add a script that loads `.env` the way the app does and fails on suspicious values:

```js
// scripts/check-env.mjs
import "dotenv/config";
const required = ["DATABASE_URL", "API_KEY"];
let bad = false;
for (const k of required) {
  const v = process.env[k];
  if (!v) { console.error(`${k} is missing`); bad = true; continue; }
  if (/^\s|\s$/.test(v)) { console.error(`${k} has leading or trailing whitespace`); bad = true; }
  if (/^["'].*["']$/.test(v)) { console.error(`${k} still has quotes around it`); bad = true; }
  if (v.includes("\r")) { console.error(`${k} contains a carriage return`); bad = true; }
}
process.exit(bad ? 1 : 0);
```

Run it as `node scripts/check-env.mjs` after any `.env` change. It prints only names, never values.

## Step 5: keep the example file honest

Commit a `.env.example` with every key, empty or with harmless sample values, and a comment where quoting matters:

```
# Quote values containing spaces, #, or $ with single quotes
DATABASE_URL=
API_KEY=
PRIVATE_KEY=   # one line, \n for line breaks
```

Keep the real `.env` in `.gitignore`.

## Step 6: tell the editor's AI the rules

AI code editors follow the patterns in front of them, so put the format in the project rules (CLAUDE.md, AGENTS.md, `.cursor/rules` or similar):

```
.env format:
- KEY=value, no spaces around =.
- Single-quote values containing spaces, #, $ or quotes.
- Multi-line keys: one line with \n, converted in code.
- LF line endings. No duplicate keys. Never print secret values.
- After editing .env or .env.example, run node scripts/check-env.mjs.
```

If you're weighing up which editor to set this up in, here are [AI code editor options side by side](https://www.ninjabuilder.app/blog/cursor-alternatives).

## Checklist

1. Print the loaded value with `JSON.stringify`/`repr` and its length.
2. Find every reader of the file (app, Compose, shell).
3. No spaces around `=`; single quotes for `#`, `$`, spaces.
4. Multi-line keys as one line with `\n`, or base64.
5. LF endings; no duplicates; check for stale shell exports.
6. A check script and a rule for the AI.
