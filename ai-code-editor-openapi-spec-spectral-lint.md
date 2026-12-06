---
layout: default
title: "Let an AI code editor write your OpenAPI file, then make Spectral check it"
description: "OpenAPI files are a natural job for an AI code editor. They're long, repetitive YAML, they follow a published structure, and writing one by hand for an exi"
---

# Let an AI code editor write your OpenAPI file, then make Spectral check it

*By Priya Raman, NBT*

OpenAPI files are a natural job for an AI code editor. They're long, repetitive YAML, they follow a published structure, and writing one by hand for an existing API is a chore nobody enjoys. Ask for "an OpenAPI 3 spec for these routes" and you'll get several hundred plausible lines in a minute.

Plausible is the problem. A generated spec can be valid YAML and still be wrong in ways that only show up later: an operation with no description, two operations sharing an ID so client generators clash, a `$ref` pointing to a schema that doesn't exist, a path parameter declared in the URL but never defined. These slip through review because nobody reads 600 lines of YAML closely.

Spectral, an open-source linter for API descriptions from Stoplight, catches this class of mistake. Paired with an AI editor, it gives you a loop the editor can run on its own: generate, lint, fix, lint again. Here's how to set it up.

## Step 1: Install Spectral

Spectral's documentation gives npm as the main route:

```
npm install -g @stoplight/spectral-cli
```

If you'd rather not install globally, add it as a dev dependency in the project and run it through `npx`. There are also standalone binaries on the project's releases page for machines without Node.js.

## Step 2: Add a ruleset file

Spectral won't lint anything without a ruleset. If you don't pass one with `--ruleset`, the CLI looks in the current folder for `.spectral.yaml` (or `.yml`, `.json` or `.js`). If none is found and none is specified, it doesn't lint the document.

The quickest start is to extend the built-in OpenAPI rules:

```yaml
# .spectral.yaml
extends: ["spectral:oas"]
```

`spectral:oas` covers OpenAPI 2 and 3. It flags things like missing operation descriptions, duplicate operation IDs, unused components and invalid examples. Commit this file, so everyone (and every AI session) runs the same rules.

## Step 3: Lint what the AI wrote

Point Spectral at the spec:

```
spectral lint openapi.yaml
```

Output is grouped by file, with a line number, a severity and a rule name for each finding. There are four severities, from highest to lowest: `error`, `warn`, `info` and `hint`. All are shown by default.

Now the useful part: let the editor run this itself. In an AI code editor or terminal agent that can run commands, a prompt like this works:

> Run `spectral lint openapi.yaml`. Fix every error, then every warning, by changing the spec only. Don't change application code. Re-run the linter after each round until it reports no errors or warnings. For any warning you think is wrong for this API, don't silence it; list it with your reason.

That last sentence keeps the editor from "fixing" a warning by deleting the operation that caused it, or by turning the rule off.

## Step 4: Make the exit code mean something

By default, Spectral exits with a failure code only when there are errors. Warnings are printed but don't fail the run. You can change that with `--fail-severity` (short form `-F`), which accepts `error`, `warn`, `info` or `hint`. The default is `error`:

```
spectral lint openapi.yaml --fail-severity=warn
```

With `warn`, any warning or error fails the run. For a freshly generated spec, that's a good bar: warnings like a missing description are cheap to fix and matter to whoever reads the docs later.

If the output gets noisy, `--display-only-failures` (`-D`) hides results below the fail severity. Changing the fail severity alone doesn't change what's printed.

## Step 5: Add your own house rules

The built-in rules check that the spec is well formed. They can't know your conventions. Spectral rulesets can add rules and change the severity of existing ones. A few common house rules worth asking the editor to write:

- Every operation has at least one tag.
- Paths use kebab-case (`/order-items`, not `/orderItems`).
- Every 4xx and 5xx response uses your shared error schema.
- Every operation declares a security requirement unless it's explicitly public.

A prompt:

> Add custom rules to .spectral.yaml for these conventions: [list]. Use severity warn. For each rule, add a short description, and show me one spec snippet that passes and one that fails so I can check the rule works.

The passing and failing snippets are the important part. A rule with a typo in its path expression can silently match nothing, and the only way to know is to watch it fail on purpose.

## Step 6: Check the spec against the real API

Spectral checks the description, not the server. A spec can pass every rule and still describe an endpoint that returns different fields than the code does. So add one comparison step the AI can do well:

> Compare openapi.yaml against the route handlers in src/routes/. List every route missing from the spec, every spec path with no handler, and every response field that differs from what the handler returns. Don't fix anything yet.

Fix the differences in whichever direction is right. Sometimes the spec is wrong, and sometimes the code has a bug the spec just exposed.

## Step 7: Run it in CI

Add the lint to your pipeline so a future edit can't quietly break the spec. Spectral has several output formats, selected with `-f`. Besides the default `stylish` there are `json`, `junit`, `sarif`, `github-actions` and others. `github-actions` turns findings into annotations on the pull request in GitHub Actions. `junit` and `sarif` suit other CI systems and code-scanning tools.

```
spectral lint openapi.yaml --fail-severity=warn -f github-actions
```

Pin the Spectral version in your dev dependencies, so a new release with new rules doesn't fail the build without warning.

## Why this pattern works

The editor is fast at writing YAML and slow at noticing its own small mistakes. A linter is the opposite. Give the editor the lint command and permission to iterate, and you spend your review time on the questions only a person can answer: is this the API we want to promise to clients?

The same loop works for other generated files with a validator: Dockerfiles, CI workflows, Kubernetes manifests. If you're choosing a tool for this kind of command-driven work, our roundup of [AI code editor options beyond Cursor](https://www.ninjabuilder.app/blog/cursor-alternatives) compares the main choices.
