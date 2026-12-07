---
layout: default
title: "Your AI code editor wrote a Makefile and make says 'missing separator': fix tabs, .PHONY and shell quirks"
description: "You ask your AI code editor for a Makefile with a few shortcuts: `make dev`, `make test`, `make build`. It looks clean. You run it:"
---

# Your AI code editor wrote a Makefile and make says "missing separator": fix tabs, .PHONY and shell quirks

*By Priya Raman, NBT*

You ask your AI code editor for a Makefile with a few shortcuts: `make dev`, `make test`, `make build`. It looks clean. You run it:

```
Makefile:4: *** missing separator.  Stop.
```

That error almost always means one thing: a recipe line starts with spaces instead of a tab. Make has required a literal tab character in front of every command line since the 1970s, and AI tools, editors and copy-paste from web pages all turn tabs into spaces. Once that's fixed, a few other Makefile habits trip up generated files: targets that never run because a folder has the same name, `cd` that doesn't stick, and `$` signs that vanish.

This guide fixes each one and sets up a quick check your AI code editor can run itself.

## Step 1: See the invisible characters

Show tabs and spaces in the file:

```bash
cat -A Makefile | sed -n '1,20p'
```

On macOS, `cat -A` isn't available; use `cat -et Makefile`. Tabs show as `^I`. A correct recipe line looks like this:

```
test:$
^Inpm test$
```

A broken one shows spaces where `^I` should be. Your editor can also do this: most have a "render whitespace" setting.

## Step 2: Convert leading spaces to tabs

Fix the existing file by replacing leading spaces on recipe lines with one tab. If every recipe is indented by exactly four spaces:

```bash
sed -i.bak 's/^    /\t/' Makefile
```

On macOS's built-in `sed`, `\t` isn't understood in the replacement; type a literal tab instead (Ctrl+V then Tab in most terminals), or use GNU sed. Check the result with `cat -et` again, then delete `Makefile.bak`.

Be careful: this also changes indented lines that aren't recipes, such as continued variable definitions. Read the diff.

## Step 3: Stop the editor from converting tabs again

Add an `.editorconfig` rule so editors (and many AI tools that respect it) keep tabs in Makefiles even if the rest of the project uses spaces:

```ini
[Makefile]
indent_style = tab

[*.mk]
indent_style = tab
```

If tabs are a constant fight, GNU Make (version 3.82 and newer) lets you pick a different recipe prefix:

```make
.RECIPEPREFIX = >
test:
> npm test
```

It works, but it surprises everyone who reads the file later, and it isn't supported by the older GNU Make that macOS ships by default. Tabs plus `.editorconfig` is usually the better choice.

## Step 4: Mark command targets as .PHONY

AI-generated Makefiles often have a target called `test`, `build` or `docs`. If a folder or file with that name exists, Make decides the target is already up to date and does nothing:

```
make: 'build' is up to date.
```

Declare targets that are commands, not files, as phony:

```make
.PHONY: dev test build lint clean

dev:
	npm run dev

build:
	npm run build
```

Ask the AI to list every target that doesn't produce a file of the same name in `.PHONY`.

## Step 5: Know that each line is a new shell

Every recipe line runs in its own shell. So this doesn't do what it looks like:

```make
deploy:
	cd infra
	terraform apply
```

The `cd` happens in one shell, which then exits; `terraform apply` runs in the original folder. Join commands that belong together:

```make
deploy:
	cd infra && terraform apply
```

Or use `.ONESHELL:` to run a whole recipe in one shell, but then remember that a failing line in the middle won't stop the rest unless the shell is told to stop on errors.

## Step 6: Escape dollar signs

Make treats `$` as the start of its own variables. Shell variables and command substitutions need `$$`:

```make
version:
	echo "Commit: $$(git rev-parse --short HEAD)"
	echo "User: $$USER"
```

With a single `$`, Make expands `$(git ...)` as a Make variable (empty) and `$U` as a one-letter variable, and the output is quietly wrong. This is one of the most common errors in generated Makefiles because the AI writes the shell command first and forgets the Makefile layer.

## Step 7: Check before running anything

Make has a dry-run flag that prints the commands without running them:

```bash
make -n deploy
```

Use it after every change to the Makefile, and have your AI code editor use it too. It catches the separator error, shows which commands will run, and shows whether `$` signs expanded as you expected. For a deeper look, `make -p` prints the full database of rules and variables, which helps when included files or built-in rules interfere.

Add a `help` target so people can see what's available:

```make
help:
	@grep -E '^[a-zA-Z_-]+:.*?## ' $(MAKEFILE_LIST) | \
	  awk 'BEGIN {FS = ":.*?## "}; {printf "%-12s %s\n", $$1, $$2}'

test: ## Run the test suite
	npm test
```

## Step 8: Write the rules down

Add a short section to the project instructions your AI tool reads:

```
## Makefile
- Recipe lines start with a TAB, never spaces. Keep .editorconfig rule.
- Every command target is listed in .PHONY.
- Shell variables and $(...) use $$ in recipes.
- Commands that depend on cd go on one line with &&.
- After editing, run `make -n <target>` and show the output.
```

## A short checklist

- "missing separator" means spaces where a tab should be; check with `cat -et`.
- `.editorconfig` keeps tabs in Makefiles.
- `.PHONY` for every command target.
- Each recipe line is a fresh shell; join with `&&`.
- `$$` for shell variables and substitutions.
- `make -n` before running; a `help` target for humans.

A Makefile is one of many config files you'll ask an AI tool to write, and some editors handle these checks better than others. If you're weighing options, here's an overview of [the AI code editor landscape](https://www.ninjabuilder.app/blog/cursor-alternatives).
