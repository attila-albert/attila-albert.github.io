---
layout: default
title: "Let an AI code editor write your YAML, then catch the 'Norway problem' with yamllint"
description: "YAML looks like the friendliest config format there is. No braces, no quotes, just keys and values. That's exactly why it causes bugs: values that look lik"
---

# Let an AI code editor write your YAML, then catch the "Norway problem" with yamllint

*By Priya Raman, NBT*

YAML looks like the friendliest config format there is. No braces, no quotes, just keys and values. That's exactly why it causes bugs: values that look like text can be read as something else. An AI code editor writes YAML fluently, for CI workflows, Docker Compose files, Kubernetes manifests and app settings, and the mistakes it makes are the same ones people make. They usually parse without an error and then behave wrongly.

This guide shows the traps worth knowing, then sets up yamllint so your editor (and your AI) gets told about them before anything runs.

## The traps, in one file

Look at this config and guess what a YAML parser sees:

```yaml
countries: [GB, IE, NO, SE]
debug: off
version: 1.10
zip_code: 01234
time: 12:30
password: abc#123
```

Depending on the parser and YAML version:

- **`NO` becomes `false`.** In YAML 1.1, `yes`, `no`, `on`, `off` and their capitalised forms are booleans. Norway turns into false. This is the famous "Norway problem".
- **`off` becomes `false`.** Same rule. Maybe intended, maybe not.
- **`1.10` becomes `1.1`.** It's a float, so the trailing zero is gone. Version numbers should be strings.
- **`01234` may become `668`.** YAML 1.1 reads a leading zero as octal. YAML 1.2 doesn't, so the same file behaves differently in different tools.
- **`12:30` may become `750`.** YAML 1.1 has base-60 numbers, which is why old Compose files mysteriously broke port mappings like `22:22`.
- **`abc#123` stays whole, but `abc #123` doesn't.** A space before `#` starts a comment, so the value is cut to `abc`.

Which of these bite you depends on your parser. PyYAML follows YAML 1.1, many newer libraries follow YAML 1.2, and Kubernetes and GitHub Actions each have their own rules on top. Quoting removes the doubt:

```yaml
countries: ["GB", "IE", "NO", "SE"]
debug: false
version: "1.10"
zip_code: "01234"
time: "12:30"
password: "abc #123"
```

## Step 1: Install yamllint

yamllint is a small Python tool that checks syntax and style:

```bash
python3 -m pip install --user yamllint
# or: brew install yamllint / apt install yamllint
yamllint --version
```

## Step 2: Add a config that targets real bugs

Create `.yamllint.yaml` in the project root:

```yaml
extends: default

rules:
  truthy:
    allowed-values: ["true", "false"]
    check-keys: false
  octal-values:
    forbid-implicit-octal: true
    forbid-explicit-octal: true
  line-length:
    max: 120
    level: warning
  document-start: disable
  comments:
    min-spaces-from-content: 1
```

What this does:

- **`truthy`** flags `yes`, `no`, `on`, `off`, `NO` and friends unless they're quoted, so the Norway problem shows up as an error. `check-keys: false` avoids complaints about the `on:` key at the top of GitHub Actions workflows.
- **`octal-values`** flags numbers with leading zeros.
- **`line-length`** as a warning, so long URLs don't block anything.
- **`document-start: disable`** stops it asking for `---` at the top of every file, which most projects don't use.

Run it:

```bash
yamllint .
```

Each finding shows the file, line, column, level and rule, which is exactly the format an AI code editor can act on.

## Step 3: Give the AI the check, not just the task

The most useful habit is to put the validator into the loop. When you ask for a change to YAML, add:

"After editing, run `yamllint .` and fix every error. Quote any value that could be read as a boolean, number or date. Don't disable rules to make the check pass."

That last sentence matters. Without it, a model under pressure may add `# yamllint disable` comments. If a rule is truly wrong for a file, you decide that.

If your project has instruction files for the AI (CLAUDE.md, AGENTS.md, Cursor rules), add a one-line rule there so it applies every time:

```markdown
- YAML: run `yamllint .` after any YAML edit; quote strings that look like booleans, numbers or times.
```

## Step 4: Add the schema check that yamllint can't do

yamllint checks YAML itself, not whether a Compose file or workflow is valid for its tool. Pair it with the tool's own validator:

- Docker Compose: `docker compose config -q`
- GitHub Actions: `actionlint`
- Kubernetes: `kubeconform` against the cluster's version
- Your own app config: load it in a small test and assert the types you expect

The last one catches parser-specific surprises. A test like `assert isinstance(cfg["version"], str)` fails the day someone removes the quotes.

## Step 5: Run it in the editor and in CI

For instant feedback, install a YAML extension in your editor that supports yamllint or a YAML language server. Then add it to CI so nothing slips through:

```yaml
# .github/workflows/lint.yml
name: lint
on: [push, pull_request]
jobs:
  yaml:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install yamllint
      - run: yamllint --strict .
```

`--strict` makes warnings fail the job too. Use it once the existing warnings are cleaned up.

## Step 6: Clean up an existing repo in one pass

On an older project, the first run may list hundreds of findings. Don't ask for "fix all YAML" in one go. Split it:

1. Fix `truthy` and `octal-values` errors first. They're the real bugs.
2. Then indentation and syntax errors.
3. Leave pure style (line length, spacing) for last, or relax those rules.

Review each step's diff, and run the tool-specific validators after each one.

If you're still picking an editor for this kind of config-heavy work, this round-up of [AI code editor alternatives](https://www.ninjabuilder.app/blog/cursor-alternatives) compares the main options.

## Checklist

- Quote country codes, versions, zip codes, times and anything with ` #`.
- yamllint with `truthy` and `octal-values` turned on.
- Tell the AI to run the check and never to disable rules.
- Add the tool's own validator and a typed config test.
- Run yamllint in CI.
