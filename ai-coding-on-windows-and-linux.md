---
layout: default
title: AI coding on Windows and Linux, not just the Mac
---

# AI coding on Windows and Linux, not just the Mac

A lot of AI coding advice quietly assumes a Mac. Most of it carries over, but Windows and Linux have a few traps that cost hours if you do not know them.

## Windows

- **Line endings.** Set `git config --global core.autocrlf input` or add a `.gitattributes` with `* text=auto eol=lf`. Agents writing LF files into a CRLF repo create noisy diffs.
- **Shell.** Agents often write bash commands. Either work in WSL, or tell the agent in your instructions file: "Shell is PowerShell; use PowerShell syntax."
- **Paths.** Backslashes and spaces in paths break naive scripts. Ask for path handling through the language's path library, never string concatenation.
- **File locks.** Windows locks open files; a dev server can block a rename or delete. Stop it first.
- **Long paths.** Enable long path support if `node_modules` gets deep.

## Linux

- **Permissions.** Scripts need `chmod +x`. Agents forget, then "fix" it with `sudo`. Add "never use sudo" to your rules.
- **Packages.** Say which distribution you use so the agent picks `apt`, `dnf` or `pacman` correctly.
- **File watchers.** Large projects can hit the inotify limit; raise `fs.inotify.max_user_watches`.
- **Case sensitivity.** `Button.tsx` and `button.tsx` are different files. Code written on a Mac can break here.

## Cross-platform habits

- Put the OS and shell at the top of your instructions file.
- Use npm scripts (or a Makefile) for common commands so the agent calls the same thing everywhere.
- Run CI on all three systems if you ship to all three.

[Ninja Builder](https://ninjabuilder.app) runs on Mac, Windows and Linux with the same agents, playbooks and preview on each.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
