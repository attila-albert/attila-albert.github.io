---
layout: default
title: "How to use Claude Code in long sessions: what survives /compact, and when to /clear instead"
description: "Long Claude Code sessions have a familiar arc. The first hour is sharp. Somewhere in the second hour the agent forgets a decision you made early on, or re-"
---

# How to use Claude Code in long sessions: what survives /compact, and when to /clear instead

*By Tomás Herrera, NBT*

Long Claude Code sessions have a familiar arc. The first hour is sharp. Somewhere in the second hour the agent forgets a decision you made early on, or re-reads a file it already knew, or ignores a rule it followed perfectly before. Usually what happened is compaction: the conversation filled the context window and was summarised to make room.

Compaction isn't a bug, and you can steer it. The trick is knowing what it keeps and what it drops. This guide is built on two official pages, "Explore the context window" and "Manage costs effectively" (code.claude.com/docs, both checked 6 December 2026). For the basics of the tool itself, start with our guide on [how to use Claude Code](https://www.ninjabuilder.app/blog/what-is-claude-code).

## What compaction does

When a session approaches its auto-compact window, Claude Code replaces the conversation history with a structured summary, so a long conversation doesn't end your session. You can also run it yourself with `/compact`. Either way, the same thing happens: the back-and-forth becomes a summary, and some things are reloaded fresh from disk.

## What comes back, and what doesn't

This is the part worth memorising. According to the context window page:

**Reloaded or kept after compaction:**

- The system prompt and your output style.
- The project-root `CLAUDE.md` and rules without `paths:` frontmatter, re-injected from disk.
- Auto memory, re-injected from disk.
- The plan Claude wrote in plan mode, re-injected from disk.
- Up to five files Claude read or edited, most recently modified first. A file over 5,000 tokens comes back as a path reference without its content.
- Skills you invoked, capped at 5,000 tokens per skill and 25,000 tokens in total, with the oldest dropped first.
- Background commands and background subagents keep running, and Claude is reminded which ones are still going.

**Summarised away:**

- Everything you and Claude said: decisions, rejected ideas, the reason you chose approach B.
- Path-scoped rules and nested `CLAUDE.md` files from subfolders. They load again on demand the next time Claude touches a matching file.
- Context that hooks added earlier.

So when Claude "forgets" after compaction, it's usually one of three things: a decision that only lived in conversation, a rule from a nested file that hasn't reloaded yet, or a file that wasn't among the five re-read.

## Five habits that make compaction work for you

### 1. Put lasting decisions on disk

Anything that must survive belongs in a file that gets re-injected. A project rule goes in the root `CLAUDE.md`. A plan for the current task goes through plan mode, because the written plan comes back after compaction. A decision like "we're keeping the old API for mobile" can go into a short notes file you ask Claude to update as you go.

The docs make the same point about rules: if a rule must persist across compaction, drop its `paths:` frontmatter or move it to the project-root `CLAUDE.md`.

### 2. Compact on purpose, with a focus

The automatic pass guesses what matters. You know better. Before a long new stretch of work, run `/compact` with instructions:

```text
/compact focus on the payment retry bug: the cause we found, the files involved, and the test that reproduces it
```

The docs describe this exactly: the summary keeps what you choose instead of what the automatic pass guesses is important.

For finer control, `/rewind` lets you pick a message and choose **Summarize from here** or **Summarize up to here**, compacting only part of the conversation.

### 3. Clear between unrelated tasks

Compaction is for continuing. When you're switching to something unrelated, `/clear` is better. The docs explain why: old conversation crowds out the files you need next and costs tokens on every message.

There's a cost angle too. The costs page notes that `/compact` reads the conversation it summarises, so compacting a large context is itself a large request, while `/clear` costs nothing. If you don't need the history, don't pay to summarise it.

Before clearing, the costs page suggests running `/rename` so you can find the session again later with `/resume`.

### 4. Keep big reads out of your main session

Test output, logs and documentation pages fill the context fast and push useful history toward compaction. The docs recommend delegating those to a subagent, so the verbose output stays in the subagent's own context and only a summary comes back:

```text
use a subagent to run the full test suite and report only the failing tests with their error lines
```

The subagent's requests still count toward your usage, so for simple jobs like this the docs suggest choosing a smaller model in the subagent's configuration.

### 5. Look before you guess

Run `/context` for a live breakdown of what's using the window, with optimisation suggestions. It also shows which `CLAUDE.md` and auto memory files loaded. If a rule seems to have vanished, `/context` tells you whether it's actually there.

## Adjusting when compaction happens

If compaction feels too early or too late, `/autocompact` sets how full the context window gets before the automatic pass runs, for example `/autocompact 500k`. The default threshold depends on your model. If you need more room rather than a shorter conversation, the docs list models with a 1 million token context window and explain how to choose one.

## Why this matters for your bill

On an API key or cloud provider, the costs page says unexpectedly high spend usually traces back to long sessions that were never cleared, or to Opus left as the default model. Clearing between tasks and focused compaction are the two cheapest habits to adopt. For plan-by-plan costs, see our guide to [Claude Code pricing](https://www.ninjabuilder.app/blog/claude-code-pricing).

## A routine for a long working day

1. Start each task with a fresh session or after `/clear`.
2. Use plan mode for anything non-trivial, so the plan survives compaction.
3. Send test runs and log digging to a subagent.
4. Before switching focus within the same task, run `/compact` with a one-line focus.
5. When the task is done, `/rename` it, then `/clear`.

Work this way and compaction stops being the moment Claude "forgets". It becomes a checkpoint you chose, with the parts you care about kept.
