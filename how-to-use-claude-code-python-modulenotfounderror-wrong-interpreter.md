---
layout: default
title: "How to use Claude Code when Python says 'ModuleNotFoundError' for a package you just installed"
description: "It's one of the most common loops in Python work with an agent. Claude Code runs `pip install requests`, pip says 'Successfully installed', and the next co"
---

# How to use Claude Code when Python says "ModuleNotFoundError" for a package you just installed

*By Daniel Okafor, NBT*

It's one of the most common loops in Python work with an agent. Claude Code runs `pip install requests`, pip says "Successfully installed", and the next command fails:

```
ModuleNotFoundError: No module named 'requests'
```

So the agent installs it again. And again. The package is installed, just not into the Python that runs your script. Most machines have several Pythons: the system one, one from Homebrew or the Microsoft Store, one from pyenv, and a virtual environment per project. `pip` and `python` can quietly point to different ones.

This guide shows how to set up a project so Claude Code always uses the same interpreter, and how to diagnose the mismatch in one step when it happens.

## Step 1: Ask Python which Python it is

Run these in the project folder, or ask Claude Code to run them and show you the output:

```bash
which -a python python3 pip pip3        # macOS / Linux
python -c "import sys; print(sys.executable); print(sys.prefix)"
python -m pip --version
```

On Windows PowerShell, use `where.exe python` and `py -0p` to list installed versions.

`sys.executable` is the interpreter that runs your code. `python -m pip --version` prints the folder pip installs into. If they don't match, that's your bug. The fix is never "install again". It's "install into the right one".

## Step 2: Create one virtual environment per project

A virtual environment gives the project its own interpreter and packages:

```bash
python3 -m venv .venv
```

Then add `.venv/` to `.gitignore`. You don't strictly need to "activate" it. You can call its interpreter directly, which works the same in every shell, including the non-interactive shells an agent uses:

```bash
.venv/bin/python -m pip install -r requirements.txt   # macOS / Linux
.venv\Scripts\python -m pip install -r requirements.txt   # Windows
```

This matters with Claude Code. Each command the agent runs may start in a fresh shell, so an `activate` you ran by hand in your own terminal doesn't carry over to the agent's commands. Calling `.venv/bin/python` explicitly removes the guesswork.

## Step 3: Always use `python -m pip`, never bare `pip`

`pip` is a separate script that belongs to whichever Python installed it. `python -m pip` runs pip as a module of the exact interpreter you named. So:

```bash
.venv/bin/python -m pip install httpx
.venv/bin/python app.py
```

Same interpreter for both, every time. This one habit fixes most "installed but not found" reports.

## Step 4: Write the rule into CLAUDE.md

Claude Code reads CLAUDE.md at the start of a session, so this is where a project-wide rule belongs:

```markdown
## Python
- Interpreter: `.venv/bin/python` (Windows: `.venv\Scripts\python`). Never use system python or bare `pip`.
- Install: `.venv/bin/python -m pip install <pkg>`, then add it to requirements.txt.
- Run tests: `.venv/bin/python -m pytest -q`.
- If you see ModuleNotFoundError, print `sys.executable` before installing anything.
```

The last line is the important one. It turns an install loop into a single diagnostic step.

If you use `uv` or Poetry, write their commands instead (`uv run pytest`, `poetry run pytest`). Both run inside the project's environment automatically, which avoids the mismatch entirely. Pick one tool and say so.

## Step 5: Watch for the shebang trap

Scripts that start with:

```python
#!/usr/bin/env python3
```

run with whatever `python3` comes first on the PATH, which may not be your virtual environment when the agent runs `./script.py`. Either call scripts as `.venv/bin/python script.py`, or have Claude Code add a small check at the top of entry points during development:

```python
import sys
if ".venv" not in sys.prefix:
    sys.exit(f"Run me with the project venv, not {sys.executable}")
```

Remove it, or make it a warning, before you ship the script to others.

## Step 6: Check the module name, too

Not every ModuleNotFoundError is an interpreter problem. A few classic name mismatches:

| You import | You install |
|---|---|
| `cv2` | `opencv-python` |
| `PIL` | `pillow` |
| `yaml` | `pyyaml` |
| `sklearn` | `scikit-learn` |
| `dotenv` | `python-dotenv` |

And a local file can shadow a real package. A file named `requests.py` or `random.py` in your project gets imported instead of the library, which leads to confusing errors such as "module has no attribute get". Ask the agent to check for files that share a name with an imported package.

## Step 7: Make the editor agree

If your editor runs a different interpreter than the agent, you'll see red squiggles for modules that run fine, or the reverse. In VS Code, run **Python: Select Interpreter** and pick `.venv`. For JetBrains IDEs, set the project interpreter to the same folder. Now you, the editor and Claude Code all use one Python.

## Step 8: Use plan mode for environment changes

Rebuilding an environment touches many files. If things are truly tangled, for example several half-made venvs, ask Claude Code to plan first: "In plan mode, list every Python environment in this project folder and which one each script and config uses. Propose one clean setup. Don't delete anything yet." Review the plan, then let it carry it out.

New to the tool? This walkthrough of [how to use Claude Code from the first prompt](https://www.ninjabuilder.app/blog/what-is-claude-code) covers CLAUDE.md, permissions and plan mode in more depth.

## Checklist

- `sys.executable` and `python -m pip --version` must point to the same place.
- One `.venv` per project, called by path.
- `python -m pip`, never bare `pip`.
- The interpreter rule lives in CLAUDE.md.
- Check package-vs-import names and shadowing files.
- Point your editor at the same interpreter.
