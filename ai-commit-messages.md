---
layout: default
title: Good commit messages when an AI writes the code
---

# Good commit messages when an AI writes the code

When an agent writes most of the code, the commit history becomes your main record of *why* things changed. Bad messages ("update files", "fix") make that record useless.

## What a useful message says

- **What changed**, in the imperative: "Add CSV export to invoices".
- **Why**, in one line if it is not obvious: "Customers asked for it for their accountants".
- **Anything risky**: "Changes the invoice query; check performance on large accounts".

## A format that works

```
feat(invoices): add CSV export

Accountants need raw data; PDF is not enough.
Adds /invoices/export and a button on the list page.
```

The `type(scope):` prefix (feat, fix, refactor, docs, test, chore) makes the history searchable and lets tools build changelogs.

## Let the agent draft, you approve

Agents are good at summarising a diff. Ask: "Write a commit message for the staged changes: one subject line under 60 characters, then why." Then read it; it often overstates what was done.

## One task, one commit

If the message needs "and" three times, the commit is too big. Split it.

## Mark AI involvement if your team wants it

A `Co-authored-by` trailer or a note in the PR is enough. Be consistent.

The Git client in [Ninja Builder](https://ninjabuilder.app) can draft the commit message from the staged diff with the AI you already use, so the history stays readable without extra typing.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). More notes in the [guide index](guides.html).*
