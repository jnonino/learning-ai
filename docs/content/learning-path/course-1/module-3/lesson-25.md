---
title: Calculus pit stop, derivatives, gradients and the chain rule
tags:
  - Mission Lesson
---

## Why

Learning is adjusting numbers to reduce an error, and gradients say which way to adjust them. Everything in this module rests on this lesson.

## Learn

- The derivative as a local slope
- Partial derivatives and the gradient (direction of steepest ascent)
- The chain rule for scalars and for compositions of functions
- Jacobians and their shapes
- Finite differences: forward vs central; truncation vs round-off error

## Materials

- 3Blue1Brown, [*Essence of Calculus*](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr), chapters 1–4
- [*Mathematics for Machine Learning*](https://mml-book.github.io/), sections 5.1–5.3
- Parr & Howard, ["The Matrix Calculus You Need for Deep Learning"](https://arxiv.org/abs/1802.01528), sections 1–4

## Lesson paper

Christopher Olah 2015, ["Calculus on Computational Graphs: Backpropagation"](https://colah.github.io/posts/2015-08-Backprop/) (blog), the chain rule on graphs, explained visually.

## Mission

A `check_grad` tool (central differences, relative error) and hand-derived gradients for four functions, $\|Ax - b\|^2$, sigmoid, softmax and softmax cross-entropy, all verified on the CPU in float64.

## Checkpoints

- S1: You can explain a gradient geometrically and state the chain rule in words.
- S2: The four gradients are derived on paper.
- S3: `check_grad` works and reports relative error.
- S4: All four gradients pass; a plot of finite-difference error vs step size.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why do central differences beat forward differences?
- Why can a step size be too small?
- What is the shape of the gradient of a scalar loss with respect to a matrix?

## If stuck

- Check shapes before values.
- Run checks in float64 on the CPU, Apple's GPU backend has no float64.

## Done when

### Core

- All four gradients pass check_grad with relative error below $10^{-6}$
- The step-size plot is committed.

### Stretch

The Jacobian of softmax derived and checked.

## AI help

Plotting only (the same for every lesson in this module).
