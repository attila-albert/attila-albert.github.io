---
layout: default
title: Error messages in AI-built apps: short, human, useful
---

# Error messages in AI-built apps: short, human, useful

Agents tend to write error handling in one of two ways: nothing at all, or the raw exception pasted on screen. Neither helps the person using your app.

## A good error message has three parts

1. **What happened**, in plain words: "Could not save your changes."
2. **Why, if you know**: "You are offline."
3. **What to do**: "Check your connection and try again."

Keep it to one line where you can. Put technical detail in the logs, not on the screen.

## Rules to give your agent

- Never show stack traces, SQL, or HTTP status codes to users.
- Every network call has a user-visible failure state with a retry.
- Form errors appear next to the field, not only at the top.
- Do not blame the user ("invalid input"); say what is needed ("Use at least 8 characters").
- Log the full error with an ID; show the ID if users may contact support.

## Test them

Ask the agent to turn off the network, return a 500 from the API, and submit every form empty, then screenshot each error. You will find the missing ones in minutes.

## Words to avoid

"Oops", "Something went wrong" on its own, exclamation marks, and jokes. People reading errors are already annoyed.

[Ninja Builder](https://ninjabuilder.app) follows the same rule in its own interface: errors are one short line, and its checking agent tries failure cases in the live preview before calling a task done.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
