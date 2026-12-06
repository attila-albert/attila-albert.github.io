---
layout: default
title: "Vibe coding a photo-renaming script: a first Python project with a dry run, an undo file and no lost pictures"
description: "Most vibe coding tutorials build something with a screen: a landing page, a game, a to-do app. This one builds something with no screen at all, a small scr"
---

# Vibe coding a photo-renaming script: a first Python project with a dry run, an undo file and no lost pictures

*By Tomás Herrera, NBT*

Most vibe coding tutorials build something with a screen: a landing page, a game, a to-do app. This one builds something with no screen at all, a small script that sorts out a messy photo folder. It's a good first project for a different reason. It touches real files you care about, so it teaches the one habit vibe coders most often skip: **make it safe before you make it work.**

By the end you'll have a Python script that renames photos like `IMG_4031.JPG` to `2026-07-14_001.jpg`, shows you what it *would* do before doing it, refuses to overwrite anything, and writes an undo file. You type prompts; the agent writes the code.

If you're new to the idea, our explainer on [what is vibe coding](https://www.ninjabuilder.app/blog/what-is-vibe-coding) covers the basics. Python facts below come from the official `pathlib` documentation (docs.python.org), read on 6 December 2026.

## Before you start

- Python 3 installed (`python3 --version` should print a version).
- Any coding agent that can create and run files in a folder.
- **A copy of some photos in a test folder.** Not your real library. Make a folder called `test-photos`, copy in 20 pictures, and work only there until the end.

That last point is the whole lesson in miniature. You can't undo a bad rename on files you didn't copy.

## Prompt 1: Describe the job and the rules

```text
Write a Python script rename_photos.py. It takes a folder path. For every
.jpg, .jpeg, .png and .heic file in that folder (not subfolders), it renames
the file to DATE_NNN.ext, where DATE is the file's modified date as
YYYY-MM-DD, NNN is a 3-digit counter per date in name order, and ext is the
original extension in lowercase.

Rules:
- By default it only PRINTS what it would rename (old -> new). It renames
  only when I pass --apply.
- It must never overwrite an existing file. If a target name exists, skip
  that file and say so.
- Use only the standard library (pathlib, argparse).
```

The rules part is where the vibe coding happens. You aren't telling it how to code, only what must never go wrong. "Dry run by default" and "never overwrite" are the two rules that make this script safe to run on your real files later.

Why spell out "never overwrite"? Because Python's own documentation for `Path.rename()` says that on Unix, if the target exists and is a file, it "will be replaced silently". On Windows the same call raises `FileExistsError` instead. So the same script can quietly delete a photo on a Mac and crash on Windows, unless it checks first. That's exactly the kind of detail an agent may not think about unless you ask.

## Prompt 2: Run the dry run and read it

```text
Run it on ./test-photos without --apply and show me the output.
```

Read every line. You're checking three things:

1. Are all your photos listed? If `.JPG` files are missing, the match is case-sensitive. The pathlib docs say `glob()` follows platform casing rules by default: "typically, case-sensitive on POSIX, and case-insensitive on Windows." Ask for the extension check to compare lowercase strings instead.
2. Are the counters in a sensible order? The docs note that `glob()` returns paths "in no particular order". If the script doesn't sort, `_001` might not be the first photo. Ask it to sort by name, or by modified time.
3. Are the dates plausible? Modified date is a rough guide. Copying files can change it.

Fix what you see with one prompt per problem:

```text
Two fixes: match extensions case-insensitively, and sort files by modified
time (then name) before numbering. Run the dry run again.
```

## Prompt 3: Add the undo file

```text
When --apply is used, write undo.csv in the folder with two columns,
new_name,old_name, one row per file actually renamed. Add a second script,
undo_rename.py, that reads undo.csv and renames everything back, with the
same dry-run-by-default and never-overwrite rules.
```

Now a mistake costs you one command, not an afternoon. This pattern (do, record, reverse) is worth asking for in any script that changes files.

## Prompt 4: Try to break it

Before trusting it, have the agent attack its own work in the test folder:

```text
In test-photos, create these cases and run the dry run and --apply:
- a file that already has a name like 2026-07-14_001.jpg
- two photos with the same modified date
- a file with spaces and an emoji in its name
- a .txt file that should be ignored
- a subfolder with photos in it (should be ignored)
Then run undo_rename.py --apply and confirm every original name is back.
Show me the folder listing before and after.
```

Look at the listings yourself. "Confirm" from the agent isn't proof. The folder listing is.

Common problems this turns up:

- **Renaming its own output.** Running twice renumbers files that were already renamed. Ask it to skip files that already match the `DATE_NNN` pattern.
- **A name clash inside the batch.** Two old files map to the same new name. The never-overwrite rule catches it, but ask for a clear message.

## Prompt 5: Make it pleasant to use

```text
Add --help text with an example, print a summary at the end
("Renamed 18, skipped 2"), and exit with a non-zero code if anything was
skipped because of a clash.
```

## Running it on your real photos

Only when the test folder behaves:

1. **Back up first.** Copy the real folder somewhere else, or check that your backup ran.
2. Run the dry run on the real folder and skim the whole output.
3. Run with `--apply`.
4. Keep `undo.csv` until you've looked through the result.

## What this project teaches

The code here is short. What carries over to bigger vibe coding projects are the rules you added:

- **Dry run by default.** See the change before it happens.
- **Never destroy without asking.** Check before overwrite, delete or send.
- **Record and reverse.** An undo file, a commit, a backup.
- **Test on a copy, with nasty cases.** Ask the agent to break its own work, then check with your own eyes.

Write those four lines into the first prompt of your next project, whatever it is.
