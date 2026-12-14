---
title: 'Testing Swarms Agents and Workflows'
description: 'A three-part guide to testing agents and multi-agent workflows: deterministic unit tests, workflow tests, and evaluation suites that can run in CI.'
icon: 'flask-conical'
---

# Testing Swarms Agents and Workflows

> A three-part guide to testing agents and multi-agent workflows: deterministic unit tests, workflow tests, and evaluation suites that can run in CI.

Agent systems fail differently from ordinary functions. The model is nondeterministic, a run can loop, tools can be requested with unexpected arguments, and a workflow is only as reliable as the hand-off between its agents. Testing a swarm therefore means testing three different layers, each with its own technique:

| Layer | What you are proving | Guide |
| --- | --- | --- |
| 1. Single agent | Given this configuration, does one `run()` produce output of the right shape, call the right tools, and respect its loop budget? | [Testing a Single Agent](https://docs.swarms.world/testing/testing-single-agents.md) |
| 2. Workflow | Does each agent receive the previous agent's output, do steps run in order, and does a failing step stop the pipeline loudly? | [Testing Workflows](https://docs.swarms.world/testing/testing-workflows.md) |
| 3. Evaluation | Across a fixed set of representative tasks, does quality stay above a bar you set — and what does each run cost? | [Evaluation and CI](https://docs.swarms.world/testing/evaluation-and-ci.md) |

## Principles that apply at every layer

**Test the contract, not the prose.** Exact-match assertions on model text are flaky by construction. Assert on the things your application actually depends on: output parses as the schema you asked for, the expected tool was requested with valid arguments, every workflow step ran exactly once, the run stayed within its token and loop budget.

**Make the model the only variable — then remove it.** Layers 1 and 2 should run with the model replaced by recorded or canned responses, so they are fast, free, and deterministic in CI. Layer 3 is where the real model runs, on purpose, and it should be a separate, clearly-labelled suite — not part of the pull-request gate.

**Isolate every run.** Runs on one `Agent` share its conversation, so call `agent.reset()` between independent cases, or construct a fresh agent per test. `SequentialWorkflow` starts a fresh conversation for every `run()`, and `run_batched()` gives each task its own copy of the flow — use those guarantees instead of re-implementing isolation yourself.

**Bound everything.** A test that can loop forever will, eventually. Set `max_loops=1` unless the loop itself is what you are testing, and give every suite a timeout.

**Keep failures inspectable.** When an assertion fails you want the raw model output, not just a mismatch. Swarms helps here: schema failures raise `AgentOutputSchemaError` carrying the raw reply, and `output_type="dict"` returns the full conversation as message dicts you can attach to a test report.

## What you need

- The code under test, importable from your test suite (`pytest` is used throughout this guide, but every pattern translates to `unittest`).
- For layers 1 and 2: no API keys and no network. If a test needs a key, it belongs in layer 3.
- For layer 3: a small, version-controlled set of golden tasks and a model budget you are willing to spend per run.
