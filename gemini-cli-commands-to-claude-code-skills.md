---
layout: default
title: "Gemini CLI vs Claude Code custom commands: port your TOML commands to skills"
description: "If you've used Gemini CLI for a while, you probably have a folder of custom commands: `/git:commit`, `/review`, `/changelog`, small prompts you run every d"
---

# Gemini CLI vs Claude Code custom commands: port your TOML commands to skills

*By Elena Novak, NBT*

If you've used Gemini CLI for a while, you probably have a folder of custom commands: `/git:commit`, `/review`, `/changelog`, small prompts you run every day. Moving to Claude Code, or using both side by side, means rewriting them. The two formats look different but map onto each other closely, with one difference that can bite you: how shell commands inside a command get approved.

This guide puts the two formats side by side and ports three real examples. Sources: the custom commands page in the official Gemini CLI repository on GitHub and the skills page on code.claude.com, both read on 6 December 2026.

## The formats at a glance

| | Gemini CLI | Claude Code |
|---|---|---|
| File format | TOML (`.toml`) | Markdown with YAML frontmatter |
| Personal commands | `~/.gemini/commands/` | `~/.claude/skills/<name>/SKILL.md` (or the older `~/.claude/commands/<name>.md`) |
| Project commands | `<project>/.gemini/commands/` | `.claude/skills/<name>/SKILL.md` (or `.claude/commands/<name>.md`) |
| Same name in user and project | The project command wins | The personal skill wins |
| Namespaces | `git/commit.toml` → `/git:commit` | `.claude/commands/git/commit.md` → `/git:commit` |
| The prompt | `prompt = """..."""` | The Markdown body |
| Description | `description = "..."` | `description:` in frontmatter |
| Arguments | `{{args}}` | `$ARGUMENTS`, `$0`, `$1`, or named `$name` |
| Shell output in prompt | `!{command}` | `` !`command` `` |
| File content in prompt | `@{path}` | Ask Claude to read the file, or `` !`cat path` `` |
| Reload | `/commands reload` | Watches skill folders for changes |

Look at the name-clash row: it's reversed. If you keep a personal `/deploy` and a project overrides it, Gemini runs the project's version and Claude Code runs yours. Teams that rely on a project command overriding personal ones should rename personal commands when they port them.

A note on the Claude Code side: the docs say custom commands "have been merged into skills". Files in `.claude/commands/` keep working, and that layout gives you the same `/folder:name` namespacing Gemini uses. A skill folder (`.claude/skills/<name>/SKILL.md`) is the newer format and can hold supporting files such as scripts.

## The difference that matters: shell commands

In **Gemini CLI**, when a command contains `!{...}`, the CLI shows a dialog with the exact command it's about to run and asks you to confirm. Arguments placed inside `!{...}` are shell-escaped automatically.

In **Claude Code**, `` !`...` `` lines run before Claude sees the skill, and the docs say they "never prompt for permission while the skill renders". Instead, each one is checked against your permission rules. Outside auto mode, if the check returns anything other than allow, the skill invocation aborts.

So a ported command that worked in Gemini can fail in Claude Code with a permission error the first time. The fix is to pre-approve exactly the commands the skill needs, with `allowed-tools` in its frontmatter:

```yaml
allowed-tools: Bash(git diff *)
```

Keep that list narrow. It's a pre-approval, so it should name the specific commands, not `Bash(*)`.

## Example 1: commit message from staged changes

**Gemini CLI** (`.gemini/commands/git/commit.toml`), from the Gemini docs:

````toml
description = "Generates a Git commit message based on staged changes."
prompt = """
Please generate a Conventional Commit message based on the following git diff:
```diff
!{git diff --staged}
```
"""
````

**Claude Code** (`.claude/commands/git/commit.md`, so it stays `/git:commit`):

````markdown
---
description: Generate a Conventional Commit message from staged changes
allowed-tools: Bash(git diff *)
disable-model-invocation: true
---
Write a Conventional Commit message for this staged diff. Output only the message.

```diff
!`git diff --staged`
```
````

`disable-model-invocation: true` means only you can run it; Claude won't decide to on its own. That's what you want for anything that acts on your repo.

## Example 2: a fix command with arguments

**Gemini CLI** (`git/fix.toml`):

```toml
description = "Generates a fix for a given issue."
prompt = "Please provide a code fix for the issue described here: {{args}}."
```

**Claude Code** (`.claude/commands/git/fix.md`):

```markdown
---
description: Propose a code fix for the issue described
argument-hint: [issue description]
---
Propose a code fix for the issue described here: $ARGUMENTS
```

`argument-hint` shows in autocomplete so you remember what to pass. If you need separate arguments, Claude Code also has `$0`, `$1` (shell-style quoting, so `/fix "button misaligned" header` gives `$0` = `button misaligned`), or named arguments declared with `arguments: [issue, file]` and used as `$issue` and `$file`.

One behaviour to know: in Gemini, a prompt without `{{args}}` gets the whole command you typed appended after two newlines. In Claude Code, when no placeholder receives the arguments, they're appended as `ARGUMENTS: <value>`. Either way the model sees them; the explicit placeholder is clearer.

## Example 3: review against a guide file

**Gemini CLI** (`review.toml`) injects a file with `@{...}`:

```toml
description = "Reviews the provided context using a best practice guide."
prompt = """
You are an expert code reviewer.
Your task is to review {{args}}.
Use the following best practices when providing your review:
@{docs/best-practices.md}
"""
```

**Claude Code** has no `@{}` in skills. The simplest port is to tell Claude to read the file, which it can do with its own tools:

```markdown
---
description: Review files against docs/best-practices.md
argument-hint: [files]
---
Review $ARGUMENTS. First read docs/best-practices.md and apply it.
Report each issue with file, line, the rule it breaks and a fix.
```

Don't name this one `review`: Claude Code already has `/review`, an alias of the bundled `/code-review`, and the docs say your own skill replaces a built-in command of the same name in a local terminal session. Call it something like `/style-review` so you keep both.

## Porting checklist

1. Make the folder: `.claude/commands/` to keep Gemini-style namespaces, or `.claude/skills/<name>/` for new ones.
2. `prompt` becomes the body; `description` moves to frontmatter.
3. `{{args}}` becomes `$ARGUMENTS`.
4. `!{cmd}` becomes `` !`cmd` ``, and add a narrow `allowed-tools` entry for each.
5. `@{file}` becomes "read this file first" in the instructions.
6. Add `disable-model-invocation: true` to anything with side effects.
7. Check for clashes with built-in names like `/review`.
8. Run each one once and fix any permission errors.

## Keep your context file too

Commands aren't the only thing to move. Gemini CLI reads project instructions from `GEMINI.md`, and Claude Code reads `CLAUDE.md`. Disclosure: we make Ninja Builder, a desktop app that runs Claude Code. It reads rule files made for other AI tools, including `GEMINI.md`, `AGENTS.md` and Cursor rules, and follows them like CLAUDE.md, so a project you set up for Gemini keeps its rules.

For how the two tools compare beyond commands, on access, cost, setup and MCP, see our guide to [Gemini CLI vs Claude Code](https://www.ninjabuilder.app/blog/gemini-cli-vs-claude-code).
