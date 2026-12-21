---
title: "30- Tensor autograd I: Broadcasting and elementwise operations"
tags:
  - Mission Lesson
---

## Why

Real models need tensors, not scalars. Broadcasting and its backward pass are where most people's understanding of frameworks stops, yours won't. This lesson and the next build one framework in two steps.

## Learn

- Tensors vs scalars
- Vector–Jacobian products: why frameworks never build full Jacobians
- `Elementwise` operations and their backward passes
- Broadcasting, and its backward: summing over the broadcast axes
- The backward of sum

## Materials

- CMU 10-414/714 [*Deep Learning Systems*](https://dlsyscourse.org/lectures/) (dlsyscourse.org), the lecture "Automatic Differentiation"
- NumPy documentation, ["Broadcasting"](https://numpy.org/doc/stable/user/basics.broadcasting.html)
- [*Mathematics for Machine Learning*](https://mml-book.github.io/), section 5.3 (gradients of vector-valued functions)

## Lesson paper

Paszke et al. 2019, ["PyTorch: An Imperative Style, High-Performance Deep Learning Library"](https://arxiv.org/abs/1912.01703), the design of the framework you are re-creating.

## Mission

A Tensor class wrapping NumPy arrays, with an operation graph and vector–Jacobian products for add, mul, neg, exp, log, relu and sum, correct under broadcasting, each checked with `check_grad`.

## Checkpoints

- S1: You can explain a vector–Jacobian product and why it is all backpropagation needs.
- S2; On paper: the backward of $a + b$ when $a$ has shape $(3, 1)$ and $b$ has shape $(4,)$, with every shape written out; the list of operations and the test plan.
- S3: The Tensor class, the graph and the `elementwise` operations work.
- S4: Broadcasting gradients pass `check_grad` for five hand-picked shape pairs.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why is the gradient of a broadcast a sum?
- What breaks, silently, if you forget it?

## If stuck

- Write the shapes of every input and every gradient on paper first.
- A gradient always has the shape of the thing it is the gradient of.

## Done when

### Core

All seven operations pass `check_grad`, including the five broadcast cases.

## Stretch

Division and power.

## AI help

None needed, this lesson is about understanding the framework, not writing it.
