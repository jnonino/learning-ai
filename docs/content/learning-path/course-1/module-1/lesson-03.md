---
title: "03- Structured output: making the model answer in JSON"
tags:
  - Mission Lesson
---

## Why

Your agent's code must read what the model says. Structured output (text that follows a schema) is the bridge between free text and reliable programs.

## Learn

- JSON and JSON Schema
- Prompting for structured output
- Constrained (guided) decoding: what *"JSON mode"* does conceptually
- Validation and error messages
- Retries with feedback; failure rate as a metric

## Materials

- JSON Schema, ["Getting started"](https://json-schema.org/learn) guide
- Ollama documentation on [structured outputs](https://docs.ollama.com/capabilities/structured-outputs) (the format parameter)
- Pydantic documentation, [models](https://pydantic.dev/docs/validation/dev/concepts/models/) and [validation](https://pydantic.dev/docs/validation/latest/get-started/)

## Lesson paper

Willard & Louf 2023, ["Efficient Guided Generation for Large Language Models"](https://arxiv.org/abs/2307.09702), explains how constrained decoding forces valid output.

## Mission

- A function that asks the model for an answer matching a schema (for example a paper's title, authors, year and three key claims), validates it, retries with the validation error when it fails, and reports its failure rate.
- Math track activities.

## Checkpoints

- S1: You can explain why free text is hard to parse and what constrained decoding changes.
- S2: Your *"paper summary"* schema and retry policy are written down.
- S3: The function works on 10 paper abstracts.
- S4: Failure rates with and without constrained decoding are measured (3 runs each).
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why might a model produce invalid JSON even when asked clearly?
- What does a retry cost in time and tokens?
- When is valid JSON still a wrong answer?

## If stuck

- Validate a few model outputs in a [REPL](https://en.wikipedia.org/wiki/Read–eval–print_loop) before wiring up retries.
- Read your model's documentation on JSON or format modes.

## Done when

### Core

- At least 9 of 10 abstracts produce valid, schema-conforming summaries (with retries)
- Failure rates with and without constraints are in the notebook.

## Stretch

Keep the raw counts (attempts until success per abstract), you will model them as a probability distribution in Lesson 15.

## AI help

None should be needed.
