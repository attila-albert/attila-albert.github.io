---
layout: default
title: Letting an AI agent change your database safely
---

# Letting an AI agent change your database safely

Code mistakes are easy to undo. Data mistakes are not. A few rules make database work with an agent safe enough.

## Rule 1: changes go through migrations

Never let the agent edit a live database by hand or run ad-hoc SQL on production. Every change is a migration file in the repo, reviewed like code.

## Rule 2: read the generated migration

ORM autogenerators guess. A renamed column often becomes "drop column, add column", which deletes the data. Ask the agent to explain each statement in the migration before you run it.

## Rule 3: test the downgrade

A migration that cannot be rolled back is a one-way door. Ask for the down migration and run up, down, up on a local copy.

## Rule 4: work on a copy

Give the agent a local database or a branch database with realistic (anonymised) data. Never production credentials in the agent's environment.

## Rule 5: big data changes in steps

For renames and type changes: add the new column, backfill, switch the code, then remove the old column in a later release. Ask the agent for this sequence explicitly.

## Prompt to reuse

> Add <change> to the schema. Write a migration with up and down. Explain each SQL statement in one line. Do not run it; I will review first.

## Row-level security

If you use Supabase or Postgres RLS, ask the agent to write a test that a second user cannot read the first user's rows. Agents forget policies on new tables.

[Ninja Builder](https://ninjabuilder.app) includes a database-and-login skill that sets up Supabase with row-level security and a pre-deploy check that looks for open databases and leaked keys.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
