---
title: "33- Training well: initialization, normalization, regularization"
tags:
  - Mission Lesson
---

## Why

Networks that should work often don't. Initialization and normalization decide whether signals and gradients survive many layers, and diagnostics tell you what is wrong.

## Learn

- Xavier/He initialization and the variance argument behind them
- Activation and gradient statistics across layers
- `LayerNorm` and its backward pass
- Dropout and weight decay; overfitting
- Diagnostics: overfit one batch, gradient norms, dead ReLUs

## Materials

- Andrej Karpathy, [*Neural Networks: Zero to Hero*](https://karpathy.ai/zero-to-hero.html), lesson 4, "Activations & Gradients, BatchNorm", first half
- Glorot & Bengio 2010, ["Understanding the difficulty of training deep feedforward neural networks"](https://proceedings.mlr.press/v9/glorot10a.html), sections 1–4
- Prince, [*Understanding Deep Learning*](https://mitpress.mit.edu/9780262048644/understanding-deep-learning/), chapter 7 (gradients and initialization)

## Lesson paper

Ba, Kiros & Hinton 2016, ["Layer Normalization"](https://arxiv.org/abs/1607.06450), the normalization every Transformer uses.

## Mission

- Experiments with a 10-layer MLP showing activation and gradient histograms under bad and good initialization
- `LayerNorm` in your framework with its backward checked
- A regularization experiment on a small training set.

## Checkpoints

- S1: On paper, you derive why weights should scale like $1/\sqrt{\text{fan\_in}}$, using the variance of a sum of independent terms.
- S2: Experiment design.
- S3: Histograms for three initializations.
- S4: `LayerNorm` added and checked; regularization results.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- What happens to activations in a deep network with too-large weights?
- Why does normalization make training less sensitive to the learning rate?

## If stuck

- Log the mean and standard deviation of activations per layer.

## Done when

### Core

- Histograms and the `LayerNorm` gradient check are in the notebook
- The variance derivation is done

### Stretch

The regularization experiment (dropout and weight decay on 1,000 training examples).

## AI help

Plotting only.
