---
layout: default
title: How to split a big feature into agent-sized tasks
---

# How to split a big feature into agent-sized tasks

Ask an agent to "add team accounts with roles and billing" and you will get a huge diff, half-wired screens and a few invented assumptions. Ask for the same feature in eight small tasks and you get something that works. Splitting well is the most underrated skill in AI-assisted building.

## What makes a task agent-sized

A good task:

- fits in one chat without the agent losing track,
- touches a handful of files, not the whole codebase,
- ends in something you can see or test,
- can be undone on its own.

If you cannot describe how to check it in one sentence, it is too big.

## Slice vertically, not by layer

The tempting split is by layer: first the whole database, then all the APIs, then all the screens. It looks tidy and goes badly, because nothing works until the very end, and mistakes in the first layer surface late.

Slice vertically instead: one thin path through every layer that a user can actually use.

For team accounts, that might be:

1. Create a team and see its name on a page (table, one endpoint, one screen).
2. Invite a member by email, invite shows as pending.
3. Accept an invite and land in the team.
4. List members with their role.
5. Owners can change a role; members cannot (with a test).
6. Remove a member.
7. Team switcher in the header.
8. Billing per team.

Each step works on its own and builds on the last.

## Write the list down

Put the task list in a file in the repo, with a checkbox per task. Ask the agent to tick items off and add notes as it goes. When a chat fills up, a fresh one reads the file and knows exactly where things stand.

## Check between tasks

After each task: run it, read the diff, commit. Five minutes of checking per task is much cheaper than finding out at task eight that task two stored roles in the wrong table.

## Let the agent propose the split

Agents are decent at decomposition when asked directly: "Split this feature into small vertical slices, each testable on its own, in order. No code yet." Then edit the list. You know which parts are risky; the agent does not.

Tools increasingly structure this. [Ninja Builder](https://ninjabuilder.app) has planning agents that break a feature into steps and builder and checker agents that work through them one at a time, on whichever AI subscription you already use. The method works just as well with a plain task list and a single chat.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). Back to the [guides index](./).*
