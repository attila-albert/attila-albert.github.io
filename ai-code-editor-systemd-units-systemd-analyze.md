---
layout: default
title: "An AI code editor for systemd units: let the agent write the service, let systemd-analyze check it"
description: "Sooner or later every small project needs to run something on a Linux server and keep it running: the API, a queue worker, a nightly cleanup. On most distr"
---

# An AI code editor for systemd units: let the agent write the service, let systemd-analyze check it

*By Priya Raman, NBT*

Sooner or later every small project needs to run something on a Linux server and keep it running: the API, a queue worker, a nightly cleanup. On most distributions that means a systemd unit file. And since unit files are short, plain text and full of options nobody remembers, they're something people now hand to an AI code editor without a second thought.

The agent will write a unit that looks professional. It may also contain a directive that's misspelled, an option from a newer systemd than your server runs, an `ExecStart=` path that doesn't exist, or a timer that fires at a different time than you think. systemd ignores a lot of these with a warning in the journal and starts the service anyway, so you find out later.

The good news: systemd ships a checker, `systemd-analyze`, and it's ideal for an agent loop. This guide sets that loop up step by step. Facts about `systemd-analyze` come from its manual page on freedesktop.org, read on 6 December 2026.

## Step 1: keep unit files in the repo

Put units next to the code they run, so they're reviewed like code:

```text
deploy/systemd/
  app-api.service
  app-worker.service
  app-cleanup.service
  app-cleanup.timer
```

Agents work far better on a file in the repo than on "the file on the server". And you get history: when something changes in production behaviour, `git log deploy/systemd/` tells you when the unit changed.

## Step 2: give the agent a check it can run

`systemd-analyze verify` loads unit files and reports problems without starting anything. The manual lists what it currently detects:

- unknown sections and directives,
- missing dependencies needed to start the unit,
- man pages in `Documentation=` that aren't found on the system,
- commands in `ExecStart=` and similar that aren't found or aren't executable.

Wrap it in a script so you and the agent run exactly the same check:

```bash
#!/usr/bin/env bash
# scripts/check-units.sh
set -euo pipefail
cd "$(dirname "$0")/../deploy/systemd"
systemd-analyze verify ./*.service ./*.timer
echo "units ok"
```

Run it on a machine with the same distribution and systemd version as the server: a dev VM or the staging box. A newer systemd on your laptop may accept options your server's version doesn't know. That's the kind of mismatch the agent can't see from the file alone.

The `ExecStart=` check looks for the program on the machine you run it on. If your binary only exists on the server, either run the check there, or expect that one warning and say so in the script's comments, so nobody gets used to ignoring all warnings.

## Step 3: write the rules down for the agent

Add a short section to your project instructions (`CLAUDE.md`, `AGENTS.md` or whatever your tool reads):

```text
## systemd units
- Units live in deploy/systemd/. Never edit units on a server.
- After any change, run scripts/check-units.sh and fix every warning.
- Target systemd version: <the server's version>. Don't use newer options.
- Every service runs as a dedicated user, never root.
- Always set Restart= and RestartSec=; explain the choice in a comment.
- Secrets come from EnvironmentFile=, never inline Environment= lines.
```

The version line is the most important. Find it on the server with `systemctl --version` and write it in. Without it, the agent writes for the newest documentation it has seen.

## Step 4: ask for the service, with intent

A request like this gets a much better unit than "write a systemd service for my app":

```text
Write deploy/systemd/app-worker.service for the queue worker.
- Runs /opt/app/bin/worker as user "app", working dir /opt/app.
- Starts after the network is online and after redis.service.
- If it crashes, restart after 5 seconds; if it crashes 5 times in
  a minute, stop trying.
- Reads config from /etc/app/worker.env.
- Logs go to the journal.
Then run scripts/check-units.sh and show me the output.
```

Describing behaviour ("restart after 5 seconds, give up after 5 crashes in a minute") rather than naming directives lets the agent choose the options, and lets you check that its choices match what you described. Ask it to add a one-line comment above each non-obvious directive saying why it's there. Comments in unit files are cheap, and they're the review notes for whoever opens the file next year.

## Step 5: check the sandboxing score

Once the service runs on a test machine, `systemd-analyze security` gives it an exposure score. The manual describes it as an estimate from 0.0 to 10.0 of how exposed the service is: high means little sandboxing, low means tight restrictions. It only covers protections systemd itself applies, not what your code does on its own.

```bash
systemd-analyze security app-worker.service
```

The output lists each sandboxing setting and whether it's on. This is a great list to hand to the agent:

```text
Here is the output of systemd-analyze security for app-worker.
Propose hardening options that a queue worker reading /opt/app and
writing only to /var/lib/app can safely use. Add them one group at a
time, and after each group I'll restart the service and run the smoke test.
```

"One group at a time" matters. Hardening options can stop a service from working in surprising ways: a worker that suddenly can't write its temporary files, or can't reach the network. Add a few, restart, test, then continue. If something breaks, you know which group did it.

## Step 6: check timers with the calendar command

Timers replace cron for many jobs, and their `OnCalendar=` expressions are easy to get subtly wrong. `systemd-analyze calendar` parses an expression, shows its normalized form and the next time it will fire. With `--iterations=` it shows several:

```bash
systemd-analyze calendar --iterations=5 'Mon..Fri *-*-* 02:30:00'
```

Make this part of the agent's routine for any timer:

```text
For every OnCalendar= value in a .timer file, run
systemd-analyze calendar --iterations=5 on it and paste the output.
Confirm the times match what I asked for, in the server's time zone.
```

Reading five real upcoming dates is the fastest way to catch "every weekday" that also runs on Saturday, or a time that turns out to be in UTC.

## Step 7: deploy and confirm

Copying units onto the server is the same every time:

```bash
sudo cp deploy/systemd/app-worker.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now app-worker.service
systemctl status app-worker.service
journalctl -u app-worker.service -n 50
```

Keep this as a script too, and let the agent write it. But run it yourself, or at least approve each run. Agents are good at writing the unit; the decision to restart a service on a live server should stay with a person.

## The loop in one line

The agent writes or changes the unit, `check-units.sh` passes, `calendar` output matches the intent, `security` output is reviewed, and a person deploys. Each step catches a different class of mistake, and none takes more than a few seconds.

If you're still choosing where to run this kind of agent work, here's a comparison of [AI code editor apps for Claude Code](https://www.ninjabuilder.app/blog/claude-code-gui-apps-compared) and what each one does differently.
