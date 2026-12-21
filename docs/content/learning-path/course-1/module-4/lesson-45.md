---
title: 45- One harness, many brains... and a public demo
tags:
  - Mission Lesson
---

## Why

Connect the dots. Seeing your own models inside your agent (and where they fall short) shows exactly what Course 2 is for. And your storyteller goes public: the first thing a stranger can try.

## Learn

- Interfaces and adapters: a model-agnostic harness
- Capability gaps: instruction following and tool use
- What pretraining alone gives you vs what post-training adds
- Model cards: saying what a model is, what it was trained on and what it can't do

## Materials

- Ouyang et al. 2022, ["Training language models to follow instructions with human feedback"](https://arxiv.org/abs/2203.02155), section 1
- Mitchell et al. 2019, ["Model Cards for Model Reporting"](https://arxiv.org/abs/1810.03993), sections 1–4
- Hugging Face Spaces documentation, [Gradio quickstart](https://gradio.app/guides/quickstart)
- Your Module 1 eval suite and traces

## Lesson paper

Wei et al. 2022, ["Finetuned Language Models Are Zero-Shot Learners"](https://arxiv.org/abs/2109.01652), why instruction tuning closes the gap you are about to measure.

## Mission

- One model interface in your harness that runs your local server model, your GPT-2 implementation and your storyteller
- A 15-task subset of your eval run on each
- Your storyteller exposed as a "tell a story" tool your agent can call
- A public storyteller demo with a model card and a one-page report explaining the gap.

## Checkpoints

- S1: You can explain why a base model doesn't follow instructions.
- S2: Interface designed; your written guess of each backend's success rate, before running.
- S3: All three backends work; the storyteller tool works inside the agent.
- S4: The eval subset is run on each; the demo is public; the gap report is written.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- What exactly fails when GPT-2 is the agent's brain?
- What would it take to fix it? (Write down your guess, Course 2 will test it.)

## If stuck

- Start with a single-step task with no tools.

## Done when

### Core

- Three backends behind one interface
- A results table
- A public demo with a model card and a one-page gap report

### Stretch

A fourth backend (a paid API model) behind the same interface.

## AI help

The demo page.
