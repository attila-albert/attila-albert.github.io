---
layout: default
title: "An AI code editor can write your docker-compose.yml: make it prove the services start in the right order"
description: "A common first ask for an AI code editor in a new project: 'write a docker-compose.yml with the app, Postgres and Redis.' The file appears in seconds and l"
---

# An AI code editor can write your docker-compose.yml: make it prove the services start in the right order

*By Priya Raman, NBT*

A common first ask for an AI code editor in a new project: "write a docker-compose.yml with the app, Postgres and Redis." The file appears in seconds and looks tidy. Then `docker compose up` starts the app before the database accepts connections, the app crashes with "connection refused", and someone adds `sleep 10` to the start script.

The fix isn't a smarter prompt. It's giving the editor two things to check its own work against: `docker compose config`, which validates and renders the file, and healthchecks with `depends_on` conditions, which make start-up order something Compose enforces rather than something you hope for. This guide walks through both. Attribute names follow the Compose file reference on docs.docker.com.

## Step 1: Ask for the file, and the validation command with it

Put the check into the request, so the editor runs it itself:

> Write docker-compose.yml for: app (built from ./Dockerfile, port 3000), postgres 16, redis 7. After writing it, run `docker compose config --quiet` and fix anything it reports. Then show me the output of `docker compose config` (the rendered file).

`docker compose config` reads your file plus any override files and `.env`, fills in variables, and prints the final result. With `--quiet` it prints nothing when the file is valid and an error when it isn't. That makes it a perfect loop for an agent: write, run, fix, repeat.

## Step 2: Read the rendered file, not the one you wrote

The rendered output is what Compose will actually run. Look for:

- **Empty values.** A `${POSTGRES_PASSWORD}` with no value in `.env` renders as an empty string, often with a warning. Ask for `${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD in .env}` so Compose refuses to start without it.
- **Merged overrides.** If a `docker-compose.override.yml` exists, its settings are merged in. The rendered file shows you the combined result.
- **Ports you didn't mean to publish.** A database with `ports: - "5432:5432"` is reachable from outside the Compose network. If only the app talks to it, drop the `ports` entry; services on the same network reach each other by service name anyway.

## Step 3: Add a healthcheck to each dependency

A container being "started" only means its process launched. Postgres needs a few seconds after that before it accepts connections. A healthcheck tells Compose how to know it's really ready:

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD in .env}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s

  cache:
    image: redis:7
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10
```

Per the Compose reference, when `test` is a list its first item must be `NONE`, `CMD` or `CMD-SHELL`. `CMD-SHELL` runs the command as a string in the container's default shell, which you need for anything using shell features. `start_period` gives the container time to initialise before failures count. The numbers above are reasonable starting values, not rules.

Make sure the command exists inside the image. `pg_isready` ships with the official Postgres image and `redis-cli` with the official Redis image. A healthcheck that calls `curl` in a slim image without curl will simply fail forever.

## Step 4: Make the app wait with depends_on conditions

The short form of `depends_on` only waits for the other container to start. The long form lets you pick a condition:

```yaml
  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_healthy
      migrate:
        condition: service_completed_successfully

  migrate:
    build: .
    command: ["npm", "run", "migrate"]
    depends_on:
      db:
        condition: service_healthy
```

The Compose reference lists three conditions: `service_started` (same as the short form), `service_healthy` (the dependency must pass its healthcheck) and `service_completed_successfully` (it must run to completion successfully). The last one is handy for a one-off migration service: the database becomes healthy, migrations run once and exit, then the app starts.

Ask the editor to remove any `sleep` or "wait-for-it" loop it added earlier. With these conditions it's no longer needed.

## Step 5: Prove the order on a cold start

Now verify, starting from nothing:

```bash
docker compose down -v
docker compose up -d
docker compose ps
```

`down -v` also removes volumes, so the database starts empty; don't run it against data you need. In the `ps` output you want `db` and `cache` showing `(healthy)`, `migrate` exited with code 0, and `app` running. If a service shows `(unhealthy)`, inspect its recent health results:

```bash
docker inspect --format '{{json .State.Health}}' $(docker compose ps -q db)
```

The output includes the last few check results with their output, which usually says exactly what's wrong: wrong user name, command not found, or the service listening on a different port.

Paste that output to the editor rather than describing the symptom. "pg_isready: no response" with the log is a two-minute fix; "the app doesn't start" is a guessing game.

## Step 6: Keep the check in CI

Two lines in your CI pipeline catch future breakage, including edits made by the editor weeks from now:

```bash
docker compose config --quiet
docker compose up -d --wait
```

`--wait` makes `up` wait until services are running and healthy, and fail if they don't get there, so a broken healthcheck fails the build instead of a developer's afternoon. Follow it with your smoke test, then `docker compose down -v`.

## Add one line to your project instructions

So you don't have to repeat yourself, add this to the instructions file your editor reads:

```text
After editing any docker-compose file, run `docker compose config --quiet`. Every service another service depends on needs a healthcheck and a depends_on condition. No sleep-based waits.
```

Validation commands like this are what make an AI-written config trustworthy, whichever tool writes it. If you're comparing tools for this kind of work, our roundup of [AI code editor alternatives to Cursor](https://www.ninjabuilder.app/blog/cursor-alternatives) looks at the options and how they handle running commands.
