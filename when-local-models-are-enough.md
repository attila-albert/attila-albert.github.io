---
layout: default
title: When local AI models are enough for coding, and when they are not
---

# When local AI models are enough for coding, and when they are not

Running a model on your own machine is free per token, private and works offline. It is also noticeably weaker than the best cloud models on some tasks. Knowing which tasks is what makes local models useful instead of frustrating.

## Where local models do well

- **Explaining code** you paste in: what a function does, why a regex matches.
- **Boilerplate**: a form, a CRUD route, a config file in a format the model has seen often.
- **Small, single-file edits** with a clear instruction.
- **Private code** that must not leave the machine.
- **Commit messages and summaries** of a diff.

## Where they struggle

- Changes across many files that must stay consistent.
- Bugs whose cause is far from where the error shows.
- Long agent loops: plan, edit, run tests, fix, repeat. Small models lose the thread.
- New libraries released after their training data.

## Making them work better

1. **Send less.** Only the files that matter. Local models degrade sharply with long context.
2. **One step at a time.** "Add the field to the type" then "use it in the form", not both.
3. **Lower temperature** for code (around 0.2).
4. **Give real signatures.** Paste the actual function definitions so the model does not invent them.

## Hardware, briefly

A 7 to 8 billion parameter coder model runs well on a 16 GB laptop. For multi-file work, 32 GB or more and a 14B to 30B model make a real difference. If answers take more than a few seconds per line, the model does not fit in memory.

## The practical mix

Use a local model for private and routine work, and a cloud subscription for hard tasks. The skill is switching without friction, ideally per chat, so you do not pay cloud prices for boilerplate or fight a small model on a hard bug.

[Ninja Builder](https://ninjabuilder.app) can drive local models (Ollama, LM Studio or any compatible server) alongside Claude, ChatGPT/Codex, Gemini and others, with a lean mode that keeps prompts short for small models.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
