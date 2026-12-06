---
layout: default
title: "An AI code editor for SQL files: let the agent write the query, let SQLFluff hold it to your dialect"
description: "Hand-written SQL in a repo tends to drift. One person writes `SELECT` in capitals, another in lowercase. One migration uses a trailing comma style, the nex"
---

# An AI code editor for SQL files: let the agent write the query, let SQLFluff hold it to your dialect

*By Priya Raman, NBT*

Hand-written SQL in a repo tends to drift. One person writes `SELECT` in capitals, another in lowercase. One migration uses a trailing comma style, the next doesn't. Then an AI code editor arrives, and the drift gets faster: the agent writes whatever style it saw most in training, and sometimes a dialect you don't use. I've had an agent write `ILIKE` for a MySQL project and `TOP 10` in a Postgres query.

Code review catches some of it, but SQL review is tedious, and reviewers skip formatting to look for logic. A linter does the boring part. SQLFluff is a dialect-aware SQL linter and formatter, and it works well as the "judge" for an agent: the agent writes, SQLFluff says what's wrong, the agent fixes it, and you only review what's left.

Here's the setup, step by step.

## Step 1: Install and try it on one file

SQLFluff is a Python package:

```bash
pip install sqlfluff
```

Point it at a file and tell it the dialect:

```bash
sqlfluff lint migrations/0042_add_orders.sql --dialect postgres
```

The output lists each problem with a line, a position, a rule code and a short description. Layout rules start with `LT` (spacing, indentation, line length), capitalisation rules with `CP`, and so on. On an untouched codebase, expect a lot of output. That's normal. Don't fix it all by hand.

## Step 2: Write a .sqlfluff config for your project

Put a `.sqlfluff` file in the repo root. It uses INI-style sections:

```ini
[sqlfluff]
dialect = postgres
templater = raw
max_line_length = 100
exclude_rules = structure.column_order

[sqlfluff:indentation]
tab_space_size = 4

[sqlfluff:rules:capitalisation.keywords]
capitalisation_policy = upper
```

What each part does:

- **`dialect`**: the most important line. It makes SQLFluff parse your SQL the way your database does, so dialect-specific syntax works and other dialects' syntax fails to parse. That's what catches the `ILIKE`-in-MySQL kind of mistake.
- **`templater`**: `raw` for plain SQL files. If your SQL has Jinja templating (common in dbt projects), use `jinja` or the dbt templater instead.
- **`exclude_rules`**: rules your team doesn't want. Start with none and add only the ones that generate noise.
- **Rule sections** like `[sqlfluff:rules:capitalisation.keywords]` set options per rule.

If you prefer one config file, SQLFluff also reads `pyproject.toml` under `[tool.sqlfluff...]` sections.

## Step 3: Fix the backlog in one separate commit

Run the fixer across the folder:

```bash
sqlfluff fix migrations/ queries/
```

Commit the result alone, with a message like "Apply SQLFluff formatting, no logic changes". Keeping it separate means future diffs only show real changes, and anyone tracing a line in `git blame` can skip that one commit.

Two cautions:

- **Already-applied migrations.** Reformatting a migration file that has already run in production is harmless to the database (it won't run again), but some migration tools store a checksum of each file and complain when it changes. Flyway does this, for example. Check your tool before touching old migrations. If it checksums, add the old folder to a `.sqlfluffignore` file and lint new migrations only.
- **Parse errors.** Files SQLFluff can't parse get reported instead of fixed. Usually that's a wrong dialect setting, a templating construct, or genuinely broken SQL. Look at each one.

## Step 4: Give the agent the loop

Now the useful part. Add a few lines to the project instructions your AI code editor reads (CLAUDE.md, AGENTS.md, Cursor rules or similar):

```markdown
## SQL
- Database: PostgreSQL 16. Write only PostgreSQL syntax.
- After creating or editing any .sql file, run: sqlfluff lint <file>
- Fix every reported issue. Use `sqlfluff fix <file>` for layout, then fix the rest by hand.
- Never add exclude_rules or noqa comments to make the linter pass. If a rule seems wrong, stop and ask.
```

The last line is the one that matters. Given a stubborn lint error, an agent may "fix" it by suppressing the rule. SQLFluff supports inline `-- noqa` comments, and an agent will happily add them unless told not to. With the rule written down, it asks instead.

Then a typical task looks like this:

> Write a migration that adds an `archived_at` timestamp column to `orders`, nullable, with an index on non-null values. Then lint it.

The agent writes the file, runs `sqlfluff lint`, sees for example a line-length warning and lowercase keywords, runs `sqlfluff fix`, re-lints, and reports clean output. You review the logic (is it a partial index? is the column type right?) without spending attention on whitespace.

## Step 5: Run it in CI too

Instructions get skipped now and then. A CI step doesn't:

```yaml
- name: Lint SQL
  run: |
    pip install sqlfluff
    sqlfluff lint migrations/ queries/
```

`sqlfluff lint` exits with a non-zero code when it finds violations, so the job fails and the PR shows why. Pin the SQLFluff version in a requirements file. A new release can add or change rules, and you want that upgrade to be a deliberate commit, not a surprise on a Monday morning.

If your team uses the pre-commit framework, SQLFluff provides hooks for lint and fix, so developers see problems before they push.

## Step 6: What the linter won't catch

SQLFluff checks syntax for your dialect and style. It doesn't know your data. These still need a human or a test:

- **Locking.** Adding a column with a default, or building an index without `CONCURRENTLY` on a big Postgres table, can block writes. The linter won't warn you.
- **Logic.** A `LEFT JOIN` that should be an `INNER JOIN`, or a missing `WHERE` on an `UPDATE`.
- **Performance.** Use `EXPLAIN` on realistic data for that.
- **Reversibility.** Whether the down migration actually restores the previous state.

I add a short checklist for these to the PR template. The linter clears the noise, so reviewers have the energy left for these.

## Is it worth it?

In my experience, formatting comments mostly disappear from SQL reviews once this is in place, and the agent's first drafts start matching the house style because it sees the lint output every time. The dialect check paid off on its own the first time it refused to parse a query written for the wrong database.

If you're still choosing which AI code editor to run this kind of loop in, here's a rundown of [AI code editor alternatives to Cursor](https://www.ninjabuilder.app/blog/cursor-alternatives) and how they differ.
