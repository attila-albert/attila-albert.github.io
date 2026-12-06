---
layout: default
title: "Claude Code MCP without the context bloat: tool search, output limits and alwaysLoad, explained"
description: "Adding MCP servers to Claude Code is easy. After the fifth or sixth, people start asking two questions. Does every server I add make every message more exp"
---

# Claude Code MCP without the context bloat: tool search, output limits and alwaysLoad, explained

*By Elena Novak, NBT*

Adding MCP servers to Claude Code is easy. After the fifth or sixth, people start asking two questions. Does every server I add make every message more expensive? And what happens when a tool returns a huge result, like a full database schema or a ten-thousand-line log?

Claude Code answers both with a set of defaults that most people never see: tool search, output limits, and a per-server `alwaysLoad` switch. Knowing how they work tells you when to leave them alone and when to change them. For adding and removing servers, see our [Claude Code MCP](https://www.ninjabuilder.app/blog/claude-code-mcp) guide. For the wider topic, see [how to reduce token usage when coding with AI](https://www.ninjabuilder.app/blog/reduce-ai-coding-token-usage). The details below come from the Claude Code MCP reference, fetched on 6 December 2026.

## Why MCP servers used to cost context

Each MCP tool comes with a definition: a name, a description and a schema for its inputs. To call a tool, the model needs that definition. The simple approach puts every definition from every connected server into the context at the start of a session. With a few large servers, that can be thousands of tokens spent before you've typed a word, on every turn.

## Tool search: the default that fixes most of it

Tool search is on by default. With it, the docs say, only tool names and server instructions load at session start. The full definitions are deferred until Claude needs them, and it finds them through a `ToolSearch` tool. The practical effect, in the docs' words, is that adding more MCP servers has minimal impact on your context window. There's no fixed cap on tools per server. The real limit is your context budget.

Two conditions apply:

- It works on Claude Opus 4, Sonnet 4, Haiku 4.5 and later models. On earlier models every tool loads upfront, and you can't force tool search on for them.
- Some deployments can't use it. Microsoft Foundry deployments hosted on Azure reject it, and Claude Code then loads tools upfront automatically. Setting `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` also keeps it off.

Tool search also helps when a server fails. With it on, Claude Code tells Claude which server failed to connect and why, so Claude can tell you, instead of just never finding the tool. Without it, failed connections aren't reported to Claude at all.

## Tuning it with ENABLE_TOOL_SEARCH

The `ENABLE_TOOL_SEARCH` environment variable controls the behaviour:

- unset or `true`: all MCP tools deferred (the default)
- `auto`: tools load upfront while their definitions add up to less than 10% of the context window. Above that, tool search turns on.
- `auto:N`: the same with your own percentage, for example `auto:5`
- `false`: everything loads upfront

```bash
ENABLE_TOOL_SEARCH=auto:5 claude
```

You can also set it in the `env` block of `settings.json`.

When would you change the default? Mostly if you have a couple of small servers whose tools Claude uses on almost every turn, and the search step is costing you a round-trip each time. `auto` lets small setups load everything upfront and still protects you once you add a big server.

## alwaysLoad: exempt one server, or force one to stay deferred

A more precise tool is the per-server `alwaysLoad` field. Set it to `true` and that server's tools always load into context, whatever `ENABLE_TOOL_SEARCH` says:

```json
{
  "mcpServers": {
    "core-tools": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "alwaysLoad": true
    }
  }
}
```

The docs add two warnings. Every upfront tool takes context you could otherwise use for the conversation, so save this for a few tools Claude needs on every turn. And `alwaysLoad: true` makes startup wait for that server's tools, up to the standard 5-second connect timeout, unless a cached tool list is available.

The opposite is useful too. Some server authors mark particular tools to load upfront. If you'd rather keep all of a server's tools behind search, set `"alwaysLoad": false` on that server. That needs v2.1.287 or later.

## Output limits: what happens with a huge result

Tool search deals with definitions. Results are a separate problem. Here are the limits from the reference:

- **10,000 tokens**: the transcript viewer shows a warning when an MCP tool's output goes over this. It's a fixed threshold.
- **25,000 tokens**: the default maximum, which you can change with `MAX_MCP_OUTPUT_TOKENS`.
- **50,000 characters**: for a foreground call, a text result longer than this is saved to a file whatever its token count. Changing `MAX_MCP_OUTPUT_TOKENS` doesn't move this threshold.
- **16 MiB**: an HTTP or SSE response bigger than this stops being read and the request fails.

When a successful text result goes over the limit, nothing is lost. Claude Code saves it to a file in the session's `tool-results` folder and puts a short message with the file path into the conversation, so Claude can read just the parts it needs. That's usually what you want: a 200 KB log stays out of your context, and Claude can still search it.

Error results work differently. If a tool returns `isError: true` with very long text, Claude Code keeps about the first and last 5,000 characters and replaces the middle with a marker.

To raise the token ceiling for a session:

```bash
export MAX_MCP_OUTPUT_TOKENS=50000
claude
```

Raise it only if you've seen Claude repeatedly open saved result files to get at content it needed all along. Otherwise the default saves you tokens.

## If you build the server: declare big results per tool

Server authors have a better option than asking every user to change an environment variable. In the tool's `tools/list` entry, set `_meta["anthropic/maxResultSizeChars"]`:

```json
{
  "name": "get_schema",
  "description": "Returns the full database schema",
  "_meta": { "anthropic/maxResultSizeChars": 200000 }
}
```

Claude Code raises that tool's threshold to the value you set, up to a hard ceiling of 500,000 characters. It applies to text content regardless of `MAX_MCP_OUTPUT_TOKENS`. Image results still count against the token limit. For your own servers, paginating big responses is still the better design. It keeps you well under the 16 MiB response limit too.

## A quick audit for your setup

1. Run `/mcp` and look at the tool count next to each server. Disable servers you haven't used this week instead of removing them.
2. Leave tool search on unless you have a specific reason to change it.
3. Use `alwaysLoad: true` for one or two small servers at most.
4. Check whether saved tool-result files show up often in your sessions. If they hold content Claude always needs, fix the tool, not the global limit.

Seeing the numbers helps. Disclosure: we make Ninja Builder, a desktop app that runs Claude for you. Its Settings › MCPs page shows "~N tokens per chat" next to each connection, an estimate of what that connection adds to every message, so you can see which one to switch off.
