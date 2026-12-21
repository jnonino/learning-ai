---
title: "08- Multi-step tasks: planning, budgets and traces"
tags:
  - Mission Lesson
---

## Why

Real research questions need several steps: search, read, compute, write. The harness (the code around the model) decides how steps happen, when to stop and what to do when something fails.

## Learn

- Workflows (fixed steps) vs agents (the model chooses the steps)
- Task decomposition and planning prompts
- Budgets: steps, time and tokens
- Failure modes: loops, giving up, hallucinated tool results
- Traces and logs for debugging, observability for agents
- Human confirmation before risky actions

## Materials

- Anthropic 2024, ["Building effective agents"](https://www.anthropic.com/research/building-effective-agents), workflows vs agents and the patterns section
- Lilian Weng 2023, ["LLM Powered Autonomous Agents"](https://lilianweng.github.io/posts/2023-06-23-agent/), the planning section

## Lesson paper

Yao et al. 2023, ["Tree of Thoughts: Deliberate Problem Solving with Large Language Models"](https://arxiv.org/abs/2305.10601), planning as search over intermediate steps.

## Mission

- Your assistant handles multi-step research tasks (for example: find the three papers in your library about a topic, compare their methods, and compute a number from one table) with a visible plan, a step budget, full traces saved to disk, and your confirmation before any action that writes outside its scratch folder.
- Math track activities.

## Checkpoints

- S1: You can explain workflow vs agent and decide which parts of your assistant should be which.
- S2: Your trace format and stop rules are designed.
- S3: Multi-step tasks run and leave complete traces.
- S4: Three forced failures (a tool error, empty retrieval, a loop) are handled gracefully.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- When is a fixed workflow better than letting the model plan?
- What must a trace record so you can debug a bad answer a week later?
- Which actions should always need your confirmation?

## If stuck

- Start with two-step tasks.
- Read a failing trace from the end backwards.

## Done when

### Core

- At least 3 of 5 multi-step tasks complete within budget
- Traces are saved
- The three forced failures are handled.

### Stretch

A small trace viewer (terminal or HTML).

## AI help

The trace viewer.
