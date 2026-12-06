---
layout: default
title: "An AI code editor for Ansible playbooks: let the agent write the tasks, and let ansible-lint and check mode judge them"
description: "Ansible is a good fit for an AI code editor and a risky one at the same time. Good, because playbooks are mostly YAML with well-known modules, and an agent"
---

# An AI code editor for Ansible playbooks: let the agent write the tasks, and let ansible-lint and check mode judge them

*By Daniel Okafor, NBT*

Ansible is a good fit for an AI code editor and a risky one at the same time. Good, because playbooks are mostly YAML with well-known modules, and an agent writes them quickly. Risky, because a playbook doesn't run on your laptop. It runs on servers, as root, and a confident mistake becomes a changed config file on every machine in the inventory.

The answer is the same one that works for other infrastructure files: let the agent write, and let tools that know Ansible judge. For playbooks that means two checks. `ansible-lint` catches style, deprecated syntax and known risky patterns without touching any machine. Check mode (`--check`) runs the playbook as a simulation against real hosts and reports what would change. This piece sets up both so the agent can run them and fix its own output, and keeps the real run for you.

## Step 1: install ansible-lint and run it once

Install it in the same environment as Ansible, then run it from the project root. The ansible-lint docs say running it from a subfolder such as `roles/` or `tasks/` isn't supported as of version 25.7.0.

```bash
ansible-lint
```

With no arguments it auto-detects playbooks, roles and other Ansible files. You can also name them:

```bash
ansible-lint site.yml roles/webserver
```

On an existing project, the first run is often long. That's fine: it's your baseline.

## Step 2: pick a profile

ansible-lint groups its rules into profiles, from loosest to strictest: `min`, `basic`, `moderate`, `safety`, `shared` and `production`. List them with:

```bash
ansible-lint --list-profiles
```

A sensible start for a team adopting this with an agent is `--profile=safety`. It's strict enough to catch risky patterns without demanding every style rule on day one. Put the choice in the config file so you don't have to remember it. ansible-lint looks for `.ansible-lint`, `.ansible-lint.yml`, `.ansible-lint.yaml`, `.config/ansible-lint.yml` or `.config/ansible-lint.yaml`:

```yaml
# .ansible-lint
profile: safety
```

Move up a profile once the project is clean.

## Step 3: tell the agent the rules

Put the routine in your project instructions (`CLAUDE.md` for Claude Code, `AGENTS.md` for most other agents) so it applies to every task:

```markdown
## Ansible
- After changing any playbook, role or task file, run `ansible-lint -f pep8` from the repo root and fix every finding before saying you're done.
- Never add `# noqa` to silence a rule without explaining why in the same comment.
- Use fully qualified module names (ansible.builtin.copy, not copy).
- Never run ansible-playbook without --check. Real runs are done by a person.
- Every task needs a name that says what it does.
```

The `-f pep8` output format puts each finding on one line with the file and line number, which is easy for an agent to read and act on. Other formats include `brief`, `full`, `md`, `codeclimate` and `sarif` if you want to feed results into CI.

## Step 4: let it fix what it can, then the rest

ansible-lint can fix some findings itself:

```bash
ansible-lint --fix
```

The docs describe `--fix` as allowing auto-fixes, including YAML reformatting. You can limit it to particular rules with `--fix=` and a comma-separated list. Ask the agent to run it first, review the diff, then deal with the findings that need judgment:

> Run `ansible-lint --fix`, show me the diff, then run `ansible-lint -f pep8` and fix the remaining findings one rule at a time. For each rule, explain the change in one line.

"One rule at a time" keeps the diff reviewable. A single commit that fixes forty findings across twenty files is hard to check; five commits of eight similar fixes each are easy.

## Step 5: when a rule is wrong for one line

Sometimes a finding is a false alarm. ansible-lint lets you skip it on a line with a comment:

```yaml
- name: Pull the latest deploy script
  ansible.builtin.git:
    repo: https://example.com/deploy.git
    dest: /opt/deploy
    version: HEAD  # noqa: git-latest
```

For line-based rules the comment goes at the end of the line, and several rule IDs are separated by spaces. The instruction from step 3 matters here: ask the agent to justify every `noqa`. An agent that's been told to make the linter pass will reach for `noqa` faster than you'd like.

To skip a rule everywhere, use `skip_list` in the config file (or `-x` on the command line). Note that a custom `warn_list` replaces the defaults (`experimental`, `jinja[spacing]`, `fqcn[deep]`), so copy those in if you still want them.

## Step 6: check mode against a test host

The linter only reads files. Check mode goes further: it connects to hosts and simulates the run.

```bash
ansible-playbook site.yml --check --diff --limit staging-web-1
```

The Ansible docs call check mode "just a simulation". `--diff` shows what would change in files, and the docs suggest using it on one host at a time, for example with `--limit`, because the output gets long.

Two limits to know, both from the docs:

- **Modules that don't support check mode report nothing and do nothing.** A clean check run doesn't prove those tasks are right.
- **Tasks that depend on registered variables from earlier tasks** may produce no output, because the earlier task didn't really run.

That's why the real run stays with a person. Ask the agent to point out these gaps:

> Run the playbook in check mode with --diff against staging-web-1. Summarise what would change. Then list every task that check mode can't verify: modules without check-mode support, and tasks that rely on registered results.

If a task must run even in check mode (for example, a read-only command whose output later tasks need), the docs show `check_mode: false` on that task. The variable `ansible_check_mode` is true during a check run, so a task can behave differently when it is.

## Step 7: the real run is yours

When the linter is clean and check mode shows the changes you expected, run it yourself, on one host first:

```bash
ansible-playbook site.yml --limit staging-web-1
```

Then widen the limit. Keep the agent in the loop for reading the output, but keep the command in your hands.

## Why this works

The agent is good at writing YAML and at reacting to precise, line-numbered feedback. It's not good at knowing what your servers look like. ansible-lint gives it the precise feedback; check mode gives you a preview of reality; and you keep the one step that changes anything.

Choosing tools for this kind of work? Our comparison of [AI code editor apps that run Claude Code](https://www.ninjabuilder.app/blog/claude-code-gui-apps-compared) covers the desktop options that run the same agent.

*Sources, checked 2026-12-06: ansible-lint documentation, "Usage" (running from the root, profiles, config file names, `--fix`, output formats, `noqa`, skip and warn lists); Ansible documentation, "Validating tasks: check mode and diff mode".*
