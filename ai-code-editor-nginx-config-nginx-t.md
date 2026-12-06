---
layout: default
title: "An AI code editor for nginx configs: let the agent write the server blocks, and make nginx -t the judge before anything reloads"
description: "nginx configuration is a good fit for an AI code editor and a bad place for a confident mistake. Agents write `server` blocks, redirects, proxy headers and"
---

# An AI code editor for nginx configs: let the agent write the server blocks, and make nginx -t the judge before anything reloads

*By Priya Raman, NBT*

nginx configuration is a good fit for an AI code editor and a bad place for a confident mistake. Agents write `server` blocks, redirects, proxy headers and caching rules quickly and mostly correctly. But "mostly" in an nginx file means a missing semicolon that takes the site down on reload, or a `location` that quietly sends every request to the wrong upstream.

The fix isn't to stop using the agent. It's to give it a check it must pass every time, and to keep the one dangerous step, the reload on the real server, for yourself. nginx ships that check: `nginx -t`. Here's a routine that uses it.

## What the flags do

From the official nginx command-line docs:

- `-t`: test the configuration file. nginx "checks the configuration for correct syntax, and then tries to open files referred in the configuration".
- `-T`: the same as `-t`, but also dumps the configuration files to standard output.
- `-c file`: use a different configuration file instead of the default.
- `-p prefix`: set the path prefix, the directory nginx uses for server files.
- `-e file`: use a different error log; the special value `stderr` sends it to standard error (since 1.19.5).
- `-q`: suppress non-error messages during the test.
- `-s reload`: reload the configuration, starting new workers with the new config and gracefully shutting down the old ones.

The important detail is in `-t`'s description: it doesn't just parse the text, it tries to open the files the config refers to. Certificates, included files and other referenced paths must exist where the config says, or the test fails. That makes it a stronger check than a linter, and it's why the local setup below needs a little care.

## Step 1: keep the config in the repository

If your nginx config only lives on the server, copy it into the project first:

```text
deploy/nginx/
├── nginx.conf
├── conf.d/
│   └── app.conf
└── snippets/
    └── security-headers.conf
```

The agent edits these files. The server gets them through your normal deploy, never by the agent typing into a production shell.

## Step 2: make the test runnable locally

Install nginx on your machine or in your CI image with the system package manager. Then write a small script so the agent always runs the check the same way. `deploy/nginx/check.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")"
nginx -t -q -e stderr -p "$PWD/" -c "$PWD/nginx.conf"
```

`-p` and `-c` point nginx at the repository copy instead of the system config. `-e stderr` keeps the error log out of `/var/log`, so the test doesn't fail just because your user can't write there. `-q` makes it print only errors, which keeps the output short for the agent.

Certificates: since `-t` opens referenced files, a production path like `/etc/letsencrypt/live/example.com/fullchain.pem` won't exist on your laptop. Keep the certificate paths in one small included file. Use one version for production and one for local checks that points at a throwaway self-signed pair in `deploy/nginx/test-certs/`. Then the check covers everything except the real certificate files.

Run it once yourself. It should print nothing and exit 0.

## Step 3: tell the agent the rules

Put this in your `CLAUDE.md`, `AGENTS.md` or whatever instruction file your editor reads:

```markdown
## nginx
- Config lives in deploy/nginx/. Edit only files there.
- After every change, run deploy/nginx/check.sh. A change is not done until it exits 0.
- Never run nginx -s, systemctl or any command against a live server.
- When you change a location or proxy rule, list the request paths it affects.
```

The last line is there because `nginx -t` checks that the config is valid, not that it does what you meant. The list of affected paths is what you review.

## Step 4: a real task

Say you want to move the API from `/api/` on the main site to a separate upstream and add caching headers for static assets. Prompt:

> In deploy/nginx/conf.d/app.conf, proxy /api/ to an upstream named api_backend at 127.0.0.1:8081, passing Host, X-Real-IP and X-Forwarded-For/Proto. Add long cache headers for /assets/ only. Run the check script. Then list example request paths and which block handles each.

A good result has three parts: the diff, a passing check, and a table like:

| Request | Handled by |
|---|---|
| `/api/users` | `location /api/` → api_backend |
| `/assets/app.3f9c.js` | `location /assets/` (cached) |
| `/about` | `location /` (app) |

That table is where you catch the classic mistakes. A trailing slash on `proxy_pass` changes how the path is passed to the upstream, and an overlapping `location` can win in ways you didn't expect. If the table looks wrong, ask the agent to explain the matching order for that path before it changes anything.

## Step 5: see the whole effective config

When includes pile up, it gets hard to know what the server will actually run. `-T` prints every file nginx loads:

```bash
nginx -T -p "$PWD/" -c "$PWD/nginx.conf" -e stderr > /tmp/nginx-effective.conf
```

Ask the agent to read that file instead of guessing from the separate pieces:

> Read /tmp/nginx-effective.conf. Is any header set twice, any location shadowed by another, or any server block missing the security headers snippet?

This catches things a syntax check can't, like a header snippet included in one `server` block but forgotten in the other.

## Step 6: you do the reload

Deploy the files the way you always do. On the server, run the same test against the real config first, then reload:

```bash
sudo nginx -t && sudo nginx -s reload
```

The `&&` matters: if the test fails, the reload never runs and the old config keeps serving. (If your system manages nginx through a service manager, use its reload command after the test instead.) Then check a couple of the paths from the agent's table with `curl -I`.

## Put the check in CI too

Add the same script to your CI pipeline, so a config change that doesn't pass `nginx -t` can't be merged even if someone skips the local step:

```yaml
- name: nginx config test
  run: |
    sudo apt-get update && sudo apt-get install -y nginx
    deploy/nginx/check.sh
```

## Why this works

The agent is fast at writing nginx blocks and slow at noticing it got one wrong. `nginx -t` closes that gap for syntax and missing files, and the path table closes it for meaning. You keep the reload. Nothing the agent writes can reach live traffic without passing a test it can't argue with, and a review of what each path will do.

If you'd rather do this kind of work in a window than a terminal, see how to [use an AI code editor without living in the terminal](https://www.ninjabuilder.app/blog/claude-code-without-terminal).
