---
layout: default
title: "What is Claude Code reading before you type anything? The start-up context, measured with /context, and how to trim it"
description: "Open Claude Code in a project, type 'hi', and the model already knows a surprising amount: your project's rules, your personal preferences, the names of yo"
---

# What is Claude Code reading before you type anything? The start-up context, measured with /context, and how to trim it

*By Tomás Herrera, NBT*

Open Claude Code in a project, type "hi", and the model already knows a surprising amount: your project's rules, your personal preferences, the names of your tools, the skills you've installed. None of that appeared on screen. It was loaded quietly before your first message.

Knowing what goes in there explains a lot of everyday behaviour. It's why Claude follows a rule you wrote months ago, why a session with ten MCP servers feels sluggish, and why a one-word question can still use a noticeable slice of your plan. This guide walks through the start-up context piece by piece, shows how to measure your own with `/context`, and lists the changes that make the biggest difference. It uses Anthropic's "Explore the context window" and "Manage costs effectively" pages, both read on 6 December 2026. If you're new to the tool itself, start with our explainer on [what is Claude Code](https://www.ninjabuilder.app/blog/what-is-claude-code).

## The context window in one paragraph

Anthropic's definition: the context window "holds everything Claude knows about your session: your instructions, the files it reads, its own responses, and content that never appears in your terminal." Every request sends that whole bundle again. The prompt cache makes the repeated part cheaper, but the costs page is blunt about it: token costs scale with context size. So what's in the bundle from the very first message matters on every message after.

## What loads before your first prompt

The docs list what enters context before you type anything:

1. **The system prompt.** Claude Code's own instructions about how to work, use tools and talk to you. You don't control its size.
2. **Environment info.** A short block of facts about where Claude Code is running.
3. **CLAUDE.md files.** Your personal `~/.claude/CLAUDE.md` and the project's CLAUDE.md. AGENTS.md files can load in place of CLAUDE.md.
4. **Auto memory.** Notes Claude Code saved for itself in earlier sessions (`MEMORY.md`).
5. **MCP tool names.** Only the names and server instructions, not the full definitions. The costs page explains that MCP tool definitions are deferred by default, so full definitions only load when Claude uses a specific tool.
6. **Skill descriptions.** The short description of each installed skill, so Claude knows when to use one. The skill's full text loads only when it's invoked.
7. **Extras you added.** An output style, or text from `--append-system-prompt`, if you use them.

The docs include an illustrative session to give a sense of scale. Treat these as examples, not your numbers: system prompt 4,200 tokens, auto memory 680, environment info 280, MCP tool names 120, skill descriptions 450, personal CLAUDE.md 320, project CLAUDE.md 1,800. About 7,850 tokens before a single word from you.

Notice which items are yours to change: CLAUDE.md, auto memory, MCP servers and skills. In a real project, those are usually what grows.

## What loads as Claude works

After your first prompt, more arrives on its own:

- **Every file Claude reads.** In the example, a single source file costs 1,100 to 2,400 tokens.
- **Path-scoped rules.** Rule files with `paths:` in their frontmatter load automatically when Claude touches a matching file.
- **Nested CLAUDE.md files** in subfolders, loaded when Claude reads or edits a file there.
- **Hook output**, such as a formatter's message after each edit.
- **Command output**, such as a test run.

The example session reaches about 22,000 tokens after one prompt and one follow-up. That's why a long session gets more expensive per message even when your messages stay short.

## Measure your own: /context

Run `/context` at any point in a session. According to the commands reference, it shows current context usage as a coloured grid, broken down by category, with suggestions for context-heavy tools, memory bloat and capacity warnings. The context window page adds that it shows which CLAUDE.md and auto memory files loaded. Run `/context all` to expand the per-item breakdown.

A useful habit: run `/context` once in a fresh session in each project you use often. That's your baseline, the cost of saying hello. Then run it again after a typical task to see what the work itself added.

When reading the result, look for:

- **A large memory files slice.** Usually a CLAUDE.md that has grown into a wiki.
- **Many MCP tools.** Each server adds tool names and instructions, even when it's deferred.
- **Skills you don't recognise.** Plugins can bring many skills, and each description sits in every session.

## Trim it: four changes that pay off

**1. Keep CLAUDE.md short and move workflows into skills.** The costs page recommends keeping CLAUDE.md under 200 lines. It explains why: CLAUDE.md loads at session start, so detailed instructions for things like PR reviews or database migrations sit in context even when you're doing something unrelated. Skills load only when invoked. Move "how we do releases" into a skill and keep "run tests with `make test`" in CLAUDE.md.

**2. Scope rules to the files they're about.** A rule file about API conventions with `paths:` frontmatter loads only when Claude touches API files. One caveat from the docs: path-scoped rules and nested CLAUDE.md files get summarised away when the conversation compacts, and only reload when Claude touches a matching file again. A rule that must always apply belongs in the project-root CLAUDE.md.

**3. Turn off MCP servers you aren't using.** Run `/mcp` to see your servers and disable the ones this project doesn't need. The costs page also notes that command-line tools like `gh`, `aws` or `gcloud` are more context-efficient than MCP servers, because they add no per-tool listing at all.

**4. Look at auto memory now and then.** `/memory` opens your CLAUDE.md files and lets you view auto memory entries. Delete notes that are out of date. Stale memory costs tokens, and it can also steer Claude wrong.

## Habits for the context that builds up during work

- **`/clear` between unrelated tasks.** The old conversation otherwise rides along with every new message. `/rename` the session first if you might come back to it.
- **Send big reads to a subagent.** A subagent works in its own context window, and only its summary comes back to yours.
- **Compact with a focus** before a long new task: `/compact focus on the auth bug fix`.

## Seeing it at a glance

Disclosure: we make Ninja Builder, a desktop app that runs Claude Code. Its message box has a Context chip that fills from the left as the conversation grows, and you can set an auto-compact limit in Settings › General › Speed & cost.

In the terminal, `/context` gives you the same picture in more detail. Either way, the start-up context is the part of every conversation you write once and pay for every time. Ten minutes trimming it is among the best-value setup work you can do.
