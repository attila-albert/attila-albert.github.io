---
layout: default
title: "Claude Code MCP for Sentry: let the agent read your production errors, scoped to one project"
description: "The slowest part of fixing a production bug is often not the fix. It's the hand-off: open Sentry, find the issue, copy the stack trace, copy the breadcrumb"
---

# Claude Code MCP for Sentry: let the agent read your production errors, scoped to one project

*By Priya Raman, NBT*

The slowest part of fixing a production bug is often not the fix. It's the hand-off: open Sentry, find the issue, copy the stack trace, copy the breadcrumbs, paste them into the chat, explain which release it started in. By the time the agent sees it, half the context has been trimmed away to fit.

Sentry runs an MCP server, so Claude Code can read that information itself. This piece sets it up, scoped to a single project so the agent sees only what it needs, and then gives a routine for turning a Sentry issue into a tested fix.

## What you get

Sentry describes its MCP server as a way to search errors, analyse performance, triage issues, read documentation and manage projects. In practice, for day-to-day debugging, the useful part is simple: you can say "look at the newest unresolved issue in this project" and the agent can fetch the issue, its stack trace and its details without you copying anything.

## Step 1: add the server, scoped to one project

Sentry's MCP page gives the base address as `https://mcp.sentry.dev/mcp` and this command for Claude Code:

```bash
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp/{organizationSlug}/{projectSlug}
```

Replace `{organizationSlug}` and `{projectSlug}` with your own, which you can read from the address bar when you open the project in Sentry. For example:

```bash
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp/acme/web-frontend
```

Scoping it this way is worth doing even if you could connect to the whole organisation. Sentry's page says that when the connection is scoped, tools default to that organisation and project and unnecessary discovery tools are hidden. That means fewer tools in the agent's context and less chance of it wandering into an unrelated project.

If you work on several services, add one scoped server per project with different names (`sentry-web`, `sentry-api`) rather than one server for everything.

## Step 2: sign in

Sentry's page says all connections use OAuth. Start Claude Code and run:

```
/mcp
```

Pick the Sentry server and follow the sign-in in your browser. You sign in as yourself, so the agent sees what your Sentry account can see, within the project you scoped.

If you use self-hosted Sentry, the page describes a local option through the Sentry CLI instead: log in with `sentry auth login --url https://sentry.example.com`, then set `SENTRY_HOST` in the server's environment.

## Step 3: decide who can share it

`claude mcp add` without a scope option adds the server just for you, in this project. If your team should all have it, add it with `--scope project`, which writes it to `.mcp.json` in the repo. Because Sentry uses OAuth, there's no key in that file to leak; each teammate signs in with their own account.

## Step 4: turn on the routine

Here's a prompt that works well once the server is connected. It keeps the agent honest about what it found and forces a reproduction before a fix:

> Using the Sentry server, find the unresolved issue with the most events in the last 24 hours. Summarise it: the error message, the top frames of the stack trace that are in our code (not libraries), the release it first appeared in, and how many users it affects. Then find the code those frames point to in this repo. Don't change anything yet. Tell me what you think causes it and how confident you are.

Read the summary before going on. Two things to check:

1. **Do the frames match your code?** If the release in Sentry is older than your current branch, line numbers may have moved. Ask the agent to compare against the tagged release if you have one.
2. **Is the explanation backed by the trace?** "The user object is null at line 84 because the session expired" is checkable. "Probably a race condition" without evidence isn't.

## Step 5: reproduce, then fix

> Write a failing test that reproduces this error using the inputs suggested by the stack trace and the issue details. Run it and show me that it fails with the same error. Then fix the code, run the test again and the full test suite, and show me the output.

The failing test is the bridge between "Sentry says this happened" and "we know we fixed it". Without it, the agent can make a change that looks plausible and passes every existing test while the real bug stays.

## Step 6: close the loop

After the fix ships, go back to the issue in Sentry and check that new events stop for the release that contains the fix. Whether you let the agent change the issue's status through MCP is a team choice. Many teams prefer the agent to read issues and a person to resolve them, so the status in Sentry always reflects a human decision.

## Keep the context small

Every MCP server you connect adds to what Claude Code has to keep track of, and its tool results take space in the conversation. Claude Code's cost docs note that MCP tool definitions are deferred by default, so only tool names and server instructions enter context until a tool is used, and that you can turn off servers you aren't using from `/mcp`. The same page points out that a CLI such as `sentry-cli` adds no per-tool listing at all, so for one-off lookups you may not need the server. For a regular debugging routine, a scoped server is usually worth it.

A practical habit: ask for summaries, not dumps. "Give me the top five frames in our code" costs far less context than "show me the full event JSON".

## Privacy

Production errors can contain user data: email addresses in messages, IDs in URLs, request bodies in breadcrumbs. Whatever the agent reads goes into the conversation with the model. Check your Sentry project's data scrubbing settings before connecting, and agree as a team which projects are fine to connect.

For the basics of adding, listing and removing servers, and fixing the usual connection problems, see our guide to [Claude Code MCP: add, list and remove servers](https://www.ninjabuilder.app/blog/claude-code-mcp).

*Sources, checked 2026-12-06: Sentry, "Sentry MCP" (mcp.sentry.dev: server address, Claude Code command, OAuth, scoped connections, self-hosted via the Sentry CLI); Claude Code docs, "Manage costs effectively" (deferred MCP tool definitions, /mcp, CLI tools vs MCP).*
