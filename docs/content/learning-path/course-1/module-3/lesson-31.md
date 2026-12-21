---
title: "31- Tensor autograd II: matmul, reductions and property tests"
tags:
  - Mission Lesson
---

## Why

With matrix multiplication and a stable log-sum-exp, your framework can express a neural network. Property-based tests on random shapes are how you come to trust it, the same way real frameworks are tested.

## Learn

- The backward of `matmul`, with shapes
- `Reshape`, `transpose` and `mean`
- A numerically stable `log-sum-exp` and cross-entropy
- Property-based testing: random shapes, random values, one invariant
- Testing against a reference implementation

## Materials

- CMU 10-414/714 [*Deep Learning Systems*](https://dlsyscourse.org/lectures/) (dlsyscourse.org), the lecture "Automatic Differentiation Implementation"
- Andrej Karpathy, [*Neural Networks: Zero to Hero*](https://karpathy.ai/zero-to-hero.html), lesson 5, "Becoming a Backprop Ninja", first half
- Hypothesis documentation, the [quick-start guide](https://hypothesis.readthedocs.io/en/latest/quickstart.html)

## Lesson paper

Griewank 2012, ["Who Invented the Reverse Mode of Differentiation?"](https://ems.press/books/dms/251/4949), a short history showing that backpropagation is older and more general than neural networks.

## Mission

Your framework gains `matmul`, `reshape`, `transpose`, `mean` and `logsumexp`, with property-based tests on random shapes against PyTorch. Your Lesson 27 router is retrained with it and gives the same result as the NumPy version.

## Checkpoints

- S1: You can derive the backward of $Y = XW$, including shapes.
- S2: On paper: the backward of `logsumexp`; the property each test will check.
- S3: The new operations work and pass `check_grad`.
- S4: Random-shape tests pass for every operation in the framework; the router is retrained on it.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why does the backward of `matmul` involve a transpose?
- What did the random tests catch that your hand-picked cases didn't?

## If stuck

- Derive the `matmul` backward for a $2\times3$ times $3\times2$ example by writing out every entry.

## Done when

### Core

- Random-shape gradient tests pass for every operation
- The router trained on your framework matches the NumPy router's accuracy

### Stretch

Indexing (gather) with its backward.

## AI help

Not needed, this lesson is about understanding the framework, not writing it.
