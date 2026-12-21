---
title: 42- Compute accounting and the storyteller run
tags:
  - Mission Lesson
---

## Why

Before training anything bigger, a research engineer estimates the cost. Then you launch the model others will actually play with.

## Learn

- Training compute $\approx 6 \cdot \text{parameters} \cdot \text{tokens}$
- Memory: parameters, gradients, optimizer state, activations
- Tokens per parameter; dataset size
- Measuring real throughput before planning
- Memory-mapped datasets; resumable multi-night runs with checkpoints

## Materials

- EleutherAI 2023, ["Transformer Math 101"](https://blog.eleuther.ai/transformer-math/) (blog)
- Kaplan et al. 2020, ["Scaling Laws for Neural Language Models"](https://arxiv.org/abs/2001.08361), section 2.1 (the `6ND` approximation)
- Eldan & Li 2023, ["TinyStories: How Small Can Language Models Be and Still Speak Coherent English?"](https://arxiv.org/abs/2305.07759)

## Lesson paper

Hestness et al. 2017, ["Deep Learning Scaling is Predictable, Empirically"](https://arxiv.org/abs/1712.00409), an early, clear look at scaling curves.

## Mission

- A written training plan with a compute and time estimate
- TinyStories tokenized into a memory-mapped file
- A 10–20M-parameter storyteller launched with resumable checkpoints.

## Checkpoints

- S1: By hand, you estimate FLOPs, memory and hours for your planned run, from a 5-minute throughput measurement.
- S2: Plan written (model size, tokens, nights, checkpoints).
- S3: Data tokenized. Train your BPE on a sample of the corpus; if encoding the full corpus with your tokenizer would take more than an hour, train the same algorithm with a fast library on the same sample, and record the choice.
- S4: The run is launched, killed once on purpose, and resumed correctly.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- How many tokens per parameter did you plan, and what does that mean?
- What is your laptop's real throughput as a fraction of what the hardware could do in theory?

## If stuck

- Measure tokens per second on a 5-minute run before planning the long one.

## Done when

### Core

- The plan with its estimate is committed before launch
- The tokenized dataset exists
- The run has survived one deliberate kill and resume

## Stretch

After the run: estimate vs reality, with one paragraph on where the estimate was wrong.

## AI help

Dataset download and the memory-mapping script.
