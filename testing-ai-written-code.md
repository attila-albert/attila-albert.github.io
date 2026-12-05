---
layout: default
title: How to test code an AI agent wrote (without writing every test yourself)
---

# How to test code an AI agent wrote (without writing every test yourself)

AI agents write tests quickly. The trouble is that they often write tests that pass because they test the code as written, not the behaviour you wanted. Here is how to get tests that mean something.

## Write the test cases in words, let the agent write the code

You know what the feature must do. List it:

> Tests for the discount function: 10% off orders over 100; no discount at exactly 100; discounts never make a price negative; invalid codes return an error, not zero.

The agent turns that into test code. You review the list, not every assertion.

## Ask for the failing test first

For bugs: "Write a test that fails because of this bug. Run it and show it failing. Then fix the code." A test that never failed proves nothing.

## Watch for the classic cheats

- Mocking the very thing under test.
- Assertions that only check something "is defined".
- Snapshots of whatever the code returns today.
- Deleting or skipping a failing test to get green.

Put "never delete, skip or weaken a test to make it pass" in your instructions file.

## Test what the user sees

Unit tests are fine, but a few end-to-end checks in a real browser catch more AI mistakes: a button that renders but does nothing, a form that submits to the wrong place. Ask for one end-to-end test per main user path.

## Use realistic, ugly data

Long names, emoji, empty lists, zero, very large numbers, slow network. Agents default to "John Doe" and three items. Ask explicitly for worst cases.

## Make the agent run them

The agent should run the tests itself and show the output before saying it is done. "I added tests" is not the same as "the tests pass".

[Ninja Builder](https://ninjabuilder.app) uses separate agents to plan, build and check: the checking agent runs the tests and looks at the app in the preview before a task is reported as done.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
