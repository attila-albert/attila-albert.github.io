---
layout: default
title: How to ask an AI agent for a UI change and get exactly that change
---

# How to ask an AI agent for a UI change and get exactly that change

"Make the header nicer" is the fastest way to get a header you did not ask for, plus three other things restyled on the way. UI requests fail because they are vague about the element, the outcome and the limits. Here is the format I use.

## Name the element the way the code does

Point at it precisely: "the Save button in the Settings dialog footer", not "the button". If you can, give the component or file name. In an app with a clickable preview, click the element and let the tool pass its selector along.

## Describe the outcome, not the steps

Say what a person should see: "the button should look like the other primary buttons in the app", "the list should not jump when an item loads". Let the agent find how. Dictating CSS often fights the existing design system.

## Say what must not change

This is the line most people leave out:

> Change only this button. Reuse the existing primary button style. Do not change spacing, colours or other components.

## Ask for options when there is a real design choice

For anything with taste involved, ask for two or three labelled variants (A, B, C) shown side by side before any code is merged. Picking is faster than describing.

## Make it check its own work

> After the change, render the screen in light and dark themes with a long label and an empty state, and tell me what you saw.

Agents that look at the result catch the overflow, the invisible dark-mode text and the misaligned icon before you do.

## A complete example

> In the Settings dialog footer, the Save button is grey and looks disabled. Make it use the existing primary button style, like "Create project" on the start screen. Change only this button. Then render the dialog in both themes and confirm it matches.

That request is four sentences and leaves almost nothing to guess.

[Ninja Builder](https://ninjabuilder.app) has a clickable live preview: click an element, type the change, and the agent gets the exact element plus a screenshot, then checks the result in the same preview.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
