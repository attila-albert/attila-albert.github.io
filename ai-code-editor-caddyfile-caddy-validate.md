---
layout: default
title: "Let an AI code editor write your Caddyfile, then check it with caddy fmt and caddy validate"
description: "Caddy is a popular web server for small projects because it gets HTTPS certificates on its own and its config file, the Caddyfile, is short. Short doesn't "
---

# Let an AI code editor write your Caddyfile, then check it with caddy fmt and caddy validate

*By Priya Raman, NBT*

Caddy is a popular web server for small projects because it gets HTTPS certificates on its own and its config file, the Caddyfile, is short. Short doesn't mean hard to get wrong. A misplaced brace, a directive in the wrong block, or a path matcher that doesn't match what you think it does, and the site either won't start or quietly serves the wrong thing.

An AI code editor is good at writing Caddyfiles from a plain description. It's also good at fixing them, if it can see what's wrong. Caddy ships with the commands that show it. This guide sets up a loop: the editor writes the file, Caddy checks it, the editor fixes what Caddy reports, and you only look at it when the checks pass.

## Step 1: Describe the site, not the syntax

Start with what the server needs to do:

```text
Write a Caddyfile for example.com:
- www.example.com redirects to example.com permanently;
- /api/* is proxied to the app on localhost:3000;
- everything else serves static files from /srv/site, with
  index.html as fallback for client-side routes;
- gzip and zstd compression;
- access logs to /var/log/caddy/example.log.
Explain each block in a comment.
```

Ask for comments. They make it easy to check that each block does what you asked.

## Step 2: Format it with caddy fmt

The Caddy command-line docs describe `caddy fmt` as formatting or prettifying a Caddyfile. It prints the result to stdout unless you pass `--overwrite`, it can show a `--diff`, and it exits with code 1 if the file isn't already formatted.

```bash
caddy fmt --diff Caddyfile
caddy fmt --overwrite Caddyfile
```

Formatting isn't cosmetic. A file where indentation doesn't match the braces is one where it's easy to misread which block a directive is in. Formatting first makes the structure honest before you check what it means.

## Step 3: See what Caddy understood, with caddy adapt

The Caddyfile is converted to Caddy's native JSON before it runs. `caddy adapt` shows that JSON:

```bash
caddy adapt --config Caddyfile --pretty
```

This is the most useful command for catching "it parses, but it doesn't do what I meant". Ask the editor to read the adapted JSON and confirm, route by route, that requests go where you described in Step 1. For example: is the `/api/*` route checked before the static file server, or after? The JSON shows the order Caddy will really use.

Adapt also prints warnings, such as a Caddyfile that isn't formatted. Have the editor treat any warning as something to fix.

## Step 4: Validate it properly with caddy validate

```bash
caddy validate --config Caddyfile
```

According to the docs, `caddy validate` goes further than adapting: it loads and provisions all the modules as if starting the server, but doesn't start it. That catches errors that only appear at load time, such as an unknown directive from a plugin your Caddy build doesn't include, or a bad value in a module's settings. The docs note that because modules are provisioned for real, it's best run in an environment like the one the config will run in, so run it on the server or in the same container image.

Now give the editor the loop:

```text
Run: caddy fmt --overwrite Caddyfile && caddy validate --config Caddyfile
If validate fails, read the error, fix the smallest thing, and run both
again. Stop when it passes or after 3 attempts, and show me the final
file and what you changed each time.
```

The attempt limit matters. Without it, an editor that misunderstands an error can keep rewriting the file in circles.

## Step 5: Test behaviour, not just validity

A valid config can still be wrong. Write a few requests that prove each rule:

```bash
curl -sI https://www.example.com/ | grep -i -E '^(HTTP|location)'
curl -s  https://example.com/api/health
curl -sI https://example.com/some/client/route | head -1
curl -sI -H 'Accept-Encoding: zstd' https://example.com/ | grep -i content-encoding
```

You expect: a permanent redirect with a `Location` to `https://example.com/`; the app's health response; a 200 for a client-side route (served by the `index.html` fallback); and a compressed response. Run these against a staging host first, or locally with a test hostname.

Ask the editor to save these as a small `check-caddy.sh` script, so you rerun the same checks after every change.

## Step 6: Reload safely

On a running server, don't restart. Reload:

```bash
caddy reload --config /etc/caddy/Caddyfile
```

A reload applies the new config without dropping connections, and if the new config fails to load, Caddy keeps running the old one. Still, run `caddy validate` before reloading. It's one command and it turns a failed reload into a non-event.

If Caddy runs as a systemd service, `systemctl reload caddy` does the same through the service.

## Step 7: Put the checks in CI

If the Caddyfile lives in your repo, add both commands to CI so a broken file can't be merged:

```yaml
- name: Check Caddyfile
  run: |
    caddy fmt Caddyfile > /dev/null
    caddy validate --config Caddyfile
```

`caddy fmt` exits with 1 when the file needs formatting, so the step fails on an unformatted file. If your Caddyfile uses plugins, run CI with the same Caddy build you deploy, or `validate` will report the plugin's directives as unknown.

## Mistakes the checks catch

- A directive placed outside any site block.
- `reverse_proxy` pointing at a port typo'd in one place but not another.
- A matcher name defined in one site block and used in another.
- A plugin directive used without the plugin in the build.

## Mistakes only your tests catch

- `/api` (without `/*`) only matching the exact path.
- The static file server answering before the API route because of order.
- A redirect that drops the path.

The pattern is the same for any config file: let the editor write, let the tool check, and keep a few behaviour tests you trust. If you're choosing an AI code editor for this kind of server work, this list of [AI code editor options beyond Cursor](https://www.ninjabuilder.app/blog/cursor-alternatives) compares the main ones.
