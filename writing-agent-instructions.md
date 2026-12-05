---
layout: default
title: "Writing a CLAUDE.md or AGENTS.md that agents actually follow"
---

# Writing a CLAUDE.md or AGENTS.md that agents actually follow

The instructions file is the cheapest way to make every agent task better. It is also easy to ruin: too long, too vague, or full of rules nobody checks. Here is what works after a lot of trial and error.

## Keep it short and concrete

Agents follow a 40-line file better than a 400-line one. Every line should be something the agent would otherwise get wrong. Delete anything it does right by default.

**Weak:** "Write clean, maintainable code."
**Strong:** "Use the `Button` component from `ui/Button.tsx`; never style a raw `<button>`."

## Put the commands first

The most useful lines are how to build, test and run:

```
- Install: npm ci
- Test one file: npx vitest run path/to/file.test.ts
- Dev server: npm run dev (port 5173)
```

An agent that can run the tests checks its own work.

## Write rules with the reason

"Never edit `generated/`; it is rebuilt from `schema.prisma` by `npm run gen`." The reason lets the agent handle the cases you did not list.

## Separate the "never" list

Keep a short list of hard limits at the top: no pushing, no deleting tests, no reading `.env`. These are the rules worth backing with a hook that blocks the action.

## Update it when the agent makes the same mistake twice

The file is a log of lessons. When you correct the agent twice for the same thing, add one line. When a rule has not mattered for a month, consider removing it.

## Layout that works

1. What the project is (two lines).
2. Commands.
3. Hard limits.
4. Conventions (where things live, which components to reuse).
5. Pointers to longer docs, instead of pasting them.

## Do not paste secrets or personal data

The file is read by every tool and often committed. Keep it safe to publish.

[Ninja Builder](https://ninjabuilder.app) gives every agent the project's instructions plus a built-in Builder Kit of skills and guardrails, so the basics are covered before your own file starts.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
