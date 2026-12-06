---
layout: default
title: "How to use Claude Code to debug a Docker container that exits right after it starts"
description: "`docker run` returns at once. `docker ps` shows nothing. `docker ps -a` shows your container with a status like `Exited (1) 2 seconds ago`, or `Exited (137"
---

# How to use Claude Code to debug a Docker container that exits right after it starts

*By Daniel Okafor, NBT*

`docker run` returns at once. `docker ps` shows nothing. `docker ps -a` shows your container with a status like `Exited (1) 2 seconds ago`, or `Exited (137)`, or, confusingly, `Exited (0)`. No error on screen, no web page, nothing to click.

This is a good job for a coding agent, because the evidence is all in a few commands' output and a few files: the Dockerfile, the entrypoint script, the compose file and the app's startup code. The trick is to make it collect that evidence before it changes anything. Below is a step-by-step way to use Claude Code for it, plus what the common exit codes usually mean so you can judge its answer.

## Step 1: Start in plan mode with the evidence

Start a session in plan mode so it reads and runs read-only commands but doesn't edit files:

```bash
claude --permission-mode plan
```

Then give it the symptom and the commands to run:

```text
The container from this repo exits right after starting.
Run these and read the output before suggesting anything:
  docker ps -a --filter name=web
  docker logs web --tail 200
  docker inspect web --format '{{json .State}}'
Then read the Dockerfile, the entrypoint script, and the compose file.
Tell me the most likely cause, the evidence for it, and how to confirm.
Don't change files yet.
```

`docker logs` works on stopped containers, which many people don't know: the last output of the crashed process is still there. `.State` from `docker inspect` gives the exit code, whether the container was killed for running out of memory (`OOMKilled`), and when it started and finished.

## Step 2: Read the exit code

The exit code narrows the search a lot. These are the usual meanings:

- **0**: the main process finished successfully. Nothing crashed; it just had nothing left to do. Typical causes: the command is a script that starts the server in the background and then ends, or `CMD` runs a build step instead of the server.
- **1** (or another small number): the app itself failed. The answer is almost always in `docker logs`: a missing environment variable, a database it can't reach, a syntax error.
- **126**: the command was found but couldn't run, often because the entrypoint script isn't executable.
- **127**: command not found. A typo in `CMD`, or a tool installed in a build stage that isn't in the final image.
- **137**: 128 + 9, meaning the process got SIGKILL. With `OOMKilled: true` it ran out of memory; otherwise something stopped it hard (a manual kill, or a health check and restart policy elsewhere).
- **139**: 128 + 11, a segmentation fault, often a native module built for a different CPU or C library.

Ask Claude Code to state the exit code and which of these it matches before it proposes a cause. If its explanation doesn't fit the code, ask again.

## Step 3: The classic causes it should check

Here are the culprits behind most "exits immediately" reports, so you can point the agent at them if it misses one:

**The process runs in the background.** `CMD service nginx start` or a script ending in `npm start &` exits once the background job is launched, and the container stops with it. The main process must stay in the foreground (`nginx -g 'daemon off;'`, `node server.js`).

**Windows line endings in the entrypoint.** An `entrypoint.sh` saved with CRLF fails with a confusing "no such file or directory" even though the file exists, because the shell looks for `/bin/sh\r`. Ask: "Check entrypoint.sh for CRLF line endings and a missing exec bit."

**Shell form vs exec form.** `CMD node server.js` (shell form) runs under `/bin/sh -c`; `CMD ["node", "server.js"]` (exec form) runs node directly. Exec form gets stop signals properly. A JSON array with a typo, like single quotes, is silently treated as shell form.

**Missing environment variables.** The app reads `DATABASE_URL`, finds nothing, and exits with code 1. Compose may load `.env` for variable substitution in the compose file while the container itself never gets the variable.

**The dependency isn't ready.** The app tries the database once, fails, and exits. `depends_on` only waits for the other container to start, not to be ready, unless you use a health check condition.

**Memory limit.** A build or a large startup cache exceeds the container's memory limit and gets killed with 137.

## Step 4: Get a shell inside the image

If the logs are empty, the agent can't see much. Override the command to keep the container alive, then look around:

```bash
docker run --rm -it --entrypoint sh web-image
```

From inside, run the real start command by hand and watch it fail. Ask Claude Code to give you the exact commands to try, then paste the output back. Or allow it to run `docker` commands itself, since running read-only Docker commands is safe enough in plan mode with your approval.

## Step 5: Fix one thing, then rebuild and prove it

Once the cause is confirmed, switch out of plan mode (Shift+Tab cycles modes) and ask for the smallest fix:

```text
Fix only the cause we confirmed. Then rebuild with
  docker build -t web-image .
run it detached, wait 10 seconds, and show docker ps and the last 20
lines of docker logs. It's fixed only if the container is still Up.
```

That last line is the important part: "Up after 10 seconds" is the test. A fix that only makes the build pass hasn't proved anything.

## Step 6: Make the next failure obvious

Ask for three small changes so the next crash is easier:

1. Fail fast with a clear message when a required environment variable is missing, listing which one.
2. Retry the database connection a few times with a delay before giving up, and log each attempt.
3. Add a `.gitattributes` rule (`*.sh text eol=lf`) so shell scripts never get CRLF endings again.

And put a line in `CLAUDE.md` for future sessions:

```text
Container debugging: always read docker logs and docker inspect .State
before editing. Confirm a fix by the container staying Up for 10s.
```

## Why this order works

The agent is fast at reading files and connecting clues, but it will happily guess if you let it. Plan mode, the evidence commands and a clear "fixed means still Up" test turn a guess into a diagnosis. If you're new to the tool and want the bigger picture of how to use Claude Code for tasks like this, start with this overview of [how to use Claude Code](https://www.ninjabuilder.app/blog/what-is-claude-code).
