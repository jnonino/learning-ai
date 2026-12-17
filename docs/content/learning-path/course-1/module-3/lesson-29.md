---
title: A tiny autograd engine that trains a network
tags:
  - Mission Lesson
---

## Why

A complete engine that trains a real neural network, small enough to understand every line.

## Learn

- Neurons, layers and multilayer perceptrons
- Nonlinearities (tanh, ReLU); why ReLU networks are piecewise linear
- The training loop: forward, loss, zero_grad, backward, step
- Testing an engine against a reference

## Materials

- Andrej Karpathy, [*Neural Networks: Zero to Hero*](https://karpathy.ai/zero-to-hero.html), lesson 1 (micrograd), the second half
- Baydin et al. 2018, ["Automatic Differentiation in Machine Learning: a Survey"](https://arxiv.org/abs/1502.05767), sections 1–3
- Prince, [*Understanding Deep Learning*](https://mitpress.mit.edu/9780262048644/understanding-deep-learning/), chapter 3 "Shallow neural networks", the figures on piecewise-linear functions

## Lesson paper

LeCun, Bottou, Orr & Müller 1998, ["Efficient BackProp"](https://www.researchgate.net/publication/2811922_Efficient_BackProp), practical training tricks that still hold.

## Mission

- The engine completed (pow, exp, log, relu, topological backward), Neuron/Layer/MLP classes, and a network that learns a 2-D classification task (make_moons) to 100% training accuracy.

## Checkpoints

- S1: You can explain the training loop line by line.
- S2: Test plan: every operation against torch.autograd.
- S3: Engine and MLP work.
- S4: Moons solved; decision-boundary plot; all tests pass.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- What does each neuron contribute to the decision boundary?
- Why is a scalar engine slow, and what would make it fast?

## If stuck

- Test each operation alone before training.

## Done when

### Core

- All operations match PyTorch
- Moons reach 100% training accuracy

### Stretch

An animation of the decision boundary during training, for your post.

## AI help

Plotting only (the same for every lesson in this module).
