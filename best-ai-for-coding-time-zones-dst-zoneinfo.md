---
layout: default
title: "The best AI for coding schedules and time zones is one that tests the clock change: a routine with Python's zoneinfo"
description: "Ask any coding agent for 'send the reminder at 9:00 every morning in the user's time zone' and you'll get code that works on the day you test it. Twice a y"
---

# The best AI for coding schedules and time zones is one that tests the clock change: a routine with Python's zoneinfo

*By Priya Raman, NBT*

Ask any coding agent for "send the reminder at 9:00 every morning in the user's time zone" and you'll get code that works on the day you test it. Twice a year, in many time zones, it may not. The clock change produces one local hour that happens twice and one that never happens, and code that hasn't been tested across those nights tends to fire twice, skip a day, or drift by an hour.

The best AI for coding this kind of logic isn't a particular model. It's whichever one you make prove its work on the hard dates. This routine uses Python's standard `zoneinfo` module and a handful of tests that pin the behaviour down before you trust it.

## The tool: zoneinfo

Since Python 3.9, the standard library has `zoneinfo`. The docs describe it as a concrete time zone implementation supporting the IANA time zone database, as specified in PEP 615. You attach a zone to a datetime, and arithmetic handles daylight saving transitions without further work. The docs example:

```python
>>> from zoneinfo import ZoneInfo
>>> import datetime as dt
>>> when = dt.datetime(2020, 10, 31, 12, tzinfo=ZoneInfo("America/Los_Angeles"))
>>> print(when)
2020-10-31 12:00:00-07:00
>>> print(when + dt.timedelta(days=1))
2020-11-01 12:00:00-08:00
```

Noon plus one day is noon the next day, even though the offset changed from -07:00 to -08:00 overnight. That's "wall clock" arithmetic, and it's usually what a reminder wants.

## Step 1: state the rules before asking for code

Most scheduling bugs are missing decisions, not wrong code. Write the rules down, and give them to the agent with the task:

```
Daily reminder rules:
- Each user has an IANA zone name (e.g. "Europe/Berlin"), never a fixed offset.
- The reminder fires at the user's chosen local time, every day.
- Store the next run time in UTC in the database.
- If the local time happens twice (clock goes back), fire once, at the first one.
- If the local time doesn't exist (clock goes forward), fire at the first
  valid time after it.
- Use zoneinfo. No third-party time zone libraries.
```

The last two bullets are the ones a first draft never covers unless you ask.

## Step 2: understand "fold" before you review the code

The zoneinfo docs explain how ambiguous times work. During a transition that repeats an hour, a datetime with `fold=0` uses the offset from before the transition, and `fold=1` uses the offset after it:

```python
>>> when = dt.datetime(2020, 11, 1, 1, tzinfo=ZoneInfo("America/Los_Angeles"))
>>> print(when)
2020-11-01 01:00:00-07:00
>>> print(when.replace(fold=1))
2020-11-01 01:00:00-08:00
```

Same wall-clock time, two different moments, one hour apart. When converting from UTC, `fold` is set for you. The docs show 08:00 UTC landing on 01:00 -07:00, and one hour later on 01:00 -08:00.

So "fire once, at the first one" means `fold=0`. When you review the agent's code, look for where it builds the local datetime and check that it's explicit about `fold`, not relying on whatever the default happens to do.

## Step 3: ask for tests on the hard dates first

Before any implementation, ask for the tests:

```
Write pytest tests for next_run_utc(local_time, zone_name, after_utc)
before implementing it. Cover, for America/Los_Angeles and Europe/Berlin:
1. A normal day.
2. The night the clock goes back, with a reminder set inside the repeated hour.
3. The night the clock goes forward, with a reminder set inside the skipped hour.
4. The day after each of those, to prove there is no drift.
Look up the real transition dates for the years you use; put them in the
test names. Run the tests and show me that they fail before implementing.
```

Two details make this work. Testing two zones on different continents catches code that only happens to work for one. And seeing the tests fail first proves they test something.

The docs don't spell out what `zoneinfo` does with a time inside the skipped hour, so don't let the agent assume. The test for case 3 should assert your rule from Step 1, and the implementation should enforce it explicitly, for example by converting to UTC and back and checking whether the wall time survived the round trip.

## Step 4: implement, then read the conversions

Now ask for the implementation, and for a short explanation of each conversion. You're looking for three things:

- **Zone names, not offsets.** An offset like `-05:00` is right for half the year. Only the zone name knows about the clock change.
- **Local arithmetic, then convert.** "Tomorrow at 09:00" is computed in local time and converted to UTC at the end. Adding 24 hours in UTC drifts by an hour across a transition.
- **UTC in storage.** The stored value is unambiguous; the local rule is applied when computing the next one.

## Step 5: make it run on Windows and in containers

The docs warn that `zoneinfo` doesn't ship time zone data itself. It uses the system database, or the first-party `tzdata` package from PyPI. Some systems, notably Windows, have no IANA database, and the docs recommend declaring a dependency on `tzdata` for cross-platform projects. If neither is available, `ZoneInfo` raises `ZoneInfoNotFoundError`.

Slim container images can lack system zone data too. Add `tzdata` to your dependencies and ask the agent to run the test suite with `PYTHONTZPATH=""`, which the docs say makes Python ignore system data and use the `tzdata` package. If the tests pass that way, they'll pass on a machine without system zone data.

## Step 6: keep the tests as a guard

Leave the transition tests in the suite permanently, and add a line to your project instructions:

```
Any change to scheduling code must keep tests/test_schedule_dst.py passing.
Never edit those tests to make a change pass; ask first.
```

This is the part that protects you months later, when someone asks the agent to "add weekly reminders" and the quick version adds seven days of seconds in UTC.

## The routine, short

1. Rules first, including the repeated and skipped hour.
2. Tests on transition nights, in two zones, failing first.
3. Explicit `fold`, zone names, local arithmetic, UTC storage.
4. `tzdata` as a dependency; tests pass with `PYTHONTZPATH=""`.
5. The tests stay, with an instruction not to weaken them.

For a comparison of which models handle code like this well, see our guide to the [best AI for coding in December 2026](https://www.ninjabuilder.app/blog/best-ai-model-for-coding).

---

*Sources, checked 2026-12-06: Python documentation, "zoneinfo — IANA time zone support" (ZoneInfo, fold for ambiguous times, data sources, tzdata, PYTHONTZPATH).*
