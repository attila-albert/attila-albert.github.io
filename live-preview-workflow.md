---
layout: default
title: Building with a live preview next to your AI agent
---

# Building with a live preview next to your AI agent

Reading code is not how most people judge a UI. Seeing it is. Keeping the running app visible next to the agent's chat changes how you work: shorter requests, faster feedback, and far fewer "it compiles but looks wrong" surprises.

## The loop

1. Look at the app in the preview.
2. Point at what is wrong.
3. Describe the change in one or two sentences.
4. Watch it update.
5. Repeat, committing whenever it looks right.

## Point, don't describe

Describing where something is on a page takes a paragraph. Pointing takes a click. When your tool can pass the clicked element and a screenshot to the agent, requests get short and precise: "this card: make the title one line with an ellipsis".

## Check the hard states, not just the happy one

Before calling a screen done, look at it with:

- A very long name or title.
- An empty list.
- An error.
- A phone-width window.
- Dark mode.

Ask the agent to set up those states for you; it is faster than creating test data by hand.

## Let the agent look too

Agents that can see the preview catch their own mistakes. End visual requests with "check it in the preview and tell me what you see". It costs a few seconds and saves a round trip.

## Keep the console visible

Many visual bugs are JavaScript errors. If the preview shows console errors, paste them to the agent, or better, let it read them directly.

[Ninja Builder](https://ninjabuilder.app) has a clickable live preview beside every chat: click any element to point the agent at it, and agents check their own changes in the same preview.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
