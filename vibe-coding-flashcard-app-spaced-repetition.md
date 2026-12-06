---
layout: default
title: "Vibe coding a flashcard app that remembers what you got wrong: a first project, and the 'due today' bug that hides until evening"
description: "If you're still asking [what is vibe coding](https://www.ninjabuilder.app/blog/what-is-vibe-coding), the short answer is: you describe what you want in pla"
---

# Vibe coding a flashcard app that remembers what you got wrong: a first project, and the "due today" bug that hides until evening

*By Daniel Okafor, NBT*

If you're still asking [what is vibe coding](https://www.ninjabuilder.app/blog/what-is-vibe-coding), the short answer is: you describe what you want in plain language, an AI writes the code, and you judge it by using it rather than by reading every line. The best way to understand it is to build something small that you'll actually use.

This project is a flashcard app for learning anything: vocabulary, exam facts, keyboard shortcuts. It shows you cards, asks whether you knew the answer, and brings back the ones you missed sooner than the ones you knew. It's one HTML file, it keeps your cards in the browser, and it needs no account or server.

It also hides a common bug that only shows up at certain times of day.

## What you'll build

- Add cards (front and back).
- A study screen that shows only the cards due today.
- Two buttons: **Knew it** and **Missed it**.
- A simple schedule: cards you know come back after longer and longer gaps; cards you miss come back tomorrow.
- Everything saved in the browser, plus export and import so you don't lose it.

The schedule is a simple box system, in the spirit of the Leitner flashcard method: every card starts in box 1. Knew it moves it up a box; missed it sends it back to box 1. In this version each box has a gap that doubles: box 1 is 1 day, box 2 is 2 days, box 3 is 4 days, box 4 is 8 days, box 5 is 16 days. It's simple enough to explain in one prompt, and it works.

## Prompt 1: the plan, not the code

Start by asking for a plan, so you can catch misunderstandings before any code exists:

```text
I want a flashcard app in a single HTML file (HTML, CSS and JavaScript, no libraries).
Cards have a front, a back, a box number (1-5) and a due date.
Study screen: show cards due today or earlier, front first, "Show answer",
then "Knew it" (move up one box, max 5) or "Missed it" (back to box 1).
Gaps: box 1 = 1 day, 2 = 2, 3 = 4, 4 = 8, 5 = 16.
Save everything in localStorage.
Before writing code, describe the data you'll store and how you'll compute "due".
```

Check that each card stores a due date, and note how that date is written.

## Prompt 2: build it

```text
Good. Build it. Add a small form to add cards, a counter for "due today",
and a list of all cards with their box and due date so I can check the schedule.
```

The card list is for you: it shows whether the schedule works.

## Run it the right way

You might be tempted to double-click the HTML file to open it. For a project that saves data, don't. MDN's page on `localStorage` says that for files opened straight from disk (`file:` URLs), how `localStorage` behaves is undefined and varies between browsers, and you shouldn't rely on it.

Serve the folder instead. If you have Python installed:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Or ask your agent: "Start a local web server for this folder and give me the address."

MDN also notes that `localStorage` stores everything as strings, and keeps `http://` and `https://` versions of a site apart.

## Test it like a user, then like a clock

Add five cards. Mark two as missed, three as known. The due counter should drop to zero, and the card list should show the known cards due in two days and the missed ones due tomorrow.

Now the important test. You can't wait a day, so ask the agent for a way to fake the date:

```text
Add a hidden test setting: a "pretend today is" date field, saved in localStorage,
that the app uses instead of the real date when set. Show it only when the URL ends with ?debug.
```

Set the pretend date to tomorrow. The missed cards should come back. Set it two days ahead; the known cards should come back too.

## The bug: "due today" is wrong in the evening (or the morning)

Here's a common first version. To store "today" as a date, the code writes something like:

```js
const today = new Date().toISOString().slice(0, 10); // "2026-12-06"
```

It looks perfect: a tidy year-month-day string that's easy to compare. But MDN's page on `toISOString()` says it plainly: "The timezone is always UTC." The string is today's date in UTC, not on your clock.

What that means depends on where you live. If you're behind UTC (the Americas), then in the evening UTC has already moved on to tomorrow, so the app thinks tomorrow has started: cards due tomorrow show up tonight, and a card you study at 9 pm gets scheduled from the wrong day. If you're ahead of UTC (much of Europe, Asia, Australia), the problem moves to the early morning: just after midnight, UTC is still on yesterday, so today's cards don't show up yet.

Test at lunchtime and everything looks right.

### How to test for it

Set your computer to a time zone far from UTC, late evening or just after midnight, and reload. Or ask the agent:

```text
Check how you compute "today" and the due dates. Do any of them use toISOString,
toJSON or UTC methods? If so, explain what goes wrong for someone in UTC-8 at 21:00
and someone in UTC+10 at 00:30, then fix it.
```

### The fix

Build the date from local parts instead:

```js
function localDay(d = new Date()) {
  const y = d.getFullYear();
  const m = String(d.getMonth() + 1).padStart(2, '0');
  const day = String(d.getDate()).padStart(2, '0');
  return `${y}-${m}-${day}`;
}
```

Use `localDay()` everywhere the app means "today" or a due date. Add days the same way, by changing the local date, not by adding 24 hours of milliseconds. Ask the agent to replace every use and show you the diff.

## Prompt 3: don't lose your cards

Data in the browser is easy to lose: clearing site data, a different browser, a new laptop. Before you put real effort into a deck, add this:

```text
Add "Export" (download all cards as a JSON file named flashcards-YYYY-MM-DD.json,
using the local date) and "Import" (load such a file; ask before replacing existing cards).
```

Export once, then import the file in a private window to be sure it works.

## What you learned

- Ask for the plan and the data first.
- Add a debug view (the card list) and a debug control (the fake date) so you can test things you can't see.
- Dates are where simple apps go wrong. `toISOString()` is UTC; "today" for a person is local.
- Serve the file with a local server when it saves data.

You didn't read every line, but you tested the behaviour that matters. That's vibe coding done well.

*Sources, checked 2026-12-06: MDN Web Docs, "Window: localStorage property" and "Date.prototype.toISOString()".*
