---
layout: default
title: "Your AI code editor broke a TOML file: fix 'cannot declare twice', misplaced keys and quoting in pyproject.toml and friends"
description: "TOML is the config format behind `pyproject.toml`, `Cargo.toml`, `netlify.toml`, `wrangler.toml`, Hugo and many tool settings. It looks simple, which is wh"
---

# Your AI code editor broke a TOML file: fix "cannot declare twice", misplaced keys and quoting in pyproject.toml and friends

*By Priya Raman, NBT*

TOML is the config format behind `pyproject.toml`, `Cargo.toml`, `netlify.toml`, `wrangler.toml`, Hugo and many tool settings. It looks simple, which is why an AI code editor edits it confidently, often by appending a new block at the bottom of the file. Then the next command fails:

```
tomllib.TOMLDecodeError: Cannot declare ('tool', 'ruff') twice (at line 41, column 11)
```

or a key you just added has no effect at all, with no error. Here are the mistakes that cause almost all of these failures, how to find the line, and a check the editor can run after every change.

## Step 1: find the exact line

Every TOML parser reports a line and column. If the tool's own error is vague, parse the file directly. With Python 3.11 or newer, the standard library can do it:

```bash
python3 -c "import sys,tomllib; tomllib.load(open(sys.argv[1],'rb')); print('ok')" pyproject.toml
```

Or install Taplo, a TOML toolkit with a command line:

```bash
taplo check pyproject.toml
taplo fmt --check pyproject.toml
```

Now look at the usual suspects below.

## Step 2: the same table declared twice

The most common AI edit is "add this config" by pasting a block at the end:

```toml
[tool.ruff]
line-length = 100

# ... 30 lines later ...

[tool.ruff]
select = ["E", "F"]
```

A table can be declared only once. Merge the blocks into one. Sub-tables are separate names, so this is fine:

```toml
[tool.ruff]
line-length = 100

[tool.ruff.lint]
select = ["E", "F"]
```

A related error mixes styles: defining `[tool.ruff]` and also writing `tool.ruff.line-length = 100` elsewhere as a dotted key. Pick one style per table.

## Step 3: a key that lands in the wrong table

This one gives no error. Every key after a `[header]` belongs to that table until the next header. So this:

```toml
[project]
name = "notes-app"

[project.optional-dependencies]
dev = ["pytest"]

requires-python = ">=3.11"
```

puts `requires-python` inside `optional-dependencies`, where it's treated as an extra called `requires-python`, not a Python version rule. Move the key up under `[project]`. The same trap applies to top-level keys in files like `netlify.toml` or `wrangler.toml`: anything meant for the top level must come before the first header.

To see where a key really ended up, print the parsed result:

```bash
python3 -c "import sys,tomllib,json; print(json.dumps(tomllib.load(open(sys.argv[1],'rb')),indent=2))" pyproject.toml
```

## Step 4: arrays of tables

Some files expect a list of blocks, written with double brackets. `netlify.toml` redirects are the usual example:

```toml
[[redirects]]
from = "/old"
to = "/new"
status = 301

[[redirects]]
from = "/blog/*"
to = "/posts/:splat"
status = 301
```

Single brackets here would trigger the "declared twice" error, or a single redirect overwriting the others in tools that are less strict. Double brackets add one item each time.

## Step 5: values and quoting

The value rules are strict where JSON and YAML users expect them to be loose:

- Strings need quotes: `name = notes-app` is an error.
- Booleans are lowercase: `true`, not `True` or `yes`.
- Windows paths in double quotes need escaped backslashes: `"C:\\tools"`, or use single quotes for a literal string: `'C:\tools'`.
- Inline tables stay on one line in TOML 1.0, with no trailing comma: `env = { DEBUG = "1", PORT = "8080" }`. If it needs several lines, use a normal `[table]`.
- Arrays may span lines and may end with a trailing comma.
- Dates without quotes are real dates: `release = 2025-03-14` parses as a date, not a string. Quote it if the tool expects text.

## Step 6: validate against the tool's schema

A file can be valid TOML and still wrong for the tool: a misspelled key such as `line_lenght` is silently ignored. Taplo can check files against JSON schemas (including many published on SchemaStore) and editor extensions built on it underline unknown keys. Many tools also have their own check:

- Python packaging: `pip install -e .` or `python -m build` fails on a bad `[project]` table.
- Ruff prints unknown-setting errors when it reads its config.
- Cargo reports unused manifest keys as warnings on `cargo build`.

## Step 7: make the AI code editor check its own edits

Add a rule to the project instructions (CLAUDE.md, AGENTS.md, `.cursorrules` or similar):

```
TOML files: edit the existing table instead of appending a new block.
Never declare the same [table] twice. Keep top-level keys above the first header.
After editing any .toml file, run:
taplo check <file> && taplo fmt --check <file>
and fix any error before continuing.
```

If Taplo isn't installed, the Python one-liner from Step 1 is enough. Running a format check also keeps the file tidy, which makes the next diff easier to read. If you're still picking a tool, here are [AI code editor picks compared](https://www.ninjabuilder.app/blog/cursor-alternatives).

## Checklist

1. Parse the file with `tomllib` or `taplo check` to get line and column.
2. Merge duplicate `[table]` blocks; don't mix dotted keys with headers for one table.
3. Check that each key sits under the header you meant; print the parsed tree.
4. Use `[[double]]` brackets for lists of blocks.
5. Quote strings, lowercase booleans, one-line inline tables.
6. Validate against the tool's schema or its own check command.
7. Make the editor run the check after every TOML change.

Five minutes of setup, and a broken config shows up as a clear line number instead of a mystery.
