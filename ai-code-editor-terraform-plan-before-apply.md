---
layout: default
title: "An AI code editor for Terraform: let the agent write and plan infrastructure changes, and keep apply for yourself"
description: "AI code editors are very good at Terraform. The syntax is regular, the providers are well documented, and most changes are small edits to existing blocks. "
---

# An AI code editor for Terraform: let the agent write and plan infrastructure changes, and keep apply for yourself

*By Tomás Herrera, NBT*

AI code editors are very good at Terraform. The syntax is regular, the providers are well documented, and most changes are small edits to existing blocks. They're also one confident command away from deleting a production database. A wrong line in application code breaks a page. A wrong line in Terraform can remove the thing the page runs on.

The fix isn't to keep the agent away from infrastructure. It's to split the work at the point Terraform already splits it: **plan** is safe to automate, **apply** is a human decision. This guide sets that up in Claude Code, but the idea carries to any agent.

Sources: HashiCorp's `terraform plan` command reference and Anthropic's "Configure permissions" page, both read on 6 December 2026. For the general routine of [reviewing what an AI code editor changed](https://www.ninjabuilder.app/blog/review-ai-generated-code), see our separate guide.

## Why plan is the right boundary

`terraform plan` reads your configuration and the real state of your infrastructure, then shows what it *would* do. It changes nothing. That makes it the perfect feedback loop for an agent: edit, plan, read the result, adjust.

Two plan options make it work well for automation:

- **`-out=FILE`** saves the plan. HashiCorp's docs say you can then pass that file to `terraform apply` to carry out exactly those changes. That's the handover: the agent produces a reviewed plan file, and you apply *that file*, not a fresh plan that might differ.
- **`-detailed-exitcode`** turns the result into a number the agent can't misread: `0` means success with no changes, `1` means an error, `2` means success with changes present.

## Step 1: permissions that match the boundary

Put this in `.claude/settings.json` in the repo, so everyone working on the infrastructure gets the same rules:

```json
{
  "permissions": {
    "allow": [
      "Bash(terraform fmt *)",
      "Bash(terraform validate *)",
      "Bash(terraform plan *)"
    ],
    "ask": [
      "Bash(terraform init *)",
      "Bash(terraform state *)"
    ],
    "deny": [
      "Bash(terraform apply *)",
      "Bash(terraform destroy *)",
      "Bash(terraform import *)"
    ]
  }
}
```

How Claude Code reads this, per the permissions page:

- Rules are checked in order: **deny, then ask, then allow**. The first match wins, whatever the specificity. So `terraform apply` is denied even though nothing else would catch it.
- A trailing ` *` (with the space) also matches the bare command, so `Bash(terraform validate *)` covers plain `terraform validate` too.
- Deny and ask rules apply to any part of a compound command, including commands inside a subshell or a `for` loop.

## Step 2: don't treat those rules as a wall

This is the part most setups skip. The same docs page says a Bash rule matches the command *text* Claude writes, and is **not a security boundary around the program**. Its own examples: a deny on `rm *` doesn't stop `/bin/rm`, and a deny on `git push *` doesn't stop `git -C . push`. The same goes for Terraform: a full path or a wrapper script is a different command text.

So add a layer that doesn't depend on wording:

- **Give the agent's shell read-only cloud credentials.** If the credentials can't change infrastructure, no phrasing of `apply` can either. Plans still work, because planning reads your infrastructure rather than changing it. One caveat: if your state backend uses locking, the plan still needs permission to take the lock. HashiCorp's docs describe `-lock=false` as dangerous when others might run commands against the same workspace, so grant lock access rather than turning locking off.
- **Keep production state out of reach** of the session, and do agent work against a dev or staging workspace.
- For filesystem and network limits that don't depend on command text, the permissions page points to sandboxing.

The permission rules then do what they're good at: stopping the normal, accidental path and making intent obvious.

## Step 3: the loop to ask for

Give the agent the workflow as part of the task. A prompt that works:

> Change the staging bucket to block all public access. Work in this loop: edit the .tf files, run terraform fmt and terraform validate, then run `terraform plan -out=plan.out -detailed-exitcode > plan.txt`. Read plan.txt. If the exit code is 1, fix the error. If it is 2, check that every listed change is one I asked for. Stop when the plan contains only the intended changes, and give me a summary: resources to add, change and destroy, with one line each.

Why each part is there:

- `fmt` and `validate` catch silly mistakes before a slow plan.
- Saving to `plan.txt` lets the agent read the whole output instead of a truncated terminal.
- "Check that every listed change is one I asked for" is the key instruction. Plans often contain drift (changes someone made by hand) or knock-on replacements. You want the agent to point these out, not quietly include them.

## Step 4: read the summary like a reviewer

When the agent hands back, look for three things before anything else:

1. **Any "destroy" or "replace".** A replace means delete then create. For a database or a bucket with data in it, that's the line that matters most.
2. **Resources you didn't mention.** Ask "why is this one in the plan?" before you accept it.
3. **The counts match the summary.** If the agent says "1 to change" and `plan.txt` says "1 to change, 1 to destroy", the summary is wrong, and you trust the file.

Then apply the saved file yourself:

```bash
terraform apply plan.out
```

## Options the agent shouldn't reach for on its own

HashiCorp's docs flag a few plan options with warnings. Make them "ask me first" in your prompt or CLAUDE.md:

- **`-target=ADDRESS`**: the docs say to use it only in exceptional circumstances, such as recovering from mistakes, and not for routine operations. An agent that's stuck on an unrelated error will happily target around it.
- **`-refresh=false`**: faster, but the docs warn it makes Terraform ignore external changes, which can produce an incomplete or incorrect plan.
- **`-replace=ADDRESS`**: forces a replacement. Useful, and exactly the kind of decision that should be yours.

A line in CLAUDE.md does it:

```markdown
## Terraform
- Never use -target, -refresh=false or -replace without asking me first.
- Never run apply, destroy or import. Hand me a saved plan file instead.
```

## The short version

Let the AI write HCL and run plans as often as it likes. Deny apply in permissions, give its shell read-only credentials so the deny isn't your only protection, and apply the saved plan file yourself after reading the destroy lines. That keeps the speed and puts the irreversible step in human hands.
