---
layout: default
title: "How to use Claude Code to turn 'we have backups' into a Postgres restore drill that proves it"
description: "Most small teams can answer 'do we have database backups?' with a quick yes. Fewer can answer 'when did you last restore one, how long did it take, and was"
---

# How to use Claude Code to turn "we have backups" into a Postgres restore drill that proves it

*By Daniel Okafor, NBT*

Most small teams can answer "do we have database backups?" with a quick yes. Fewer can answer "when did you last restore one, how long did it take, and was anything missing?" A backup you've never restored is a hope, not a backup.

A restore drill is a good job for a coding agent. It's mostly scripting and checking, it's tedious enough that people skip it, and the result is easy to verify. This walkthrough shows how to use Claude Code to build one for PostgreSQL: a dump script, a restore into a scratch database, a verification step that compares the two, and a schedule. The agent writes and runs everything against a scratch copy. Production credentials stay with you.

## Step 1: Set the boundaries before the first prompt

Start in the repository where your ops scripts live, and make the limits explicit in `CLAUDE.md`:

```markdown
## Backup drill rules
- Never connect to the production database. You don't have its credentials and must not ask for them.
- Work only against the local Postgres in docker-compose (service `db`) and databases named `drill_*`.
- Scripts read connection details from environment variables only (PGHOST, PGUSER, PGDATABASE...).
- Every script exits non-zero on any failure and prints one summary line at the end.
```

Then start in plan mode, so the agent reads and proposes before it writes anything:

```bash
claude --permission-mode plan
```

Ask: "Read the docker-compose file and the migrations folder. Propose a backup and restore drill for this database: which pg_dump format, what gets verified, how long it should take. Don't write files yet." Read the plan. Push back on anything vague, such as "verify the data", until it names concrete checks.

## Step 2: The dump script

A good result for the dump uses PostgreSQL's custom format, which `pg_restore` can read selectively and which is compressed by default:

```bash
#!/usr/bin/env bash
set -euo pipefail
stamp=$(date -u +%Y%m%dT%H%M%SZ)
out="backups/${PGDATABASE}-${stamp}"

pg_dump -Fc -f "${out}.dump" "$PGDATABASE"
pg_dumpall --globals-only -f "${out}-globals.sql"
sha256sum "${out}.dump" > "${out}.dump.sha256"
echo "backup ok: ${out}.dump ($(du -h "${out}.dump" | cut -f1))"
```

Two lines in there are easy to miss, so check the agent included them:

- **`pg_dumpall --globals-only`**. The PostgreSQL docs are explicit that `pg_dump` dumps a single database. Roles and tablespaces live at cluster level. Without them, a restore onto a fresh server fails on every `GRANT` to a role that doesn't exist.
- **A checksum**, so the drill can tell "the file got corrupted in transit" apart from "the restore is broken".

`pg_dump` takes a consistent snapshot even while the database is in use, and it doesn't block readers or writers. You don't need downtime for this. For big databases, the directory format (`-Fd`) with `-j` runs a parallel dump. It's the only format that supports that, and it opens one more connection than the number of jobs.

## Step 3: The restore, into a database that's thrown away

Ask Claude Code for a restore script that creates a fresh `drill_<timestamp>` database, restores into it and never touches anything else:

```bash
target="drill_$(date -u +%Y%m%d%H%M%S)"
sha256sum -c "${dump}.sha256"
createdb "$target"
start=$(date +%s)
pg_restore --no-owner --exit-on-error -d "$target" "$dump"
echo "restore took $(( $(date +%s) - start ))s into $target"
```

`--exit-on-error` matters. Without it, `pg_restore` carries on past errors and the drill can "succeed" with tables missing. Have the agent run the script against the local database and paste the output. If it fails, that's the drill doing its job. Let it diagnose and fix, then rerun from scratch.

## Step 4: Verification that compares, not just "it ran"

This is where most drills stop too early. A restore that finished isn't a restore that's correct. Ask for a verification script with concrete checks, run against both the source and the restored database, and a diff of the results:

1. **Row counts for every table.** `SELECT count(*)` per table in the public schema, output as `table,count`, sorted.
2. **Newest record per important table.** `max(created_at)` or `max(id)` on orders, users, payments, whatever matters in your app. This catches a restore from a stale file.
3. **Schema objects.** Number of tables, indexes, constraints, functions and sequences. A missing index won't break anything today, but it makes the restored app slow.
4. **Sequence values.** Each sequence's `last_value` should be at least the max of its column. A restored sequence that's behind causes duplicate key errors on the first insert.
5. **One app-level check.** Start the app against the drill database and hit a read endpoint, or run a known query from your app's main screen.

```bash
diff <(./verify.sh "$PGDATABASE") <(./verify.sh "$target") && echo "verify ok"
```

When you try this on a live source, row counts can drift by the rows written since the dump. Ask the agent to compare against counts captured at dump time, or run the drill against a static copy.

## Step 5: Break it on purpose

Before you trust the drill, check that it notices problems. Ask Claude Code to write a test mode that:

- deletes one table's rows in the restored database, so the count check fails;
- skips the globals file, so the restore fails on a missing role;
- corrupts one byte of the dump, so the checksum fails.

Each should end in a non-zero exit and a clear one-line reason. If any of them passes, the drill has a hole. This is the same rule as with tests: a check that can't fail tells you nothing.

## Step 6: Run it on a schedule and record the numbers

A drill run once is a nice afternoon. A drill run monthly is a process. Have the agent wire it into whatever scheduler you already use, such as a CI scheduled workflow against a fresh dump copied from your backup storage, or a cron job on a separate machine. Each run should write one line to a log:

```text
2026-12-06T02:00Z restore ok size=1.4G restore_s=212 tables=48 verify=ok
```

The restore time is a number you'll want when something goes wrong. It tells you how long the app would be down, which is the real answer to "do we have backups?"

Afterwards, clean up: drop `drill_*` databases older than a day, and keep the logs. Ask the agent to add that to the script, then read it carefully. A cleanup step is the one place in a drill where a wrong pattern deletes the wrong thing.

## Why this suits an agent

The agent never needs production access. It writes scripts, runs them against copies, reads errors and fixes them, which is the loop it's good at. You keep the decisions: what counts as "correct", where backups are stored, who holds the credentials.

If you're newer to the tool, our overview of [how to use Claude Code](https://www.ninjabuilder.app/blog/what-is-claude-code) covers plan mode, permissions and project instructions, the three pieces this walkthrough leans on. Then pick a quiet afternoon and restore something.
