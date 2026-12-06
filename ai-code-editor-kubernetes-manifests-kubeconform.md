---
layout: default
title: "An AI code editor for Kubernetes manifests: let the agent write the YAML, and let kubeconform judge it"
description: "Kubernetes manifests are a natural fit for an AI code editor. They're long, repetitive and full of fields you look up every time. They're also unforgiving "
---

# An AI code editor for Kubernetes manifests: let the agent write the YAML, and let kubeconform judge it

*By Daniel Okafor, NBT*

Kubernetes manifests are a natural fit for an AI code editor. They're long, repetitive and full of fields you look up every time. They're also unforgiving in a quiet way: a misspelled key, a field at the wrong indentation, or an API version your cluster doesn't serve can sail through review and only fail at deploy time, or worse, be silently ignored.

The answer isn't to trust the agent less. It's to give it a checker it must pass. This guide sets up kubeconform, a fast offline validator for Kubernetes manifests, and a routine where the agent writes, validates and fixes in a loop before you ever look at the diff.

## Why a schema validator

A YAML linter tells you the file is valid YAML. It doesn't know that `containerPort` belongs under `ports`, or that a Deployment needs a `selector`. kubeconform checks each resource against the JSON schemas for Kubernetes, so it catches the mistakes that matter.

The flag that makes it useful for AI-written YAML is `-strict`. Per the kubeconform README, `-strict` rejects properties that aren't in the schema and duplicated keys. Without it, an extra or misspelled field can pass. With it, `imagePullPolice: Always` is an error instead of a no-op.

## Step 1: install kubeconform

From the README:

```bash
brew install kubeconform                       # macOS / Linux with Homebrew
winget install YannHamon.kubeconform           # Windows
go install github.com/yannh/kubeconform/cmd/kubeconform@latest
```

There's also a container image at `ghcr.io/yannh/kubeconform:latest`, which is handy in CI. Check it works:

```bash
kubeconform -summary k8s/
```

## Step 2: pin the Kubernetes version

By default kubeconform validates against `master`, the newest schemas. Your cluster isn't running `master`. Pin the version you deploy to, so an API that your cluster doesn't have yet gets flagged:

```bash
kubeconform -strict -summary -kubernetes-version 1.31.0 k8s/
```

Replace `1.31.0` with your cluster's version. Write this exact command into your project's instructions file (for Claude Code, `CLAUDE.md`), so the agent runs the same check you do:

```
## Kubernetes manifests
- After editing anything under k8s/, run:
  kubeconform -strict -summary -kubernetes-version 1.31.0 k8s/
- Fix every error before reporting the task as done.
- Never change the -kubernetes-version to make an error go away.
```

That last line matters. An agent trying to get to green may "fix" a validation error by changing the target version or dropping `-strict`. Saying no in advance is cheaper than spotting it later.

## Step 3: ask for a manifest with the loop built in

A prompt that works:

```
Add a Deployment and a Service for the api app in k8s/api/.
- Image: registry.example.com/api, tag from the existing staging manifest.
- 2 replicas, container port 8080, readiness probe on /healthz.
- Resource requests and limits like the worker deployment.
Then run the kubeconform command from CLAUDE.md and fix any errors.
Show me the final validator output.
```

Asking for the final output means you see the proof, not a claim that it passed.

## Step 4: handle custom resources

Sooner or later you'll hit a resource kubeconform doesn't know: a cert-manager Certificate, an Ingress controller's custom kind, an operator's CRD. The default schemas only cover built-in kinds.

The README describes two routes:

- **An existing catalog.** Add a community catalog of CRD schemas as a second `-schema-location`. The README points to Datree's CRDs-catalog.
- **Your own CRDs.** Convert the CustomResourceDefinition to JSON Schema with the bundled `openapi2jsonschema-go` tool, and point `-schema-location` at the result, for example `'schemas/{{ .ResourceKind }}{{ .KindSuffix }}.json'`.

When you add a second location, keep `default` in the list so built-in kinds still validate:

```bash
kubeconform -strict -summary -kubernetes-version 1.31.0 \
  -schema-location default \
  -schema-location 'schemas/{{ .ResourceKind }}{{ .KindSuffix }}.json' \
  k8s/
```

There's also `-ignore-missing-schemas`, which skips files with no schema instead of failing. Use it as a stopgap only, and tell the agent so; otherwise it's the easiest way to make every CRD error disappear.

## Step 5: rendered output, not templates

If you use Helm or Kustomize, kubeconform should check what will actually be applied, not the template. kubeconform reads from standard input, so pipe the rendered output into it:

```bash
kustomize build overlays/staging | kubeconform -strict -summary -kubernetes-version 1.31.0
helm template api ./charts/api -f values-staging.yaml | kubeconform -strict -summary -kubernetes-version 1.31.0
```

Ask the agent to validate every overlay or values file it touched, not only the one you mentioned. A change to a base can break an overlay you didn't think about.

## Step 6: the cluster gets the last word

Schema validation is offline. It can't know about admission policies, quotas or webhooks in your cluster. Before a real apply, a server-side dry run sends the manifest to the API server without persisting it:

```bash
kubectl apply --dry-run=server -f k8s/api/
```

Keep this step for yourself, or allow it for the agent only against a non-production context. Applying for real stays a human step.

## Step 7: put it in CI

Make the same command a CI job, using the README's `-output` flag for a format your CI understands (`json`, `junit`, `tap` or `pretty`):

```bash
kubeconform -strict -summary -output junit -kubernetes-version 1.31.0 k8s/ > kubeconform.xml
```

Now every pull request, from a person or an agent, gets the same check.

## The routine in one list

1. `-strict` and a pinned `-kubernetes-version`, written in the project instructions.
2. The agent runs the validator and shows the output.
3. CRD schemas added on purpose; `-ignore-missing-schemas` only as a stopgap.
4. Validate rendered Helm/Kustomize output.
5. Server-side dry run before apply; apply stays with you.

Choosing tools for this kind of work? Our comparison of [Claude Code and other AI code editor apps](https://www.ninjabuilder.app/blog/claude-code-gui-apps-compared) shows the desktop options that run the same agent.

---

*Sources, checked 2026-12-06: yannh/kubeconform README (install, flags, examples, CRD support).*
