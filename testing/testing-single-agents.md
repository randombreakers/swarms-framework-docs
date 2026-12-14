---
title: 'Testing a Single Agent'
description: 'Deterministic tests for one Agent: output shape, tool behaviour, and loop budgets — with no network and no API keys.'
icon: 'user-check'
---

# Testing a Single Agent

> Part 1 of [Testing Swarms Agents and Workflows](https://docs.swarms.world/testing/overview.md). This page covers deterministic tests for one `Agent`: output shape, tool behaviour, and loop budgets — with no network and no API keys.

## What "correct" means for one agent

A single-agent test can honestly promise four things:

1. **Shape** — the output parses as the structure the caller asked for (a string, a dict of the conversation with `output_type="dict"`, or a validated schema).
2. **Tool discipline** — when the task requires a tool, the agent requests it with arguments that satisfy the tool's own contract; when it does not, the agent does not invent calls.
3. **Budget** — the run terminates inside its `max_loops` and token budget on every input in the suite, including adversarial ones.
4. **Failure behaviour** — malformed model output raises the framework's typed errors (for schema output, `AgentOutputSchemaError`, which carries the raw reply) instead of leaking a silent empty string downstream.

Anything beyond that — whether the prose is *good* — belongs to the evaluation layer, not unit tests.

## Isolate the model

Layers 1 and 2 replace the model with recorded or canned responses. The practical pattern is a thin stub at the boundary your application already owns: construct the `Agent` exactly as production does, then substitute the model callable with one that returns scripted replies in order.

```python
import pytest
from swarms.structs.agent import Agent


def make_agent(model):
    return Agent(
        agent_name="Research-Agent",
        system_prompt="You research a topic and return a short brief.",
        model_name=model,
        max_loops=1,
    )


def test_agent_returns_non_empty_brief(canned_model):
    agent = make_agent(canned_model(["A concise brief about tidal energy."]))
    out = agent.run(task="Write a brief about tidal energy.")
    assert isinstance(out, str) and out.strip()
```

The stub should record every prompt it receives, so a failing test can print what the model actually saw.

## Assert on the contract, not the prose

```python
def test_agent_output_is_dict_when_requested(canned_model):
    agent = make_agent(canned_model(["Done."]))
    agent.output_type = "dict"
    out = agent.run(task="Summarise this document.")
    assert isinstance(out, dict)
    assert out  # conversation history is present and inspectable
```

For schema-constrained agents, feed the stub a deliberately malformed reply and assert the typed error surfaces with the raw reply attached — that attachment is what makes production incidents debuggable.

## Budget tests

- Run the suite's longest task with `max_loops=1` and assert completion; loop behaviour itself gets one dedicated test with a small explicit budget.
- Give every test a timeout. An agent test that hangs is a CI outage, not a slow test.
- Call `agent.reset()` between cases, or build a fresh agent per test: runs on one `Agent` share its conversation, and leaked context is the most common cause of "passes alone, fails in the suite".

## Checklist

- [ ] Model replaced by a recording stub; no keys, no network.
- [ ] Shape asserted for each `output_type` the application uses.
- [ ] One malformed-output test asserting the typed error and its raw reply.
- [ ] Fresh agent (or `reset()`) per case; suite passes in any order.
- [ ] Timeouts set; `max_loops` bounded in every test.
