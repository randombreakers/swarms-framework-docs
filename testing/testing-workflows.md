---
title: 'Testing Workflows'
description: 'Multi-agent hand-offs: ordering, data passing, and loud failure — still with the model replaced, still in CI.'
icon: 'workflow'
---

# Testing Workflows

> Part 2 of [Testing Swarms Agents and Workflows](https://docs.swarms.world/testing/overview.md). This page covers multi-agent hand-offs: ordering, data passing, and loud failure — still with the model replaced, still in CI.

## What a workflow test must prove

A workflow (for example a `SequentialWorkflow` chaining several agents) adds three failure modes that single-agent tests cannot see:

1. **Hand-off integrity** — each agent receives the previous agent's output as its input, unmodified and complete.
2. **Ordering** — steps run exactly once, in the declared order; no step is skipped on the happy path and none repeats.
3. **Loud failure** — when a step fails, the workflow stops and reports which step failed, instead of passing an empty or partial result to the next agent as if it were real output.

## Record the seams

The reliable technique is to instrument the seams rather than the internals: wrap each agent's model with a recording stub (as in Part 1) and log, for every step, the prompt it received and the reply it returned. The log is the test's evidence.

```python
def test_steps_run_in_order_and_hand_off(recording_models):
    flow = build_sequential_flow(recording_models)  # three agents
    flow.run(task="Draft, review, and summarise a release note.")

    prompts = [m.prompts for m in recording_models]
    assert recording_models[1].prompts[0].find(recording_models[0].last_reply) != -1
    assert recording_models[2].prompts[0].find(recording_models[1].last_reply) != -1
```

Asserting "step 2's first prompt contains step 1's reply" is the hand-off contract in one line. If your flow transforms outputs between steps, assert the transformed value instead — and test the transform separately as a plain function.

## Failure-injection tests

- **Empty reply:** make step 1's stub return an empty string. The workflow must either stop or pass the emptiness through *visibly* — what it must never do is fabricate a plausible-looking intermediate result.
- **Raising step:** make step 2's stub raise. Assert the workflow surfaces the failure and step 3's model was never called.
- **Schema failure mid-flow:** a malformed structured reply at step 2 should surface the typed schema error with the raw reply attached, not a generic crash three steps later.

## Batched runs

`run_batched()` gives each task its own copy of the flow. Test that guarantee directly: run two tasks whose stubs return task-specific markers and assert no marker appears in the other task's outputs. Cross-contamination between batched runs is exactly the class of bug that survives code review and ships.

## State and repetition

`SequentialWorkflow` starts a fresh conversation for every `run()`. Pin that behaviour with a test: run the same task twice and assert the second run's first prompt does not contain the first run's content. If a future change introduces shared state, this test is the alarm.

## Checklist

- [ ] Hand-off asserted at every seam (prompt of step N+1 contains output of step N).
- [ ] Order and exactly-once asserted from the recording log.
- [ ] Empty-reply, raising-step, and mid-flow schema-failure cases each covered.
- [ ] Batched runs proven isolated; repeated `run()` proven fresh.
- [ ] Every failure case asserts the *next* step was not called with fabricated input.
