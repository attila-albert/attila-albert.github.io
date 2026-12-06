---
layout: default
title: "How to use Claude Code with a justfile: one list of project commands for you and the agent"
description: "A lot of learning how to use Claude Code well comes down to one question: does it know how to build, test and run your project? If it has to guess, it trie"
---

# How to use Claude Code with a justfile: one list of project commands for you and the agent

*By Daniel Okafor, NBT*

A lot of learning how to use Claude Code well comes down to one question: does it know how to build, test and run your project? If it has to guess, it tries `npm test`, then `pnpm test`, then reads three config files, and sometimes runs the wrong thing. You see the same problem with new teammates.

A `justfile` fixes that for both. `just` is a small command runner: you list named recipes in one file, and `just test` or `just dev` runs them. Claude Code can read the file, list the recipes and run them, and you can allow exactly those commands. Here's how to set it up.

## Step 1: Install just

`just` is available from most package managers:

```bash
brew install just          # macOS
winget install Casey.Just  # Windows
cargo install just         # anywhere with Rust
```

Check with `just --version`. Your teammates and CI will need it too, so note it in the README.

## Step 2: Let Claude Code draft the file

Start Claude Code in the project and ask for a draft, in plan mode first so it reads before it writes:

```text
Read package.json, the Makefile if any, the CI workflow and the README.
Propose a justfile with recipes for: setup, dev, test, lint, fmt, build, db-reset.
Use the commands CI actually runs. Add a one-line comment above each recipe.
Don't create the file yet; show it to me.
```

Asking it to use CI's commands matters. CI is the most reliable record of what really works; READMEs drift.

## Step 3: Review and save it

A typical result looks like this:

```just
set dotenv-load

# list recipes
default:
    @just --list

# install dependencies
setup:
    npm ci

# start the dev server on port 3000
dev:
    npm run dev -- --port 3000

# run unit tests once
test *args:
    npx vitest run {{args}}

# lint and type-check
lint:
    npx eslint .
    npx tsc --noEmit

# format all files
fmt:
    npx prettier --write .

# production build
build: lint test
    npm run build

# drop and recreate the local database (asks first)
[confirm]
db-reset:
    npx prisma migrate reset --force

[private]
check-env:
    test -n "$DATABASE_URL"
```

A few features worth knowing:

- Comments directly above a recipe appear in `just --list`, so the list documents itself.
- `set dotenv-load` loads a `.env` file, so recipes see the same variables as the app.
- `test *args` passes extra arguments through: `just test src/cart.test.ts`.
- `build: lint test` runs the other recipes first.
- `[private]` hides helper recipes from the list.
- `[confirm]` asks before running something destructive.

Save the file as `justfile` in the project root and run each recipe once yourself.

## Step 4: Point Claude Code at it in CLAUDE.md

Claude Code reads CLAUDE.md at the start of each session. Add a short block:

```text
## Commands
Run project commands through `just` (see `just --list`):
- `just test` (pass a file to run one test file)
- `just lint` before saying a change is done
- `just dev` to start the dev server
Never run `just db-reset` unless I ask.
```

Now the agent doesn't need to discover commands. It runs `just --list` once, or simply follows the block.

## Step 5: Allow the safe recipes

Claude Code asks before running shell commands you haven't allowed. Allow the everyday recipes in the project's `.claude/settings.json` and leave the risky ones to ask:

```json
{
  "permissions": {
    "allow": [
      "Bash(just test:*)",
      "Bash(just lint)",
      "Bash(just fmt)",
      "Bash(just --list)"
    ]
  }
}
```

The prefix form `just test:*` allows `just test` with any arguments. `just db-reset` isn't listed, so it still asks every time, and `[confirm]` adds a second prompt in the terminal. Commit the file so the whole team gets the same rules.

## Step 6: Use it in a session

A useful way to use Claude Code with this setup is to make the check part of the request:

```text
Fix the rounding bug in src/cart.ts.
Write a failing test first, run `just test src/cart.test.ts`,
then fix it and finish with `just lint` and `just test`.
```

The commands are short, the same every time, and already allowed, so the loop runs without permission prompts for routine checks. When something fails, the output points at one recipe you can run yourself to see the same error.

## Step 7: Keep CI on the same recipes

If CI runs `just lint` and `just test` too, there's one definition of "passing", and the agent, you and CI can't drift apart:

```yaml
- uses: extractions/setup-just@v2
- run: just setup
- run: just lint
- run: just test
```

The setup step above is a community action; installing `just` with your runner's package manager works as well.

## Common problems

- **Recipe works for you, fails for the agent.** Usually a variable from your shell profile. Put it in `.env` and rely on `set dotenv-load`.
- **Indentation errors.** Recipe lines must be indented consistently; mixed tabs and spaces cause a parse error.
- **Windows.** `just` uses `sh` by default. Install Git for Windows, or set a different shell with `set windows-shell` at the top of the file.
- **Stale CLAUDE.md.** When you add a recipe, add one line to the Commands block in the same commit.

## Checklist

1. Install `just`, note it in the README.
2. Have Claude Code draft recipes from CI, in plan mode.
3. Comment every recipe; hide helpers; confirm destructive ones.
4. List the commands in CLAUDE.md.
5. Allow only the safe recipes in `.claude/settings.json`.
6. Run CI through the same recipes.

New to the tool itself? This introduction explains [how to use Claude Code from the first prompt](https://www.ninjabuilder.app/blog/what-is-claude-code), including what it reads when a session starts.
