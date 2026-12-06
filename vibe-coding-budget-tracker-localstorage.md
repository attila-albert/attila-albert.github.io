---
layout: default
title: "Vibe coding a personal budget tracker that keeps your data in the browser, and doesn't lose it"
description: "A budget tracker is a great first vibe coding project. You know exactly what it should do, you'll use it every week, and it doesn't need a server, accounts"
---

# Vibe coding a personal budget tracker that keeps your data in the browser, and doesn't lose it

*By Priya Raman, NBT*

A budget tracker is a great first vibe coding project. You know exactly what it should do, you'll use it every week, and it doesn't need a server, accounts or a database. Describe it to an AI agent, and you'll have something on screen in minutes.

Then, a week later, you open it and your numbers are gone. Or you open it on your phone and it's empty. Or you clear your browser history and lose a month of entries. Almost every beginner's version of this project has the same weak spot: where the data lives. This guide builds the tracker in five prompts, with the storage part done properly. If the term is new to you, start with [what is vibe coding](https://www.ninjabuilder.app/blog/what-is-vibe-coding) and come back. Browser storage facts come from MDN's page on `localStorage`, read on 6 December 2026.

## What "keeps data in the browser" really means

The agent will almost certainly reach for `localStorage`, the browser's built-in key-value store. It's the right choice for this project, as long as you know four things about it from MDN:

1. **It survives closing the browser.** Data saved there has no expiration time, unlike `sessionStorage`, which clears when the page closes.
2. **It doesn't survive private windows.** In a private or incognito window, the data is cleared when the last private tab closes.
3. **It only stores text.** Keys and values are strings. Numbers and lists have to be converted to text on the way in and back on the way out, usually as JSON.
4. **It belongs to one exact address.** Data saved on `http://example.com` is separate from data on `https://example.com`. Opening the file straight from your disk (a `file:` address) is worse: MDN says the behaviour there is undefined and may vary between browsers.

Point 4 causes most of the "my data disappeared" stories. You build the app, open `index.html` by double-clicking, add entries, then later open it through a local server or after publishing it, and it's a different storage area. Nothing was deleted. You're just looking in a different box.

The fix is simple: from the first prompt, always open the app through a local web server at the same address, and keep an export button so your data never lives only in one browser.

## Prompt 1: the plan, before any code

> I want a personal budget tracker as a single web page with no backend. I add expenses and income with an amount, category, date and note. It shows this month's total in and out, a breakdown by category, and a list of entries I can edit and delete. Data is saved in the browser with localStorage. Before writing code, describe the data structure you'll save and how you'll handle money amounts.

Read the answer. Two things to check:

- **Money is stored as whole cents**, not as decimal numbers like `12.30`. Decimal numbers in JavaScript can produce small rounding errors (0.1 + 0.2 isn't exactly 0.3), and a budget shouldn't drift by a cent every hundred entries. If the plan uses decimals, say "store amounts as integer cents".
- **One storage key with a version number**, such as `budget.v1`, holding all entries as JSON. A version number lets a later change convert old data instead of breaking it.

## Prompt 2: build it, and serve it properly

> Build it as index.html, style.css and app.js. Give me the exact command to serve the folder locally, and tell me the address to open. Never tell me to open the file directly.

Most agents will suggest something like `python3 -m http.server 8000` or `npx serve`. Use the address it gives you, such as `http://localhost:8000`, and bookmark it. That address is your storage area from now on.

Add three test entries and reload the page. They should still be there. Close the browser completely, reopen the bookmark, and check again.

## Prompt 3: never lose data to a bad save

> Make saving safe: if the saved data can't be read (broken JSON, missing fields), don't wipe it. Show a message, keep the raw saved text, and offer to download it. Also catch errors when saving, for example when storage is full or blocked, and tell me instead of failing silently.

This matters because the most common way a tracker destroys data is its own bug. The app fails to read the saved text, starts with an empty list, and then saves the empty list over the old data. MDN also notes that browsers can block storage entirely, for example when the user has blocked cookies or site data, and accessing `localStorage` can throw an error then. Your app should say so instead of quietly starting fresh.

Test it: open your browser's developer tools, find the storage key, change its value to `not json`, and reload. You should see your warning, not an empty tracker.

## Prompt 4: export and import

> Add Export, which downloads all entries as a dated JSON file such as budget-2026-12-06.json, and Import, which reads that file back. Before importing, show how many entries the file has and ask whether to replace or merge. When merging, skip exact duplicates.

This is your real backup, and how you move to another browser or computer. Export once a week and keep the files in a synced folder.

Test it: export, delete one entry, import with "merge", and check the entry is back and nothing is doubled.

## Prompt 5: the features you'll actually use

> Add: a month picker to see past months, a monthly budget per category with a bar that turns orange at 80% and red over 100%, and a CSV export of the current month for spreadsheets.

Keep each addition small and test it before asking for the next. If something breaks, say exactly what you did and what you saw: "I set a budget for Food, reloaded, and the budget was gone", not "budgets don't work".

## A short test list before you trust it

- Add an entry, close the browser, reopen the bookmark: still there.
- Edit an amount to `12.30` and check the total is exactly right.
- Break the saved JSON on purpose: warning, no data loss.
- Export, wipe everything, import: all entries back.
- Open the bookmark in a private window: empty, as expected. That's the browser, not a bug.

## When to outgrow this

This design is right for one person on one browser, with exports as backup. If you want the same numbers on your phone and laptop without moving files, you need syncing, which means an account and a server. That's a bigger project. Build this version first, use it for a month, and you'll know exactly what you want from the next one.
