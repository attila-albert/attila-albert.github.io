---
layout: default
title: "Vibe coding a Pomodoro timer in one HTML file: a first project, and the background-tab bug almost everyone ships"
description: "A Pomodoro timer is a near-perfect first vibe coding project. One file, no server, no account, no API key, and you'll use it the same afternoon. It also hi"
---

# Vibe coding a Pomodoro timer in one HTML file: a first project, and the background-tab bug almost everyone ships

*By Daniel Okafor, NBT*

A Pomodoro timer is a near-perfect first vibe coding project. One file, no server, no account, no API key, and you'll use it the same afternoon. It also hides one real bug that most first versions ship with: the timer runs slow, or nearly stops, as soon as you switch to another tab. That's exactly when you need a focus timer to keep going.

This guide walks through building it in five prompts with any AI coding agent or chat assistant. It shows how to spot that bug and how to ask for the fix. The browser details come from MDN's page on `setTimeout()`, read on 6 December 2026. If the term is new to you, our explainer on [what is vibe coding](https://www.ninjabuilder.app/blog/what-is-vibe-coding) covers the basics: you describe what you want in plain language, the AI writes the code, and you judge the result by using it.

## What you'll end up with

- A 25-minute focus timer and a 5-minute break timer, plus a longer break after four rounds
- Start, pause and reset buttons, and keyboard shortcuts
- The remaining time shown in the browser tab title, so you can see it from another tab
- A sound and a notification when a round ends
- Settings and today's count kept after you close the tab

All in one `timer.html` you open by double-clicking.

## Prompt 1: the plain version

```text
Build a Pomodoro timer as a single HTML file with inline CSS and JavaScript,
no libraries. 25 minutes focus, 5 minutes break, 15-minute long break after
every 4 focus rounds. Big MM:SS display, Start/Pause and Reset buttons.
Space toggles start/pause, R resets. Show the remaining time in the page
title, like "18:42 · Focus". Clean, calm design that works on a phone too.
```

Save the result as `timer.html` and open it. Click Start. Watch it count for a minute. It probably looks perfect.

## The test that finds the bug

Now do what you'll actually do with it:

1. Start a focus round.
2. Switch to another tab and work there for ten minutes. Don't look at the timer.
3. Come back and compare the timer with a clock.

Many first versions are now behind, sometimes by a lot. The reason is in MDN's notes on timers in inactive tabs. To save battery, browsers "enforce a minimum timeout delay in inactive tabs". MDN gives the specifics:

- Firefox desktop has a minimum timeout of 1 second for inactive tabs.
- Chrome checks timers once per second in a hidden tab. After the page has been hidden for more than 5 minutes and silent for 30 seconds, with timers chained 5 or more times, it moves to "intensive throttling" and checks them only once per minute.
- Firefox for Android can delay inactive-tab timers by up to 15 minutes, or unload the tab entirely.

A timer written as "every second, subtract one second" assumes every tick arrives on time. In a background tab, they don't. The display falls behind, and the end-of-round alarm can fire minutes late.

## Prompt 2: the fix

You don't need to understand the code to ask for the right fix. Describe the rule:

```text
The timer falls behind when the tab is in the background, because browsers
throttle timers in inactive tabs. Change it so it never counts ticks.
Instead, when a round starts, store the exact end time (Date.now() + duration).
On every update, compute remaining = endTime - Date.now(). When the tab
becomes visible again (visibilitychange event), update immediately. Pausing
should store the remaining milliseconds; resuming sets a new end time.
```

Run the same test: start, switch away for ten minutes, come back. The display should jump straight to the right time as soon as the tab is visible.

One thing this doesn't fully fix: the alarm itself. If the browser only checks timers once a minute, the "round over" moment can still arrive up to a minute late in a background tab. For a focus timer that's usually acceptable. MDN notes that Chrome applies only minimal throttling to pages that have played sound recently, so some timer apps keep audio playing. You don't need that for a first project.

## Prompt 3: sound and a notification

```text
When a round ends: play a short chime made with the Web Audio API (no audio
files), and show a browser notification "Focus done, take a break" or
"Break over". Ask for notification permission only when I first press
Start, not on page load. If permission is denied, just play the sound.
Also flash the page title between the time and "⏰ Time's up" until I
come back to the tab.
```

Asking for permission on the first click, not on page load, matters. Browsers and people both treat pop-up permission requests on page load as spam. Some browsers won't show notifications for a file opened from your disk at all. If that happens, the sound and the flashing title still work. Putting the file on a free static host such as GitHub Pages makes notifications behave like on any website.

## Prompt 4: remember things

```text
Save the durations, the current round number and today's completed focus
rounds in localStorage. Reset the daily count automatically when the date
changes. Add a small settings panel to change the three durations (1 to 90
minutes), with input validation. If a round was running when I closed the
tab, show "You had 12:30 left. Resume?" when I reopen it, based on the
stored end time.
```

The resume prompt reuses the end-time idea from Prompt 2. Because the timer stores when the round ends, not how many seconds are left, it can tell you exactly where you stand even after you've closed and reopened the tab.

## Prompt 5: a review pass

Before you call it done, ask the AI to check its own work against a list:

```text
Review timer.html for these cases and fix any that fail:
1. Pause, wait 2 minutes, resume: no time lost or gained.
2. Change durations while a round is running: the current round is unchanged.
3. Press Space while typing in a settings field: it must not start the timer.
4. Leave it running past midnight: the daily count resets correctly.
5. Very narrow phone screen: nothing overflows.
List each case with pass or fail and what you changed.
```

Then test cases 1 and 3 yourself.

## What this project teaches beyond timers

The background-tab bug is a good first lesson in how vibe coding goes. The AI's first version worked in the test it imagined (you watching the screen) and failed in the way you'd actually use it. You found the problem by using the thing the way you really would. Then you fixed it by describing a rule ("store the end time, compute the rest"), not by editing code.

Keep that pattern for your next project. Whenever something depends on time, ask the AI whether it counts events or computes from a stored timestamp. Counting drifts. Timestamps don't.
