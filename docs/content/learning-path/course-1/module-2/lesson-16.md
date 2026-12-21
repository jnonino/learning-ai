---
title: 16- Logits, `Softmax` and log-probabilities
tags:
  - Mission Lesson
---

## Why

At every step a model outputs one score per token, the **logits**. `Softmax` turns them into a categorical distribution. This is the most important formula you will use this course.

## Learn

- Logits as unnormalized scores
- `Softmax` and its properties (adding a constant changes nothing)
- Log-probabilities and why we work with logs
- Numerical stability: the `log-sum-exp` trick
- Reading the top next-token probabilities of a real model
- Calibration: when a probability can be trusted as a probability

## Materials

- 3Blue1Brown, [*Neural Networks*](https://youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi&si=oMDN02npaIJLtdPp), chapter 5 "But what is a GPT?", the part on `Softmax` and temperature
- Prince, [*Understanding Deep Learning*](https://mitpress.mit.edu/9780262048644/understanding-deep-learning/), chapter 5 "Loss functions", the sections on multiclass classification
- Hugging Face transformers documentation, [getting model outputs (logits) for a prompt](https://huggingface.co/docs/transformers/en/main_classes/output)

## Lesson paper

Guo et al. 2017, ["On Calibration of Modern Neural Networks"](https://proceedings.mlr.press/v70/guo17a.html), when a model's probabilities can be trusted.

## Mission

A next-token probe: for any prompt, your code gets the logits of a small open model (Qwen3-0.6B or GPT-2) and shows the top-10 next tokens with probabilities you compute yourself with a stable `Softmax`. Your harness logs the probability of each chosen token during an agent run. This log is the first view of your agent inspector.

## Checkpoints

- S1: On paper, you prove that `Softmax` is unchanged by adding a constant and derive log-sum-exp.
- S2: The probe's output format and the inspector's log format are designed.
- S3: The probe works and matches the library's `Softmax` (CPU float64 test).
- S4: Inspector v0: chosen-token probabilities are logged for one full agent run.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why does a naive `Softmax` overflow, and how does log-sum-exp fix it?
- Where in an agent run is the model least certain?
- What is the probability of a whole sentence, in terms of token probabilities?

## If stuck

- Run the probe on a one-word prompt and check the top tokens make sense.
- Compare your numbers with the library's `Softmax` on CPU in float64.

## Done when

### Core

- The probe matches the library to 1e-6
- The inspector log exists for one agent run

### Stretch

Two end-of-chapter problems from [*Understanding Deep Learning*](https://mitpress.mit.edu/9780262048644/understanding-deep-learning/) chapter 5 on `Softmax` and cross-entropy.

## AI help

The inspector's display code.
