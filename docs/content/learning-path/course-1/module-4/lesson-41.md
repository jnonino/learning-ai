---
title: "41- GPT II: training and generation"
tags:
  - Mission Lesson
---

## Why

Now train it and make it write. Watching loss curves and samples improve is where it all becomes real.

## Learn

- The training loop for language models
- Warmup and learning-rate schedules
- Validation loss vs training loss; underfitting and overfitting
- Generation with your own sampler

## Materials

- Andrej Karpathy 2023, ["Let's build GPT: from scratch, in code, spelled out"](https://youtu.be/kCc8FmEb1nY), second half
- Raschka 2024, [*Build a Large Language Model (From Scratch)*](https://sebastianraschka.com/llms-from-scratch), chapter 5, pretraining on unlabeled data

## Lesson paper

Goyal et al. 2017, ["Accurate, Large Minibatch SGD: Training ImageNet in 1 Hour"](https://arxiv.org/abs/1706.02677), where learning-rate warmup was established.

## Mission

- A ~10M-parameter character-level GPT trained on TinyShakespeare on your laptop, with a small learning-rate sweep and 3 seeds for the best setting
- Text generated with your Module 2 sampler, compared with your Lesson 34 models on the same held-out split.

## Checkpoints

- S1: You can explain warmup and why it helps.
- S2: Training plan and sweep design.
- S3: Training runs; curves logged.
- S4: Sweep results with seeds; samples at two temperatures; the comparison table.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- How do you know whether the model is underfitting or overfitting?
- How does its held-out loss compare with your bigram and MLP models, and what explains the gap?

## If stuck

- Lower the learning rate first when the loss spikes.

## Done when

### Core

- Held-out loss with an interval over 3 seeds, below your MLP language model's
- Samples in the notebook

### Stretch

A fourth learning rate that diverges, with the loss curve kept for your post.

## AI help

Plotting.
