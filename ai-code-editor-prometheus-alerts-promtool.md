---
layout: default
title: "An AI code editor can write your Prometheus alerts: make promtool prove they fire"
description: "Alerting rules are a strange kind of code. They're short, they look simple, and you find out they're wrong at the worst possible moment: during an outage w"
---

# An AI code editor can write your Prometheus alerts: make promtool prove they fire

*By Priya Raman, NBT*

Alerting rules are a strange kind of code. They're short, they look simple, and you find out they're wrong at the worst possible moment: during an outage when the alert that should have fired didn't, or at 3 a.m. when one fires for nothing.

An AI code editor is quick at writing them. Ask for "an alert when the error rate goes over 5% for five minutes" and you'll get valid-looking PromQL in seconds. Whether it's right is another question. Did it divide by the right thing? Does `for: 5m` mean what you think? What happens when there's no traffic at all?

Prometheus ships a tool that answers those questions before production does: `promtool`. It can check rule files for syntax and run unit tests against made-up time series. This walkthrough sets up a loop where the agent writes the rule, writes the test, and has to make `promtool` pass.

## Step 1: Get promtool and a place for rules

`promtool` comes in the Prometheus release archive, next to the `prometheus` binary. The `prom/prometheus` Docker image includes it too, which is handy in CI:

```bash
docker run --rm -v "$PWD:/w" -w /w --entrypoint promtool prom/prometheus check rules rules/*.yml
```

Keep rules in their own folder, for example `rules/`, and tests next to them in `rules/tests/`. Two commands do the work:

- `promtool check rules <files>` checks that rule files parse and the expressions are valid.
- `promtool test rules <test files>` runs unit tests that feed fake series into your rules and check what fires.

## Step 2: Give the agent the loop, not just the task

Put this in the project's instruction file so every alert change follows it:

```text
Alerting rules:
- Every alert in rules/*.yml has a test in rules/tests/ run by `promtool test rules`.
- Each test covers: fires when it should, does NOT fire just under the threshold,
  does NOT fire before the `for` duration, and behaviour with no traffic.
- Run `promtool check rules` and `promtool test rules` after every change. Done means both pass.
- Never weaken a test to make it pass. If a test looks wrong, say why and stop.
```

Then ask for the alert in plain language and include your real metric names. If the agent has to guess `http_requests_total` versus `http_server_requests_seconds_count`, it will guess.

## Step 3: The rule

A typical result for "5xx error ratio above 5% for 5 minutes, per service":

```yaml
# rules/http.yml
groups:
  - name: http
    rules:
      - alert: HighErrorRatio
        expr: |
          sum by (service) (rate(http_requests_total{code=~"5.."}[5m]))
            /
          sum by (service) (rate(http_requests_total[5m]))
            > 0.05
        for: 5m
        labels:
          severity: page
        annotations:
          summary: "{{ $labels.service }}: over 5% of requests failing"
```

It reads correctly. Now make it prove it.

## Step 4: The unit test

`promtool` test files list the rule files, an evaluation interval, and test cases. Each case defines input series using a compact notation: `a+bxn` means start at `a` and add `b`, `n` more times. So `0+10x20` is 0, 10, 20 … 200, one value per interval. `axn` repeats `a`, `_` is a missing sample.

```yaml
# rules/tests/http_test.yml
rule_files:
  - ../http.yml
evaluation_interval: 1m

tests:
  - name: 10% errors for 15 minutes fires after the hold period
    interval: 1m
    input_series:
      - series: 'http_requests_total{service="api", code="200"}'
        values: '0+90x20'
      - series: 'http_requests_total{service="api", code="500"}'
        values: '0+10x20'
    alert_rule_test:
      - eval_time: 3m
        alertname: HighErrorRatio
        exp_alerts: []
      - eval_time: 12m
        alertname: HighErrorRatio
        exp_alerts:
          - exp_labels:
              severity: page
              service: api
            exp_annotations:
              summary: "api: over 5% of requests failing"
```

`exp_alerts: []` asserts the alert is *not* firing, and `eval_time` counts from the start of the series. Expected labels include the rule's own labels plus the ones the expression keeps, here `service`. Run it:

```bash
promtool test rules rules/tests/http_test.yml
```

## Step 5: The tests that find real bugs

The "it fires" test is the least interesting one. Ask the agent for these, each as its own case:

1. **Just under the threshold.** 4% errors for 30 minutes: `exp_alerts: []` at every eval time. This catches `>=` versus `>` mix-ups and a wrong denominator.
2. **A short spike.** 50% errors for 3 minutes, then back to 0%. It must not fire, because `for: 5m` should absorb it. If it does fire, the hold period isn't doing what you think.
3. **No traffic.** Both series flat (`0x20`). The ratio becomes 0/0, which isn't a number, and comparisons with it are false. The alert stays quiet, which is right for errors. But ask yourself: do you want a separate alert for "the service stopped getting requests"? That's a real gap, and the test makes you notice it.
4. **Missing series.** The error series doesn't exist at all, which is common when a service has never returned a 5xx. With no series, the division returns nothing, and the alert can never fire. Many teams find that their error alert has been dead since the day it was written.
5. **Two services.** One healthy, one failing. Only the failing one appears in `exp_alerts`. This catches a `sum` without `by (service)` that averages the bad service away.

Case 4 usually sends the agent back to the expression. A common fix is to make sure the 5xx series exists from the start (some client libraries let you initialise label values), or to write the expression so a missing numerator counts as zero. Have the agent explain which option it picks and why. Then rerun every test.

## Step 6: Wire it into CI

Add both commands to your pipeline so nobody, human or agent, can merge an untested alert:

```yaml
- name: Check alerting rules
  run: |
    docker run --rm -v "$PWD:/w" -w /w --entrypoint promtool prom/prometheus check rules rules/*.yml
    docker run --rm -v "$PWD:/w" -w /w --entrypoint promtool prom/prometheus test rules rules/tests/*.yml
```

Pin the image to the Prometheus version you run in production, so the tests evaluate PromQL the same way your server does.

## What promtool won't tell you

Tests use made-up series, so they can't tell you that your real metric is called something else, or that its labels differ. Before you trust a new alert, run its expression in the Prometheus UI against real data and check it returns what you expect. Also check that the alert reaches a person: Alertmanager routing, silences and receivers are configured elsewhere and need their own check.

The pattern is the one that works for any config an agent writes: a tool that can say no, a set of cases that includes "must not fire", and a rule that done means green. If you're still picking tools, our comparison of [AI code editor alternatives to Cursor](https://www.ninjabuilder.app/blog/cursor-alternatives) looks at which ones handle this kind of loop well.
