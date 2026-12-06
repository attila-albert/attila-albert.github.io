---
layout: default
title: "Let an AI code editor write your HAProxy config, then prove it with haproxy -c"
description: "HAProxy configs look simple until one line is in the wrong section. An AI code editor can draft a working load balancer config in seconds: frontends, backe"
---

# Let an AI code editor write your HAProxy config, then prove it with haproxy -c

*By Priya Raman, NBT*

HAProxy configs look simple until one line is in the wrong section. An AI code editor can draft a working load balancer config in seconds: frontends, backends, health checks, TLS. What it can't do is know whether the HAProxy version on your server accepts every keyword it chose, or whether traffic goes where you expect.

The fix is a loop you can run on every change: let the editor write, let HAProxy check, then test behaviour with a few real requests. Here's that loop step by step.

## Step 1: Describe the setup, not the syntax

Give the editor the facts it needs and let it choose the directives:

```text
Write /etc/haproxy/haproxy.cfg for HAProxy 2.8 (check: haproxy -v).
- Listen on 80 and 443. Redirect 80 to HTTPS.
- TLS cert at /etc/haproxy/certs/site.pem.
- /api/* goes to backend api (10.0.0.11:8080, 10.0.0.12:8080), round robin.
- Everything else goes to backend web (10.0.0.21:3000).
- Health check GET /healthz on both backends.
- Timeouts: connect 5s, client 30s, server 30s.
- Comment each section in one line.
```

Including the version matters. Directives and defaults change between releases, and the editor can't see your server.

## Step 2: Read the draft for structure

A reasonable draft:

```haproxy
global
    log stdout format raw local0
    maxconn 4096

defaults
    mode http
    log global
    option httplog
    timeout connect 5s
    timeout client 30s
    timeout server 30s

# public entry: redirect plain HTTP, terminate TLS
frontend public
    bind :80
    bind :443 ssl crt /etc/haproxy/certs/site.pem
    http-request redirect scheme https code 301 unless { ssl_fc }
    acl is_api path_beg /api/
    use_backend api if is_api
    default_backend web

# API servers, health-checked
backend api
    balance roundrobin
    option httpchk
    http-check send meth GET uri /healthz
    server api1 10.0.0.11:8080 check
    server api2 10.0.0.12:8080 check

# web app
backend web
    option httpchk
    http-check send meth GET uri /healthz
    server web1 10.0.0.21:3000 check
```

Before running anything, check the shape: global settings in `global`, shared defaults in `defaults`, routing in the frontend, servers in backends. Then check the routing rule against your intent. `path_beg /api/` matches `/api/users` but not `/api` itself; decide whether that's what you want.

## Step 3: Validate with haproxy -c

`haproxy -c` checks the configuration and exits before binding to any port. Exit status zero means the config is valid; non-zero means it isn't, and warnings are reported too:

```bash
haproxy -c -f /etc/haproxy/haproxy.cfg
echo "exit: $?"
```

Run it on the server or in a container with the same HAProxy version, since that's the version whose rules count. Paste the full output back into the editor if it fails:

```text
haproxy -c failed with this output. Fix only what it reports,
keep everything else unchanged, and explain each change in one line.
```

"Fix only what it reports" keeps the editor from rewriting a working file while chasing one error.

## Step 4: Treat warnings as work

A config can pass with warnings, for example about a missing timeout or a deprecated keyword. Warnings are often next year's errors after an upgrade. Ask the editor to clear them too, and run `-c` again until the output is clean.

If you keep the config in a repository, a quick way to check without a server is the official container image, matching your server's version tag:

```bash
docker run --rm -v "$PWD/haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro" \
  haproxy:2.8 haproxy -c -f /usr/local/etc/haproxy/haproxy.cfg
```

The cert path won't exist in that container, so mount a test certificate at the same path or the check will fail on the bind line.

## Step 5: Test behaviour, not just syntax

A valid config can still route wrongly. Write down four requests and what should happen, then run them against a staging host:

```bash
curl -sI http://staging.example.com/          | head -n 3   # expect 301 to https
curl -sk https://staging.example.com/         -o /dev/null -w "%{http_code}\n"
curl -sk https://staging.example.com/api/ping -o /dev/null -w "%{http_code}\n"
curl -sk https://staging.example.com/api      -o /dev/null -w "%{http_code}\n"
```

The last line is the edge case from step 2. To confirm which backend served each request, have each app return its own name in a header, or read HAProxy's log, which records the backend and server for every request with `option httplog`.

Then stop one API server and repeat the API request. Health checks should mark it down, and requests should still succeed from the other.

## Step 6: Reload without dropping connections

Always validate before reloading, so a bad file never reaches the running process:

```bash
haproxy -c -f /etc/haproxy/haproxy.cfg && sudo systemctl reload haproxy
```

The `&&` means the reload only happens if the check passes. Most distribution packages run the same check in their reload step, but making it explicit costs nothing.

## Step 7: Put the check in CI

If the config lives in Git, run the container check from step 4 on every pull request. A failed check blocks the merge, and the AI code editor's next suggestion gets the same treatment as a human's.

## The pattern

The same three layers work for any server config: the editor writes it, the tool that will load it validates it, and a short list of requests proves the behaviour. HAProxy gives you the middle layer for free with `-c`.

If you're comparing tools for this kind of infrastructure work, this overview on [choosing an AI code editor](https://www.ninjabuilder.app/blog/cursor-alternatives) covers the main options.

## Checklist

1. State version, ports, paths and backends in the prompt.
2. Read the sections and the routing rules yourself.
3. `haproxy -c -f` with the server's version; paste failures back.
4. Clear warnings, not just errors.
5. Test routing, redirects and a downed server with curl.
6. Reload only after a passing check; run the check in CI.
