---
layout: default
title: "How to use Claude Code to hunt a Node.js memory leak: reproduce, snapshot, compare, prove"
description: "The symptom is always the same. A Node service runs fine after a deploy, then its memory climbs slowly for hours until the container gets killed and restar"
---

# How to use Claude Code to hunt a Node.js memory leak: reproduce, snapshot, compare, prove

*By Daniel Okafor, NBT*

The symptom is always the same. A Node service runs fine after a deploy, then its memory climbs slowly for hours until the container gets killed and restarts. Nobody knows which change caused it, and a nightly restart has quietly become the fix.

Memory leaks are a good job for a coding agent, but only if you run the investigation the right way. Ask Claude Code "find the memory leak" and it will read the code, spot three things that *might* leak, and fix all of them. Maybe one was the leak. You won't know which, and the graph may not change.

This guide shows how I split the work instead: the agent builds the reproduction and the measurements, I look at the heap snapshots, and nothing gets "fixed" until a number proves it. The Node.js facts come from the Node.js "Using Heap Snapshot" guide, read on 6 December 2026.

## Step 1: ask for a reproduction, not a fix

Start with a prompt that forbids changing the app:

```text
Our service's memory grows over hours in production. Don't change any
application code yet. Write scripts/leak-repro.mjs that:
1. starts the server locally,
2. sends the same mix of requests our real traffic has (read the routes
   and pick the 5 busiest from the access-log sample in ops/sample.log),
3. sends 2,000 rounds, and every 200 rounds prints
   process.memoryUsage().heapUsed from the server (add a debug-only
   endpoint behind an env flag for that),
4. ends with a table of heapUsed per round.
```

Two details matter here. Use a realistic mix of requests, because a leak usually sits in one specific path. And measure `heapUsed` from inside the server, not the size of the process from outside: the JavaScript heap is where most leaks you can fix live.

Run it. A healthy server's heap goes up and down and settles. A leaking one climbs steadily round after round. If it doesn't climb locally, ask the agent which production conditions are missing (a cache size, a feature flag, a long-lived connection) before going further. No reproduction means no proof later.

## Step 2: take heap snapshots at two points

The Node guide lists several ways to take a heap snapshot. Two fit this workflow well.

**From a signal.** Start the server with a flag, then send the signal when you want a snapshot:

```bash
node --heapsnapshot-signal=SIGUSR2 server.js
# later, from another terminal:
kill -USR2 <pid>
```

**From code.** `writeHeapSnapshot()` from `node:v8` writes a snapshot file. The guide advises triggering it from a signal or an HTTP handler rather than stopping the process, and warns not to expose that endpoint.

Ask the agent to add this to the repro script: take one snapshot after warm-up (say round 200) and another near the end (round 2,000). The guide's method is exactly this, one snapshot after the suspect code has run once, another after continued use.

Two warnings from the guide to keep in mind: taking a snapshot stops all other work on the main thread, possibly for more than a minute, and the snapshot is built in memory, so it can double the heap size and crash the process. Do this locally or on a disposable instance, not on the production box that's already short of memory.

## Step 3: compare the snapshots yourself

This part is yours. Open Chrome DevTools, go to the **Memory** tab and load the older snapshot first, then the newer one. Select the newer one and switch the view from **Summary** to **Comparison**. The guide's advice: look for large positive deltas and explore the references that caused them in the bottom panel.

What you're looking for is a type of object whose count grows in proportion to the requests sent: 1,800 more closures, 1,800 more of some class, a `Map` with 1,800 more entries. Then follow the **Retainers** panel: it shows the chain of references keeping those objects alive, ending at something long-lived like a module-level variable, an event emitter or a timer.

## Step 4: give the agent the evidence, and ask for a hypothesis

Now Claude Code is useful again. Copy the retainer chain (type names, property names, the file and line DevTools shows) into the chat:

```text
Comparison between round 200 and round 2,000: +1,804 instances of
RequestContext. Retainer chain:
RequestContext <- listener in (closure) <- _events.close
<- EventEmitter dbPool (src/db/pool.js:41)

Explain how this chain forms, point to the exact line that adds the
reference, and say why it isn't released. Don't fix it yet.
```

With a concrete chain, the agent reads exactly the right files. In this made-up example, the classic answer is a listener added on every request to a long-lived emitter and never removed. The same shape covers most Node leaks you'll meet: listeners, caches with no limit, timers that are never cleared, and arrays that collect "for debugging".

Ask it to say what evidence would prove it wrong. A good hypothesis predicts something you can check: "if this is the cause, the listener count on `dbPool` grows by one per request". Check that before changing code. A one-line log of `dbPool.listenerCount('close')` in the repro is enough.

## Step 5: one fix, then measure again

Once the hypothesis holds, ask for the smallest fix:

```text
Fix only this leak, with the smallest change. Then run
scripts/leak-repro.mjs again and show the heapUsed table next to the
one from before.
```

The before-and-after table is your proof. You want the heap to rise during warm-up and then go flat. If it's still climbing, there's a second leak, or the hypothesis was wrong. Go back to Step 2 with fresh snapshots. Don't let the agent "also fix" other suspicious code in the same change. If the number improves, you want to know which change did it.

## Step 6: keep a regression check

Leaks come back. Ask for a test that fails on the old code:

```text
Add a test that sends 1,000 requests through the affected route in
process and asserts dbPool.listenerCount('close') stays below 5.
Show me it fails with the fix reverted.
```

A check on the specific cause (a listener count, a cache size) is far more stable than a test on total heap size, which varies between machines and Node versions. Seeing it fail without the fix proves it tests the right thing.

## Step 7: confirm in production

Deploy, then watch the memory graph for at least as long as it used to take to climb. The saw should become a flat line. Only then remove the nightly restart, and write a short note in the pull request: symptom, retainer chain, cause, fix, and the before-and-after table.

The agent does the tedious parts; you make the judgement calls in the middle. Keep it away from fixes until there's a number.

If you're newer to the tool, this overview of [what Claude Code is and how to use it](https://www.ninjabuilder.app/blog/what-is-claude-code) covers the basics this workflow builds on.
