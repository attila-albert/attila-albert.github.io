---
layout: default
title: "Claude Code on Windows: error-message lookup table"
description: "Find the Claude Code install, PATH or WSL error you're seeing on Windows, its cause, and the one-line fix."
---

# Claude Code on Windows: an error-message lookup table

Most Claude Code problems on Windows come down to one of three things: the wrong shell, the wrong PATH, or WSL doing something WSL does. The fix is usually one line, once you know which problem you have. This page is organised the way you'll actually use it: find the message you're seeing, read the cause, apply the fix.

Everything below comes from Anthropic's setup and installation troubleshooting docs at code.claude.com, checked on 6 December 2026.

## First decision: native Windows or WSL?

| Option | Needs | Sandboxing | Use it for |
|---|---|---|---|
| Native Windows | Nothing extra; Git for Windows optional | Not supported | Windows-native projects and tools |
| WSL 2 | WSL 2 enabled | Supported | Linux toolchains, sandboxed command execution |
| WSL 1 | WSL 1 enabled | Not supported | Only if WSL 2 is unavailable |

Requirements: Windows 10 1809 or later (or Windows Server 2019+), 64-bit. You don't need to run the installer as Administrator.

Native installs:

```powershell
# PowerShell
irm https://claude.ai/install.ps1 | iex
```

```bat
:: CMD
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

Or `winget install Anthropic.ClaudeCode`. WinGet installs don't update themselves; run `winget upgrade Anthropic.ClaudeCode` now and then. In WSL, open your distribution and run the Linux installer there, not from PowerShell.

How to tell which shell you're in: PowerShell's prompt starts with `PS C:\`, CMD's starts with `C:\`.

## Install errors

| You see | Cause | Fix |
|---|---|---|
| `'irm' is not recognized` | You're in CMD and ran the PowerShell command | Open PowerShell and rerun, or use the CMD installer above |
| `The token '&&' is not a valid statement separator` | You're in PowerShell and ran the CMD command | Use `irm https://claude.ai/install.ps1 \| iex` |
| `A parameter cannot be found that matches parameter name 'fsSL'` | You ran the Mac/Linux `curl ... \| bash` line in PowerShell, where `curl` is an alias for `Invoke-WebRequest` | Use the PowerShell installer |
| `'bash' is not recognized` | You ran the Mac/Linux installer on Windows | Use the PowerShell installer |
| The script's text prints instead of installing | You ran only the download half (`irm ...` without `\| iex`) | Run the full line |
| `The process cannot access the file ... being used by another process` | A previous install is still running, or antivirus is scanning the download | Close other installer windows, then `Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\downloads"` and rerun |
| `Claude Code does not support 32-bit Windows` on a 64-bit PC | You opened "Windows PowerShell (x86)" | Check with `[Environment]::Is64BitOperatingSystem`; if `True`, reopen plain "Windows PowerShell" |
| `running scripts is disabled on this system` (names `npm.ps1` or `claude.ps1`) | PowerShell's execution policy blocks npm's `.ps1` launchers | `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`, or call `claude.cmd`, or switch to the PowerShell installer (it installs a binary, not a script) |

After any fix, open a new terminal and run `claude --version`.

## After install: "it won't start"

| You see | Cause | Fix |
|---|---|---|
| `'claude' is not recognized` right after an update | The updater renamed the old `claude.exe` aside and the swap didn't finish | Restore the newest backup (below), or rerun the installer |
| Typing `claude` opens the Claude Desktop app | An older Claude Desktop registered a `Claude.exe` that wins on PATH | Update Claude Desktop |
| `Claude Code on Windows requires either Git for Windows (for bash) or PowerShell` | Neither shell was found | Add `C:\Windows\System32\WindowsPowerShell\v1.0\` to PATH, install PowerShell 7, or install Git for Windows with "Add to PATH" |
| Git is installed but Claude Code ignores Git Bash | Git is in an unusual location | Set `CLAUDE_CODE_GIT_BASH_PATH` (below) |

Restore the backup after a failed update:

```powershell
Get-ChildItem "$env:USERPROFILE\.local\bin\claude.exe.old.*" |
  Sort-Object Name | Select-Object -Last 1 |
  Rename-Item -NewName claude.exe
```

Point Claude Code at Git Bash in `settings.json` (find your Git with `where.exe git`):

```json
{
  "env": {
    "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe"
  }
}
```

The file must be named `bash.exe`, `sh.exe`, `bash` or `sh`. Pointing it at `git-bash.exe` (the launcher) is silently ignored. Without Git for Windows, Claude Code uses its PowerShell tool for commands instead, which is fine for Windows-native projects.

## WSL errors

| You see | Cause | Fix |
|---|---|---|
| `cannot execute binary file: Exec format error` | You're on WSL 1, which can't load the current native binary | Convert: `wsl --set-version <DistroName> 2` |
| `exec: node: not found` (npm installs) | WSL is using the Windows Node.js | `which node`: a `/mnt/c/` path is Windows. Install Node inside Linux (package manager or nvm) |
| npm reports a platform mismatch | npm thinks it's on Windows | `npm config set os linux`, then reinstall; don't use `sudo` |
| Search finds fewer matches than expected | Cross-filesystem reads under `/mnt/c/` are slow | Move the project to the Linux side (`/home/...`) |
| Login: no browser opens, or `localhost` connection error | WSL2 networking | At the login prompt press `c` to copy the URL, sign in on Windows, paste the code back. Or `export BROWSER="/mnt/c/Program Files/Google/Chrome/Application/chrome.exe"` |
| JetBrains says "No available IDEs detected" | WSL2 NAT or Windows Firewall blocks the IDE connection | Allow your WSL2 subnet through the firewall (below), or switch WSL2 to mirrored networking on Windows 11 22H2+ |

The firewall rule (PowerShell as Administrator; get your subnet from `hostname -I` inside WSL, first two numbers plus `.0.0/16`):

```powershell
New-NetFirewallRule -DisplayName "Allow WSL2 Internal Traffic" -Direction Inbound -Protocol TCP -Action Allow -RemoteAddress 172.21.0.0/16 -LocalAddress 172.21.0.0/16
```

If pasting the login code into the prompt does nothing in Windows Terminal, try right-click or `Shift+Insert`, or use `claude auth login`, which reads the code from standard input.

## When nothing in the table matches

Run `claude doctor` from your shell. It prints install health and settings-file validation errors without starting a session, which catches broken JSON in `settings.json` (strict JSON: no comments, no trailing commas).

For a start-to-finish setup guide rather than a lookup table, see our walkthrough of [Claude Code on Windows](https://www.ninjabuilder.app/blog/claude-code-on-windows).

We make Ninja Builder, a desktop app for Windows, macOS and Linux that runs Claude Code in a normal app window, for people who would rather not live in PowerShell. Everything above applies whether you use it or not.

*Ninja Builder Team*
