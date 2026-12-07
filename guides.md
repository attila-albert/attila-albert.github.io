---
layout: default
title: Guides on building apps with AI coding agents
permalink: /guides.html
---

# Guides on building apps with AI coding agents

Short, practical notes from building [Ninja Builder](https://ninjabuilder.app), a desktop app (Mac, Windows, Linux) that runs the AI subscription you already have, with agents that plan, build and check.

## Getting started

- [How to use Claude Code with git stash: get back changes that "disappeared" and stop the agent hiding work](how-to-use-claude-code-git-stash-changes-disappeared.html)
- [Your AI code editor wrote a .env file and the value comes out wrong: fix quotes, spaces, # and multi-line keys](ai-code-editor-env-file-quotes-spaces-hash-multiline-values.html)
- [How to use Claude Code when Git says "You are in 'detached HEAD' state": keep the commits and get back on a branch](how-to-use-claude-code-detached-head-commits-lost.html)
- [Your AI code editor left a trailing comma and npm says "Unexpected token": fix JSON vs JSONC config files](ai-code-editor-json-trailing-commas-comments-unexpected-token.html)
- [How to use Claude Code to connect a local project to a new GitHub repo when Git says "refusing to merge unrelated histories"](how-to-use-claude-code-refusing-to-merge-unrelated-histories.html)
- [Your AI code editor wrote a Makefile and make says "missing separator": fix tabs, .PHONY and shell quirks](ai-code-editor-makefile-missing-separator-tabs.html)
- [How to use Claude Code when "@/lib/db" works in the editor but fails at runtime: fix TypeScript path aliases](how-to-use-claude-code-typescript-path-aliases-cannot-find-module.html)
- [Your AI code editor added it to .gitignore, and Git still tracks it: fix ignore rules step by step](ai-code-editor-gitignore-not-ignoring-tracked-files.html)
- [Let an AI code editor write your YAML, then catch the "Norway problem" with yamllint](ai-code-editor-yaml-gotchas-yamllint.html)
- [How to use Claude Code when Python says "ModuleNotFoundError" for a package you just installed](how-to-use-claude-code-python-modulenotfounderror-wrong-interpreter.html)
- [Let an AI code editor write your HAProxy config, then prove it with haproxy -c](ai-code-editor-haproxy-config-check.html)
- [How to use Claude Code with a justfile: one list of project commands for you and the agent](how-to-use-claude-code-justfile-task-runner.html)
- [Let an AI code editor write your Caddyfile, then check it with caddy fmt and caddy validate](ai-code-editor-caddyfile-caddy-validate.html)
- [How to use Claude Code to debug a Docker container that exits right after it starts](how-to-use-claude-code-container-exits-immediately.html)
- [Let an AI code editor write your OpenAPI file, then make Spectral check it](ai-code-editor-openapi-spec-spectral-lint.html)
- [How to use Claude Code to get an app ready for translation, without breaking every screen](how-to-use-claude-code-prepare-app-for-translation.html)
- [An AI code editor can write your docker-compose.yml: make it prove the services start in the right order](ai-code-editor-docker-compose-healthchecks.html)
- [How to use Claude Code to fix a CORS error without opening your API to every website](how-to-use-claude-code-fix-a-cors-error.html)
- [An AI code editor can write your Prometheus alerts: make promtool prove they fire](ai-code-editor-prometheus-alerts-promtool.html)
- [How to use Claude Code to turn "we have backups" into a Postgres restore drill that proves it](how-to-use-claude-code-postgres-backup-restore-drill.html)
- [An AI code editor for SQL files: let the agent write the query, let SQLFluff hold it to your dialect](ai-code-editor-sql-migrations-sqlfluff.html)
- [How to use Claude Code to add webhook signature checks that actually verify something](how-to-use-claude-code-webhook-signature-verification.html)
- [An AI code editor for systemd units: let the agent write the service, let systemd-analyze check it](ai-code-editor-systemd-units-systemd-analyze.html)
- [How to use Claude Code to hunt a Node.js memory leak: reproduce, snapshot, compare, prove](how-to-use-claude-code-node-memory-leak.html)
- [An AI code editor for nginx configs: let the agent write the server blocks, and make nginx -t the judge before anything reloads](ai-code-editor-nginx-config-nginx-t.html)
- [How to use Claude Code to review a teammate's pull request locally, without touching your own branch](how-to-use-claude-code-review-a-teammates-pull-request.html)
- [Claude Code MCP for Sentry: let the agent read your production errors, scoped to one project](claude-code-mcp-sentry-production-errors.html)
- [An AI code editor for Ansible playbooks: let the agent write the tasks, and let ansible-lint and check mode judge them](ai-code-editor-ansible-lint-check-mode.html)
- [The best AI for coding schedules and time zones is one that tests the clock change: a routine with Python's zoneinfo](best-ai-for-coding-time-zones-dst-zoneinfo.html)
- [An AI code editor for Kubernetes manifests: let the agent write the YAML, and let kubeconform judge it](ai-code-editor-kubernetes-manifests-kubeconform.html)
- [AI coding tools and dependency upgrades: one package, one major version, one commit at a time](ai-coding-tools-dependency-upgrades-npm.html)
- [A Claude Code IDE setup for Neovim: claudecode.nvim, diffs you accept with :w, and the fixes when it won't connect](claude-code-ide-neovim-claudecode-nvim.html)
- [You installed Claude Code. Now sign in with the right account: subscriptions, Console, cloud and tokens, and which one wins](install-claude-code-sign-in-which-account.html)
- [Vibe coding a flashcard app that remembers what you got wrong: a first project, and the "due today" bug that hides until evening](vibe-coding-flashcard-app-spaced-repetition.html)
- [What is Claude Code reading before you type anything? The start-up context, measured with /context, and how to trim it](what-is-claude-code-reading-before-you-type.html)
- [Vibe coding a Pomodoro timer in one HTML file: a first project, and the background-tab bug almost everyone ships](vibe-coding-pomodoro-timer-background-tab.html)
- [An AI code editor for Terraform: let the agent write and plan infrastructure changes, and keep apply for yourself](ai-code-editor-terraform-plan-before-apply.html)
- [Vibe coding a website uptime checker that pings you on Discord: a first project that alerts once, not fifty times](vibe-coding-uptime-checker-discord-alerts.html)
- [Built a website with AI? Get the favicon right for browser tabs, phones and Google results](build-website-with-ai-favicon-and-app-icons.html)
- [Vibe coding a Telegram bot: a first project that runs on your laptop, keeps its token secret, and doesn't answer twice](vibe-coding-telegram-bot-first-project.html)
- [Vibe coding a photo-renaming script: a first Python project with a dry run, an undo file and no lost pictures](vibe-coding-photo-renamer-python-script.html)
- [Built a website with AI? Make your links look right when people share them: an Open Graph pass in five prompts](build-website-with-ai-open-graph-share-cards.html)
- [Vibe coding a personal budget tracker that keeps your data in the browser, and doesn't lose it](vibe-coding-budget-tracker-localstorage.html)
- [A Claude Code IDE without the IDE: a working setup for the desktop app's Code tab](claude-code-ide-desktop-app-code-tab.html)
- [An AI code editor that keeps working after you close the laptop: Claude Code cloud sessions with --cloud and --teleport](ai-code-editor-cloud-sessions-cloud-teleport.html)
- [Built a website with AI? Add a second language without confusing Google: a step-by-step hreflang guide](build-website-with-ai-second-language-hreflang.html)
- [A Cursor alternative that still lets you accept AI edits one change at a time](cursor-alternative-review-ai-edits-per-change.html)
- [Claude Code MCP without the context bloat: tool search, output limits and alwaysLoad, explained](claude-code-mcp-context-cost-tool-search.html)
- [How to use Claude Code in long sessions: what survives /compact, and when to /clear instead](how-to-use-claude-code-compaction.html)
- [Claude CLI on a remote server: sign in over SSH, keep sessions alive with tmux, and stay logged in](claude-cli-remote-server-ssh-tmux.html)
- [Gemini CLI vs Claude Code custom commands: port your TOML commands to skills](gemini-cli-commands-to-claude-code-skills.html)
- [How to use Claude Code's status line: see model, context and cost at a glance](claude-code-status-line.html)
- [Claude CLI sessions: continue, resume, name, branch and fork without losing work](claude-cli-sessions-resume-branch-fork.html)
- [After you install Claude Code: updates, release channels, pinning a version and a clean uninstall](update-pin-uninstall-claude-code.html)
- [Install Claude Code behind a corporate proxy](claude-code-corporate-proxy.html)
- [Host an AI-built website free on GitHub Pages with your own domain](github-pages-custom-domain.html)
- [Claude CLI cheat sheet: flags and slash commands](claude-cli-cheat-sheet.html)
- [Claude Code on Windows: error-message lookup table](claude-code-windows-errors.html)
- [Your first week with an AI coding agent: a day-by-day plan](first-week-with-a-coding-agent.html)
- [Memory for AI coding agents: what to save and what to forget](./)
- [How to split a big feature into agent-sized tasks](agent-sized-tasks.html)
- [Choosing an AI subscription for coding in 2026](choosing-an-ai-subscription-for-coding.html)
- [Writing a CLAUDE.md or AGENTS.md that agents actually follow](writing-agent-instructions.html)
- [When local AI models are enough for coding, and when they are not](when-local-models-are-enough.html)
- [AI coding on Windows and Linux, not just the Mac](ai-coding-on-windows-and-linux.html)

## Working day to day

- [Working faster with AI agents: interrupt, steer, resume](keyboard-shortcuts-for-ai-chats.html)
- [How to review an AI agent's diff in five minutes](reading-ai-diffs.html)
- [Good commit messages when an AI writes the code](ai-commit-messages.html)
- [Hitting your AI plan's usage limit mid-task: how to avoid it](usage-limits-and-ai-coding.html)
- [Plan first, build second: getting AI agents to think before they code](planning-before-building-with-ai.html)
- [How to ask an AI agent for a UI change and get exactly that change](asking-ai-for-ui-changes.html)
- [Building with a live preview next to your AI agent](live-preview-workflow.html)
- [Checkpoints and undo with AI coding agents](checkpoints-and-undo-with-ai-agents.html)
- [Fixing bugs with AI agents: cause first, then the fix](fixing-bugs-with-ai-agents.html)
- [Refactoring with AI agents: small steps, same behaviour](refactoring-with-ai-agents.html)
- [How to test code an AI agent wrote](testing-ai-written-code.html)
- [Updating dependencies with an AI agent](dependency-updates-with-ai.html)
- [Keeping an eye on your AI agents from your phone](agents-from-your-phone.html)

## Shipping

- [Letting an AI agent change your database safely](database-changes-with-ai.html)
- [How to keep secrets safe when AI agents write your code](keep-secrets-safe-with-ai-agents.html)
- [The one-page brief that gets an AI to build a decent landing page](landing-page-brief-for-ai.html)
- [Error messages in AI-built apps: short, human, useful](error-messages-ai-apps.html)
- [AI-built apps on mobile](ai-built-apps-on-mobile.html)
- [Pricing a small SaaS you built with AI](pricing-a-small-saas.html)

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app).*
