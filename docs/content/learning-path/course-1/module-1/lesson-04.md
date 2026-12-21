---
title: 04- Tool calling from scratch
tags:
  - Mission Lesson
---

## Why

An agent is a model that can act. Tool calling is how a text-only model *"acts"*, it writes a structured request, your harness executes it, and the result goes back into the context.

## Learn

- Tool specifications: name, description, schema for the parameters
- How a text-only model *"calls"* a tool: structured text your harness parses
- Native tool-calling formats vs prompt-based formats
- The ReAct pattern: reason, act, observe
- Dispatch, results and errors back into the conversation
- Stop conditions and step budgets

## Materials

- Yao et al. 2022, ["ReAct: Synergizing Reasoning and Acting in Language Models"](https://arxiv.org/abs/2210.03629), section 1–3 and figure 1.
- Anthropic 2024, ["Building effective agents"](https://www.anthropic.com/research/building-effective-agents), the sections on the augmented LLM and on agents.
- Ollama documentation on [tool calling](https://docs.ollama.com/capabilities/tool-calling); skim one hosted provider's tool, use docs for comparison.

## Lesson paper

Karpas et al. 2022, ["MRKL Systems: A modular, neuro-symbolic architecture"](https://arxiv.org/abs/2205.00445), an early design for routing language-model requests to external tools.

## Mission

- Your research assistant can call two tools, a calculator and a notes search over a folder of text files, chosen by the model, executed by your harness, with results fed back until the task is done.
- Math track activities.

## Checkpoints

- S1: You can explain on paper, with a sequence diagram, everything that happens between *"user asks"* and *"final answer"* when a tool is used.
- S2: Your tool-specification format and the parser for the model's tool requests exist, with tests on 10 hand-written model outputs (valid, malformed, unknown tool).
- S3: The loop runs end to end: the model requests a tool, your harness executes it, the result returns, the model answers.
- S4: Unknown tools, bad arguments and tool exceptions go back to the model as messages; a step budget stops runaway loops.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- If the model only produces text, where exactly does *"calling a tool"* happen?
- What should the model see when a tool fails, the raw exception, or something else? Why?
- How does your harness decide the agent is done?
- What should happen when the model invents a tool that doesn't exist?

## If stuck

- Trace ReAct's figure 1 example by hand, step by step.
- Print the full message list sent to the model at every step, most bugs are visible there.
- Compare the tool-call format in your local model's docs with what it actually outputs.

## Done when

### Core

- 10 test tasks (5 need a tool, 5 don't) succeed at least 8 of 10 times with your local modelP
- Parser tests pass
- One failure is analyzed in the notebook.

## Stretch

The same 10 tasks with the model's native tool-calling format, compared with your prompt-based one.

## AI help

None: the loop, parser and dispatcher are the heart of this module.
