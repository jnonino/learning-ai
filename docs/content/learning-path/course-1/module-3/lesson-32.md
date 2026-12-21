---
title: 32- Modules, optimizers and a real dataset
tags:
  - Mission Lesson
---

## Why

With modules and optimizers, your framework becomes something you can train real models with.

## Learn

- Parameters and modules; Linear, `ReLU`, Sequential
- Minibatches and data loaders
- `SGD`, momentum and weight decay
- `Adam`: moment estimates and bias correction
- Overfitting a tiny subset as the first test of any training code

## Materials

- Kingma & Ba 2014, ["Adam: A Method for Stochastic Optimization"](https://arxiv.org/abs/1412.6980), sections 1–3
- Gabriel Goh 2017, ["Why Momentum Really Works"](https://distill.pub/2017/momentum/) (Distill), play with the interactive figures
- CMU 10-414 homework 2 handout, read as a specification

## Lesson paper

Sutskever, Martens, Dahl & Hinton 2013, ["On the importance of initialization and momentum in deep learning"](https://proceedings.mlr.press/v28/sutskever13.html), why momentum and initialization matter together.

## Mission

Modules and optimizers in your framework, and a 2-layer Multi-Layer Perceptron (MLP) on [MNIST dataset](https://www.tensorflow.org/datasets/catalog/mnist) above 97% test accuracy.

## Checkpoints

- S1: You can explain `Adam`'s update and its bias correction, and what momentum does in a long, narrow valley.
- S2: Module and Parameter design; on paper, the first two `Adam` steps for a single parameter.
- S3: The MLP overfits 100 examples, then trains on MNIST.
- S4: Above 97% test accuracy; `SGD`, momentum and `Adam` compared on one plot.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why does `Adam` usually converge faster than `SGD` here?
- What does weight decay do to the weights?
- Your one-plot comparison uses one seed each. What can you conclude from it, and what can't you? (Lesson 37 answers this properly.)

## If stuck

- Overfit 100 examples first.

## Done when

### Core

- Above 97% MNIST test accuracy with your framework
- Your `Adam`'s first steps match your paper calculation

### Stretch

- Your optimizers match PyTorch's on a small problem for 20 steps.

## AI help

None needed.
