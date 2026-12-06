---
layout: default
title: "How to use Claude Code to add webhook signature checks that actually verify something"
description: "Webhook handlers are a classic place for code that looks secure and isn't. You ask for 'verify the GitHub webhook signature,' and you get a function that c"
---

# How to use Claude Code to add webhook signature checks that actually verify something

*By Daniel Okafor, NBT*

Webhook handlers are a classic place for code that looks secure and isn't. You ask for "verify the GitHub webhook signature," and you get a function that computes an HMAC and compares it to the header. It reads well. Then you look closer: it hashes the *parsed* JSON instead of the raw bytes, so every real delivery fails; someone "fixes" that by catching the exception; and the comparison is a plain `==`.

Often the tests pass anyway, because they build the signature the same wrong way the code checks it.

This is a walkthrough of how I now use Claude Code for this kind of task. The idea: pin the agent to the provider's own test vector first, make it prove the check rejects bad input, and only then let it touch the handler. I'll use GitHub webhooks as the example because GitHub publishes clear test values, but the same steps apply to Stripe, Slack, Shopify or anyone else who signs payloads.

## What GitHub actually sends

From GitHub's documentation on validating deliveries:

- The signature is in the `X-Hub-Signature-256` header.
- It's an HMAC-SHA256 hex digest of the **raw request body**, using your webhook secret as the key.
- The header value starts with `sha256=`.
- Compare with a constant-time function, such as `crypto.timingSafeEqual` in Node or `hmac.compare_digest` in Python, never with `==`.
- There's a legacy `X-Hub-Signature` header using SHA-1. GitHub says to use the SHA-256 one.

And the part that makes this testable: GitHub gives a fixed example. With the secret `It's a Secret to Everybody` and the payload `Hello, World!`, the correct signature is:

```text
sha256=757107ea0eb2509fc211221cce984b8a37570b6d7586c22c46f4379c8b043e17
```

That vector is the most useful thing on the page. If your code doesn't produce that exact string, it's wrong, no matter how good it looks.

## Step 1: Start in plan mode with the spec in hand

Open Claude Code in the repo and give it the facts, not just the task. I paste the bullet list above into the prompt and add:

> We're adding signature verification to the GitHub webhook endpoint in `src/webhooks/github.ts`. Before writing any code, read the handler and tell me: where the raw body is available, whether any middleware parses JSON before our handler runs, and how the secret is loaded. Don't edit anything yet.

That middleware question is the one that matters. In an Express app, `express.json()` registered globally consumes the body and hands you an object. Re-serialising that object with `JSON.stringify` does not give back the original bytes: whitespace, key order and Unicode escapes can all differ. The HMAC will never match. The fix is to capture the raw body for this route, for example with `express.raw({ type: "application/json" })` on the webhook route only.

## Step 2: Write the test vector test first

Next prompt:

> Write a unit test for a function `verifyGitHubSignature(rawBody: Buffer, header: string | undefined, secret: string): boolean`. Use GitHub's documented example: secret "It's a Secret to Everybody", body "Hello, World!", header "sha256=757107ea0eb2509fc211221cce984b8a37570b6d7586c22c46f4379c8b043e17" must return true. Then add these cases that must return false:
> - the same header with the last character changed
> - the body with one extra space
> - the header without the "sha256=" prefix
> - a missing header
> - a header of a different length
> - the right signature but the wrong secret
> Don't write the function yet. Run the tests and show me they fail.

Seeing the tests fail first proves they're wired up and actually call something. The "different length" case is there for a specific reason: Node's `crypto.timingSafeEqual` throws if the two buffers differ in length. If the code doesn't check length first, a short header crashes the handler instead of returning false.

## Step 3: Let it write the function

> Now implement `verifyGitHubSignature` so all tests pass. Use HMAC-SHA256 over the raw buffer, prefix "sha256=", and a constant-time comparison. Return false for any malformed input; never throw.

What you should get back looks like this:

```ts
import { createHmac, timingSafeEqual } from "node:crypto";

export function verifyGitHubSignature(
  rawBody: Buffer,
  header: string | undefined,
  secret: string,
): boolean {
  if (!header || !header.startsWith("sha256=")) return false;
  const expected =
    "sha256=" + createHmac("sha256", secret).update(rawBody).digest("hex");
  const a = Buffer.from(header, "utf8");
  const b = Buffer.from(expected, "utf8");
  if (a.length !== b.length) return false;
  return timingSafeEqual(a, b);
}
```

Check four things in the diff yourself: it hashes the `Buffer`, not a string built from parsed JSON; the length check comes before `timingSafeEqual`; there's no `try/catch` that turns errors into `true`; and nothing logs the secret.

## Step 4: Wire it into the handler

> Use `verifyGitHubSignature` in the GitHub webhook route. Make that route receive the raw body (don't change JSON parsing for other routes). On failure respond 401 with no details and don't process the event. Parse JSON only after verification passes. Add an integration test that posts a signed body and an unsigned body to the route.

"Parse JSON only after verification" is the order you want. Until the signature checks out, treat the body as untrusted bytes.

The integration test is where the raw-body bug hides, so make sure it posts the body as bytes with the signature computed over exactly those bytes, not over an object the test framework serialises for you.

## Step 5: Handle the secret properly

- Load it from the environment or your secrets manager, and refuse to start if it's missing. A webhook route with an empty secret computes an HMAC with an empty key, which an attacker can compute too.
- Ask Claude Code to grep for the secret's name and confirm it doesn't appear in logs or error messages.

## Step 6: One manual test against the real thing

GitHub's webhook settings page shows recent deliveries and lets you redeliver one. After deploying to a staging URL, redeliver a ping event and check that it gets a 2xx. Then temporarily change the secret on your side and redeliver: you should see a 401. Change it back. That's the end-to-end proof that the check runs and isn't silently passing.

If verification fails for deliveries you know are real, GitHub's troubleshooting list is short: no secret configured on the webhook (then no signature header is sent at all), the wrong header or algorithm, the wrong secret, or a proxy or load balancer that modified the body.

## Why this order works

The pattern generalises to any security check you hand to an agent: get the authoritative test vector, write failing tests that include the ways it should *reject*, then implement. The agent writes the code quickly. The vector and the negative tests are what make it correct, and they keep it correct the next time someone refactors the route.

If you're newer to the tool, this overview of [how to use Claude Code](https://www.ninjabuilder.app/blog/what-is-claude-code) covers the basics this workflow builds on, from plan mode to running tests.
