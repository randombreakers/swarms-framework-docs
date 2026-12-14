---
title: 'Evaluation and CI'
description: 'The layer where the real model runs — on purpose, on a budget, and outside the pull-request gate.'
icon: 'bar-chart-3'
---

# Evaluation and CI

> Part 3 of [Testing Swarms Agents and Workflows](https://docs.swarms.world/testing/overview.md). This is the layer where the real model runs — on purpose, on a budget, and outside the pull-request gate.

## Why evaluation is a separate suite

Unit and workflow tests answer "is the machinery correct?" with the model removed. Evaluation answers a different question: "with the real model, is the output good enough, and what does it cost?" Mixing the two corrupts both: PR gates become slow, flaky and expensive, and quality signals drown in infrastructure noise. Keep three suites with three names:

| Suite | Model | Runs | Gate |
| --- | --- | --- | --- |
| Unit | Stubbed | Every PR | Must pass |
| Workflow | Stubbed | Every PR | Must pass |
| Evaluation | Real | Nightly / on demand | Reports; alerts below the bar |

## Golden tasks

An evaluation suite is only as honest as its task set:

- **Representative:** drawn from real usage, including the awkward inputs, not just the demo prompts.
- **Version-controlled:** tasks live in the repo; changing a task is a reviewed change, because it moves the bar.
- **Small:** 10–30 tasks scored well beat 300 tasks scored vaguely. Every task needs a scoring rule a tired human can apply consistently.
- **Frozen inputs, living scores:** record the raw outputs of every run so scores can be recomputed when the rubric improves.

## Scoring without fooling yourself

Score the properties your application actually depends on, in order:

1. **Hard checks first** — did the output parse, cite the required fields, stay inside the loop/token budget? These are pass/fail and automatable.
2. **Rubric scores second** — a short rubric (for example: correctness, completeness, tone; 0–2 each) applied by a human or a separate judge model. If a judge model is used, pin its model name and prompt in the repo, and spot-check its scores against human scores on a sample every cycle — an unmonitored judge drifts.
3. **Cost always** — log tokens and wall-clock per task. A quality gain that triples cost is a product decision, and the suite should surface it as one.

Report the distribution, not just the mean: a suite where half the tasks score perfectly and half fail outright is a different problem from uniform mediocrity, and the mean hides it.

## CI wiring

- Nightly job runs the evaluation suite and publishes the report as a build artefact; a score below the agreed bar on any hard check opens an issue or fails the job — decide which, and write it down.
- Pull requests never wait on the real model. If a change is expected to move quality (prompt, model, or routing changes), the PR description links the evaluation report from a manual run.
- Budget the suite itself: cap total tokens per run, and make the cap a test — an evaluation suite that quietly doubles in cost has the same bug as the agent it measures.
- Keep secrets out of artefacts: raw outputs may contain prompt content; store reports with the same access controls as logs.

## When a score drops

Treat a drop as a bug report, not a vibe: identify the first run where it moved, diff what changed (model version, prompts, task set, framework), and reproduce on the single failing task before changing anything. Most "model got worse" incidents resolve into one of those four diffs.

## Checklist

- [ ] Three suites, separately named, separately gated.
- [ ] Golden tasks version-controlled, representative, and small enough to score honestly.
- [ ] Hard checks automated; rubric scores spot-checked against humans.
- [ ] Cost logged per task; suite budget enforced.
- [ ] Reports retained as artefacts with log-level access control.
