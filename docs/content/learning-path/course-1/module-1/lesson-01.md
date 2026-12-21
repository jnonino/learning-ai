---
title: 01- Set up your lab and meet your local model
tags:
  - Mission Lesson
---

## Why

You need a place to build, test and write, and a model to talk to. Running a model on your own laptops makes it concrete: it is a program that turns text into text, and you control every knob.

## Learn

- How a research repository is organized: source code, tests, experiments, notes
- Reproducible Python environments (uv and lockfiles)
- What a local inference server is (e.g., [Ollama](https://ollama.com/)) and its HTTP API
- A language model as a black box: prompt in, tokens, text out; context length and temperature as knobs
- Quantization in one idea: why a 4-bit 8B model fits in your memory

## Materials

- Andrej Karpathy 2023, "[Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g)", the first 30 minutes
- [Ollama documentation](https://docs.ollama.com), quickstart and REST API
- [uv documentation](https://docs.astral.sh/uv/), "Getting started"
- Chip Huyen 2025, [*AI Engineering*](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) (O'Reilly), chapter 2 "Understanding Foundation Models", skim the sampling section

## Lesson paper

Bommasani et al. 2021, ["On the Opportunities and Risks of Foundation Models"](https://arxiv.org/abs/2108.07258) to learn what a "foundation model" is and why one model can serve many tasks.

## Mission

- A "lab" repository with tests and CI; a local model (for example Qwen3 8B in 4-bit) running behind a local server; and a small script that sends a prompt over HTTP and prints the reply with timing and token counts.
- Math track activities.

## Checkpoints

- S1: You can explain in your own words what a language model does at inference time (text in, tokens, next-token prediction, text out) and what the local server adds.
- S2: Your repo layout is decided and documented in the README, notes/ideas.md, notes/recall.md and papers/log.md exist (templates in the Program Guide).
- S3: The local model answers prompts from your script; you have recorded tokens per second for three prompt lengths.
- S4: Tests and CI run on every push, including one test that uses a fake model so CI never needs the real one.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Where does the model *"live"* while it runs, which files, which memory, which process?
- What changes when you raise the temperature, and why would an agent usually want it low?
- Why should your tests not depend on the real model?

## If stuck

- If memory is tight, pick a smaller model (3–4B parameters), the program works the same.
- `pytest` documentation on fixtures and `monkeypatching` (for the fake model).

## Done when

### Core

- CI is green
- Your script returns a reply with timing and token counts
- The README explains the layout

### Stretch

A second model size timed on the same prompts

## AI help

CI configuration and repository boilerplate. This lesson is mostly setup you already know: test out of it quickly.
