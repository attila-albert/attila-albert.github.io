---
layout: default
title: "How to use Claude Code to fix a CORS error without opening your API to every website"
description: "Your front end calls your API and the browser console says something like 'has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is pres"
---

# How to use Claude Code to fix a CORS error without opening your API to every website

*By Daniel Okafor, NBT*

Your front end calls your API and the browser console says something like "has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present". You paste that into a coding agent and ask it to fix it. The quickest "fix" it can find is one line: allow every origin. The error goes away. So does a protection you probably wanted.

This guide shows how to use Claude Code on a CORS error in a way that ends with a narrow, correct fix: reproduce the failure outside the browser, plan before editing, apply rules you chose, and verify with the same commands. The CORS behaviour described here follows MDN's CORS guide.

## Step 1: Know what CORS is actually doing

A few facts change how you read the error:

- **The browser enforces CORS, not your server.** Your server still receives the request and may act on it. The browser just decides whether the page's JavaScript may read the response. That's why CORS is not a replacement for authentication or CSRF protection.
- **Some requests send a preflight first.** MDN lists the conditions for a "simple" request: method `GET`, `HEAD` or `POST`; only safelisted headers; and a `Content-Type` of `application/x-www-form-urlencoded`, `multipart/form-data` or `text/plain`. Anything else, including `Content-Type: application/json` or an `Authorization` header, makes the browser send an `OPTIONS` request first and wait for permission.
- **Cookies change the rules.** With credentials (cookies or HTTP auth), the server must name an explicit origin. MDN says the `*` wildcard is not allowed for `Access-Control-Allow-Origin` in that case, and the server must also send `Access-Control-Allow-Credentials: true`.

So "add `*`" either breaks again as soon as cookies are involved, or works only because nothing private is being protected.

## Step 2: Reproduce it with curl

Give Claude Code something it can run rather than a screenshot. Copy the failing request's details from the browser's Network tab, then reproduce the preflight:

```bash
curl -si -X OPTIONS https://api.example.com/orders \
  -H 'Origin: https://app.example.com' \
  -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: content-type, authorization' \
  | sed -n '1,20p'
```

Look at the status and the `Access-Control-*` headers in the reply. Common findings:

- The `OPTIONS` request returns `401` or `404` because auth middleware or routing runs before CORS handling.
- `Access-Control-Allow-Headers` doesn't include `authorization` or `content-type`.
- The origin doesn't match exactly: `http` vs `https`, a missing port, `www` vs no `www`, or a trailing slash in a config value.

## Step 3: Ask for a plan, not an edit

Start Claude Code in plan mode so it reads and proposes without changing files:

```bash
claude --permission-mode plan
```

Then give it the evidence and the rules:

> The browser blocks POST /orders from https://app.example.com with this console message: [paste]. Here is the curl preflight and its response: [paste]. Find where CORS is configured and why the preflight fails. Propose a fix that follows these rules:
> - Allowed origins come from an environment variable list. No `*`, and never reflect whatever Origin the request sends.
> - Credentials are allowed only for those origins.
> - OPTIONS requests are answered before authentication middleware runs.
> - Responses that echo a specific origin also send `Vary: Origin`.
> - Allowed methods and headers are listed explicitly.
> Show the plan and the files you'd change.

Two of those rules prevent the most common bad fixes. "Never reflect the Origin" stops code that copies any request's `Origin` header into the response, which is the same as allowing every site while looking stricter. And MDN notes that when a server returns a specific origin rather than `*`, it should send `Vary: Origin` so caches don't hand one site's response to another.

Read the plan. If it says "set origin to true" or "allow all origins in development", ask what that does in production before approving.

## Step 4: Consider not needing CORS at all

Sometimes the best fix is avoiding the cross-origin call. If the front end and API belong to the same app, you can serve them from one origin: a dev-server proxy during development, and a reverse proxy rule (for example `/api` on the same domain) in production. Ask Claude Code to list both options with what changes in each environment. Same-origin requests don't need any CORS headers.

## Step 5: Apply, then verify with the same commands

Once the plan looks right, let Claude Code make the change, then rerun Step 2. You want:

- `204` or `200` for the `OPTIONS` request.
- `Access-Control-Allow-Origin: https://app.example.com` (the exact origin, not `*`).
- `Access-Control-Allow-Credentials: true` if you use cookies.
- `Access-Control-Allow-Methods` and `Access-Control-Allow-Headers` covering what the browser asked for.
- `Vary: Origin`.

Then test the refusal. Send the same preflight with `-H 'Origin: https://evil.example'`. The response must not include that origin in `Access-Control-Allow-Origin`. This is the test that catches a reflected-origin bug, so ask Claude Code to add it to the automated tests too.

Optionally, add `Access-Control-Max-Age` so browsers can cache the preflight result. MDN notes the default is 5 seconds and browsers cap large values, so a value like 600 is a sensible start.

## Step 6: Finish in the browser

The real check is the page itself. Reload the front end, perform the action, and confirm the console is clean and the Network tab shows the `OPTIONS` and the real request both succeeding. If you have a staging and production domain, make sure both are in the allowed list in the right environment, and that `localhost` is only in the development list.

## A checklist to keep

- Reproduce with curl first; paste output, not screenshots.
- Plan mode before edits.
- Explicit origins from config, no `*` with credentials, no reflection.
- OPTIONS handled before auth.
- `Vary: Origin` with specific origins.
- A test that a foreign origin is refused.

The pattern here (evidence first, plan, rules, verify with the same commands) works for far more than CORS. If you're new to the tool, our introduction covers [how to use Claude Code](https://www.ninjabuilder.app/blog/what-is-claude-code) day to day, from first session to reviewing its changes.
