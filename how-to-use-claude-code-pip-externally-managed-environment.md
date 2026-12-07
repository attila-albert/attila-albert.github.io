---
layout: default
title: "How to use Claude Code when pip says 'externally-managed-environment': virtual environments, pipx and the flag to avoid"
description: "You ask Claude Code to add a Python library and run a script. It types `pip install requests`, and pip refuses:"
---

# How to use Claude Code when pip says "externally-managed-environment": virtual environments, pipx and the flag to avoid

*By Daniel Okafor, NBT*

You ask Claude Code to add a Python library and run a script. It types `pip install requests`, and pip refuses:

```
error: externally-managed-environment

× This environment is externally managed
╰─> To install Python packages system-wide, try apt install
    python3-xyz, where xyz is the package you are trying to
    install.
```

You'll see this on recent Debian and Ubuntu releases, on Python installed with Homebrew on a Mac, and on several other systems. It isn't a bug. The system Python belongs to the operating system or the package manager, and installing into it with pip can break tools that depend on it. Python's packaging rules (PEP 668) let a distribution mark its Python as "managed elsewhere", and pip respects that.

The error message even suggests a way around it, and an agent trying to finish its task may take it. This guide shows the right fix for each situation and how to tell Claude Code which one your project uses.

## Step 1: Don't reach for --break-system-packages

The error output mentions `--break-system-packages`. The name is honest. It installs into the system Python anyway, and a later system update can then overwrite your packages, or your packages can break a system tool. Treat it as off limits for project work. If Claude Code proposes it, say no and point it at the steps below. Better still, write that rule into your project's instructions (Step 6) so it never comes up.

## Step 2: For a project, use a virtual environment

A virtual environment is a private folder with its own Python and its own packages. Create one in the project:

```
python3 -m venv .venv
```

On Debian and Ubuntu, this can fail with a message that `ensurepip` isn't available. Install the venv package for your Python once (`sudo apt install python3-venv`, or the versioned name the message suggests) and try again.

Then either activate it:

```
source .venv/bin/activate      # macOS / Linux
pip install requests
```

or call its tools directly without activating, which is more reliable for an agent because each command may run in a fresh shell:

```
.venv/bin/python -m pip install requests
.venv/bin/python script.py
```

Add `.venv/` to `.gitignore`. Record the dependencies in `requirements.txt` or `pyproject.toml`, so the environment can be rebuilt anywhere.

## Step 3: If you use uv, let it manage the environment

`uv` is a fast tool that creates and uses project environments for you. If the project already has a `pyproject.toml` and a `uv.lock`, the commands are:

```
uv add requests
uv run script.py
```

`uv run` uses the project's environment automatically, so there's no activation step to forget. Pick either uv or plain venv for a project, not both, and say which in the instructions.

## Step 4: For command-line tools, use pipx

Sometimes you don't want a library for a project; you want a tool on your machine, such as `httpie`, `black` or `pre-commit`. Those go in their own isolated environments with `pipx`:

```
pipx install httpie
```

pipx puts each tool in its own environment and links the command onto your path. Install pipx itself with your system package manager (`apt install pipx` or `brew install pipx`), then run `pipx ensurepath` once. `uv tool install` does the same job if you use uv.

## Step 5: Check which Python is running

After switching to a virtual environment, a common follow-up error is `ModuleNotFoundError` for the package you just installed. That usually means the script ran with a different Python. Check:

```
which python3
python3 -c "import sys; print(sys.executable)"
```

If the path isn't inside `.venv`, the environment isn't active in that shell. Using `.venv/bin/python` explicitly avoids the question. In your editor, select the interpreter inside `.venv` too, so its error highlighting matches what runs.

## Step 6: Put the rule in CLAUDE.md

Claude Code reads `CLAUDE.md` at the start of a session. A few lines save the same conversation every time:

```
## Python
- Never install into the system Python. Never use --break-system-packages or sudo pip.
- This project uses a virtual environment in .venv.
- Install with: .venv/bin/python -m pip install <pkg>, then add it to requirements.txt.
- Run with: .venv/bin/python <script>.
- Command-line tools for my machine go through pipx; ask before installing one.
```

If you use uv, replace the install and run lines with `uv add` and `uv run`. This is the core habit in [how to use Claude Code with Python on a modern Linux or Mac](https://www.ninjabuilder.app/blog/what-is-claude-code): give it the project's real commands, and it stops improvising.

## Step 7: Make the environment rebuildable

Finally, check that a fresh clone can get back to a working state with one or two commands. Delete the environment and rebuild it:

```
rm -rf .venv
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python script.py
```

If that works, so will CI, a teammate's laptop and a new Claude Code session. Put those lines in the README under "Setup".

## When the system package really is the right answer

There are cases where `apt install python3-requests` is the right call: a script that's part of the system itself, or a server where you want the operating system's security updates to cover the library. That's a decision to make on purpose, for that machine, not a workaround for a project's missing environment.

## Quick checklist

- "externally-managed-environment" means the system Python is protected; leave it alone.
- Never use `--break-system-packages` or `sudo pip` for project work.
- Project libraries: `python3 -m venv .venv` and `.venv/bin/python -m pip install`.
- Projects on uv: `uv add` and `uv run`.
- Command-line tools: `pipx install`.
- `ModuleNotFoundError` afterwards: check `sys.executable`.
- Write the commands into `CLAUDE.md` and test a clean rebuild.

The error looks like an obstacle, but it's protecting the machine. Once the project has its own environment and Claude Code knows the commands, it never shows up again.
