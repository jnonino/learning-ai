---
title: 37- PyTorch, proven equal, and what seeds tell you
tags:
  - Mission Lesson
---

## Why

From here on you use PyTorch, but only after proving it computes the same thing as the framework you wrote. And since training is random, comparing two choices needs several seeds and an interval, exactly like comparing two agents.

## Learn

- PyTorch tensors, `autograd`, `nn.Module` and the MPS device
- Equivalence testing between two implementations
- Sources of randomness: initialization, data order, dropout
- Seeds; mean, standard error and intervals for training results
- How many seeds a comparison needs

## Materials

- PyTorch tutorials, ["Learn the Basics"](https://docs.pytorch.org/tutorials/beginner/basics/intro.html)
- Bouthillier et al. 2021, ["Accounting for Variance in Machine Learning Benchmarks"](https://arxiv.org/abs/2103.03098), the introduction and the figure on sources of variance
- Your Lesson 9 statistics module

## Lesson paper

Dodge et al. 2020, ["Fine-Tuning Pretrained Language Models: Weight Initializations, Data Orders, and Early Stopping"](https://arxiv.org/abs/2002.06305), how much results move with the random seed.

## Mission

- Your `MNIST MLP` ported to PyTorch with identical losses for 100 steps from the same initial weights
- Then SGD vs Adam vs AdamW on Fashion-MNIST over 5 seeds each, with intervals and a statement of what 5 seeds can detect

## Checkpoints

- S1: You can list every source of randomness in your training.
- S2: Equivalence-test design; the comparison plan written before running.
- S3: Losses match for 100 steps.
- S4: The optimizer comparison with intervals, and the smallest difference 5 seeds could detect given the spread you observed.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Which of your expected differences survived the intervals?
- Why might the same seed give different results on CPU and MPS?
- In Lesson 32 you compared optimizers with one seed. Does the conclusion hold?

## If stuck

- Copy weights from your framework into PyTorch rather than relying on equal seeds.

## Done when

### Core

Matching losses (to float32 tolerance) for 100 steps; a results table with intervals and a conclusion

### Stretch

Your Lesson 34 MLP language model ported too, with matching perplexity.

## AI help

Plotting.
