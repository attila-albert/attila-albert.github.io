---
layout: default
title: "How to use Claude Code to get an app ready for translation, without breaking every screen"
description: "Sooner or later someone asks: 'Can we have this in Spanish?' If every piece of text in the app is typed straight into the components, the honest answer is "
---

# How to use Claude Code to get an app ready for translation, without breaking every screen

*By Daniel Okafor, NBT*

Sooner or later someone asks: "Can we have this in Spanish?" If every piece of text in the app is typed straight into the components, the honest answer is "not quickly". Getting there means finding hundreds of strings, moving them into translation files, replacing each with a lookup, and handling plurals, dates and numbers properly. It's tedious, wide-reaching work, which makes it a good job for Claude Code, as long as you break it into steps the agent can't skip.

This guide shows a sequence that works: inventory, decide the rules, convert one screen, check, then convert the rest in batches. It's framework-neutral. Whether you use react-i18next, vue-i18n, Angular's built-in tools, gettext or something else, the steps are the same.

## Step 1: Count the work in plan mode

Start Claude Code in plan mode so the first pass can't edit anything:

```
claude --permission-mode plan
```

Then ask for an inventory:

> Find every user-visible string in src/: text in templates and components, button labels, placeholders, alt text, aria-labels, page titles, error and toast messages, and emails. Group them by screen or feature and give counts. Also list strings built by joining pieces ("You have " + n + " items"), dates and numbers formatted by hand, and text inside images. Don't propose changes yet.

The groups of concatenated strings and hand-formatted dates are the important part. Those are the places where a simple "move the text to a file" pass produces translations that read badly or break.

## Step 2: Choose the library and write the rules down

If the project has no translation library yet, ask Claude Code to compare two or three that are standard for your framework and recommend one, with the reason. Then write the decisions into the project's CLAUDE.md, so every later step and every future session follows the same rules:

```markdown
## Translations
- Library: <chosen library>. Source language: English, file locales/en.json.
- Keys describe meaning, grouped by feature: checkout.payButton, not button3 or the English text.
- Never build sentences by joining strings. Use one message with placeholders: "Hello, {name}".
- Plurals use the library's plural syntax, never `n === 1 ? "item" : "items"`.
- Dates, numbers and currency use Intl (or the library's formatter) with the current locale.
- Don't translate: product names, code, units in technical output, log messages.
```

The plural rule matters more than it looks. English has two forms, "1 item" and "2 items". Many languages have more, and some treat zero, two or "a few" differently. The standard `Intl.PluralRules` API in JavaScript knows each language's categories, and translation libraries build on the same idea. A hand-written `=== 1` check bakes English grammar into the code.

## Step 3: Convert one screen and look at it

Don't convert the whole app at once. Pick one screen with a bit of everything: a form, an error message, a count and a date.

> Convert the checkout screen only, following the Translations rules in CLAUDE.md. Create locales/en.json with the new keys. Show me the diff before applying it, and list any string you weren't sure about.

Read the diff with three questions in mind:

1. **Are the keys meaningful?** `checkout.summary.itemCount` tells a translator where the text appears. `text_17` doesn't.
2. **Were sentences kept whole?** "Total: {amount}" as one message is right. "Total:" and the amount as separate pieces stops a translator moving the amount, which some languages need.
3. **Did anything change behaviour?** Text used as a CSS selector, a test selector or a value sent to an API must not be translated. Claude Code should have left those alone or flagged them.

Then run the app and look at the screen. It should look exactly as before, because English is still the only language.

## Step 4: Add a fake language to find what was missed

The fastest way to see untranslated text is a "pseudo-locale": a made-up language where every string is transformed so it stands out. Ask for one:

> Add a development-only locale "pseudo" generated from en.json: wrap each string in [brackets], replace letters with accented versions (a → á), and make it about 40% longer. Add a way to switch to it in development.

Switch to it and click through the screen. Anything in plain English was missed. Text cut off or overlapping shows where longer translations (German is the classic example) will break the layout. Brackets in the wrong place reveal strings that were split.

This check is cheap, needs no translator, and catches problems that reading diffs misses.

## Step 5: Convert the rest in batches

With the rules in CLAUDE.md and the pseudo-locale working, the remaining screens become routine:

> Convert the next group from your inventory: account settings and profile. Same rules. After converting, run the tests and the type check, then list anything you skipped.

Batches of one feature at a time keep each diff reviewable. Commit after each batch, so a problem in one doesn't mean redoing everything. If the project has many screens, a short checklist file that Claude Code updates after each batch helps, so a new session knows where the last one stopped.

## Step 6: Add a check so new text doesn't slip back in

The conversion is wasted if next month's features hard-code English again. Ask for guards:

> Add a check to the test suite or linter that fails when a component contains a hard-coded user-visible string, and a check that every key used in the code exists in en.json and no key in en.json is unused. Explain how to run both.

Many frameworks have a lint rule or extraction tool for the first check. The second is often a short script. Either way, both should run in CI.

## Step 7: Hand off to translators properly

When real translation starts, give translators context: a short note per key or a screenshot of each screen helps more than a bare list of strings. Claude Code can draft descriptions from where each key is used:

> For every key in en.json, add a one-line description of where it appears and what it means, in the format the library supports for translator notes.

Machine translation for a first draft is fine for some projects. Have a fluent speaker check anything customers will read.

## What to watch for

- **Text in images and emails.** The inventory lists them, but they need their own plan.
- **Right-to-left languages.** Arabic and Hebrew need layout changes, not just new strings. Ask about it before promising them.
- **Server messages.** Errors from the API often reach users unchanged. Decide whether the server sends translated text or codes the app translates.

Breaking a large job into an inventory, written rules, one checked sample and reviewed batches is the core of working well with an agent on any big change. If you're just getting started, our introduction explains [how to use Claude Code](https://www.ninjabuilder.app/blog/what-is-claude-code) from the first session.
