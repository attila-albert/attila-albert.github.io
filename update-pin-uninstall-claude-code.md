---
layout: default
title: "After you install Claude Code: updates, release channels, pinning a version and a clean uninstall"
description: "Every guide shows you how to install Claude Code. Few explain what happens next. How does it update, and when? Can you stay a week behind the newest releas"
---

# After you install Claude Code: updates, release channels, pinning a version and a clean uninstall

*By Daniel Okafor, NBT*

Every guide shows you how to install Claude Code. Few explain what happens next. How does it update, and when? Can you stay a week behind the newest release? How do you get back to a version that worked yesterday? How do you remove it completely? This page answers those four questions for each install method. Everything here comes from Anthropic's official setup documentation, read on 6 December 2026.

## First: which install do you have?

Update behaviour depends entirely on how you installed it, so check that first:

| Install method | Updates by itself? | Channel chosen by |
|---|---|---|
| Native installer (`install.sh` / `install.ps1` / `install.cmd`) | Yes, in the background | `autoUpdatesChannel` setting |
| Homebrew | No (opt-in available) | Cask name |
| WinGet | No (opt-in available) | n/a |
| apt / dnf / apk | No | Repository URL |
| npm global | Yes, if the npm folder is writable | `autoUpdatesChannel` setting |

Not sure? Run `claude doctor`. It prints read-only diagnostics without starting a session: install health, settings-file errors, warnings with suggested fixes, and the result of the last update attempt.

## How auto-updates work on a native install

Claude Code checks for updates when it starts and from time to time while it runs. Updates download in the background and take effect the next time you start it. Nothing changes under a running session.

On macOS and Linux, the native installer manages `~/.local/bin/claude` as a symlink into `~/.local/share/claude/versions/`. That folder matters later, when you want to roll back.

## Release channels: latest or stable

There are two channels:

- **`latest`** (the default): new versions as soon as they ship.
- **`stable`**: a version that's typically about a week old, skipping releases with major regressions.

On a native install, set it with `/config` → **Auto-update channel**, or in `~/.claude/settings.json`:

```json
{
  "autoUpdatesChannel": "stable"
}
```

Choosing `stable` on a native install can move you *down*, because stable is usually older than what you have. To avoid that, pin a minimum version in the same edit. That's the next section.

On Homebrew, the cask name is the channel: `claude-code` follows stable and `claude-code@latest` follows latest. On apt, dnf and apk, the repository URL decides it: `.../apt/stable` or `.../apt/latest`, and the same pattern for rpm and apk.

One trade-off to know: a newly launched model can need a newer Claude Code than stable serves. If you want a new model on day one, use latest.

## Pin a minimum version (switch to stable without going backwards)

Run `claude --version`, then set `minimumVersion` to that number along with the channel:

```json
{
  "autoUpdatesChannel": "stable",
  "minimumVersion": "2.1.323"
}
```

You stay on that version until stable catches up with it. The easier route: in `/config`, switch the channel to stable and choose the option to stay on your current version, and Claude Code fills in the number. Switching back to latest in `/config` clears the minimum.

For organizations, `minimumVersion` in managed settings sets a floor that user and project settings can't override. To make Claude Code refuse to start outside a range altogether, managed settings have `requiredMinimumVersion` and `requiredMaximumVersion`.

## Turn auto-updates off, or block updates completely

Two environment variables, set in the `env` block of `settings.json`:

```json
{
  "env": {
    "DISABLE_AUTOUPDATER": "1"
  }
}
```

- `DISABLE_AUTOUPDATER` stops only the background check. `claude update` and `claude install` still work when you run them.
- `DISABLE_UPDATES` blocks every update path, including manual ones. It's meant for when you distribute Claude Code yourself.

Check it worked: `claude doctor` should show `Auto-updates` as `disabled (set by env: DISABLE_AUTOUPDATER)`.

## Update by hand

On a native install:

```bash
claude update
```

It prints a line ending in `to version <new version>`, or `Claude Code is up to date (<version>)`. On package managers, use their own commands: `brew upgrade claude-code` (or `claude-code@latest`), `winget upgrade Anthropic.ClaudeCode`, or your Linux package manager. Homebrew keeps old versions on disk, so run `brew cleanup` now and then.

To have Claude Code run the Homebrew or WinGet upgrade for you, set `CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE` to `1`. The docs note a known issue: Claude Code may announce an update before the package manager has it. If the upgrade fails, wait and try again.

## Roll back to a specific version

Bad release? The native installer takes a version number:

```bash
# macOS, Linux, WSL
curl -fsSL https://claude.ai/install.sh | bash -s 2.1.89
```

```powershell
# Windows PowerShell
& ([scriptblock]::Create((irm https://claude.ai/install.ps1))) 2.1.89
```

The same argument also accepts `latest` or `stable`, and whatever you pass at install time becomes your default channel. Confirm with `claude --version`. Then stop auto-update from moving you forward again straight away: pin with `minimumVersion` and the stable channel, or set `DISABLE_AUTOUPDATER` until a fixed release is out.

## Uninstall cleanly

Remove the program first, by install method:

```bash
# Native (macOS, Linux, WSL)
rm -f ~/.local/bin/claude
rm -rf ~/.local/share/claude

# Homebrew
brew uninstall --cask claude-code        # or claude-code@latest

# npm
npm uninstall -g @anthropic-ai/claude-code
```

On Windows: `winget uninstall Anthropic.ClaudeCode`, or for a native install, delete `%USERPROFILE%\.local\bin\claude.exe` and the `%USERPROFILE%\.local\share\claude` folder. For apt, dnf and apk, remove the package *and* the repository file and key the setup added.

Then, only if you want a truly clean slate, remove the configuration. This deletes your settings, allowed tools, MCP server setups and session history:

```bash
rm -rf ~/.claude
rm ~/.claude.json
# per project, from the project folder:
rm -rf .claude
rm -f .mcp.json
```

Two gotchas:

- The VS Code extension, the JetBrains plugin and the Desktop app also write to `~/.claude/`. If any of them is still installed, the folder comes back the next time it runs.
- If `claude` still runs after all this, you have a second installation or an old shell alias. Check every method in the table above.

## Starting from scratch?

If you haven't installed it yet, our step-by-step guide shows how to [install Claude Code](https://www.ninjabuilder.app/install-claude-code) on Mac, Windows and Linux, with fixes for the common errors. Disclosure: we make Ninja Builder, a desktop app that runs Claude and other coding agents. It installs and updates itself in one fixed place on your computer, and your chats and settings sit in a separate folder that updates never touch.
