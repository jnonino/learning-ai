---
title: How models learn
---

## Milestone

Your own deep-learning framework trains real networks: a tool router inside your agent that picks the right tool from the query, and a character-level language model, both trained with code you wrote end to end and tested against PyTorch.

## Durable core

- Derivatives, gradients and the chain rule
- Least squares and its geometry
- Gradient descent and why it diverges
- Maximum likelihood
- Backpropagation as reverse-mode automatic differentiation
- Initialization and normalization as variance arguments

## Vehicles (replace freely)

- NumPy
- MNIST
- TinyShakespeare
- PyTorch as the reference to test against

## Hand-written core

**Everything**. This module is the reason the models exists. AI help is for plots only.

The idea is to learn backpropagation with nothing hidden, and to understand how models learn. You will implement a deep-learning framework from scratch, train a tool router and a character-level language model with it, and verify every gradient numerically and every model against a reference implementation.

## Post for this module

Title: *How models learn: from derivatives to my own framework*

## Skill checkpoint

By the milestone lesson you can say:

- I can derive gradients with the chain rule and verify them numerically.
- I can solve least squares in closed form, explain it as a projection, and explain when gradient descent on it diverges.
- I can derive the gradient of softmax cross-entropy (p − y) from scratch, and explain cross-entropy as maximum likelihood.
- I can implement backpropagation, from a scalar engine to tensors with broadcasting.
- I can explain initialization, normalization and optimizers (SGD, momentum, Adam) and diagnose a network that doesn't train.

## Math Track - Vector Calculus and Eigenvalues

**Math track — ** (MML ch. 5, ch. 3 and ch. 4)
- [*Mathematics for Machine Learning*](https://mml-book.github.io/), Deisenroth, Faisal & Ong. Chapters 3, 4 and 5.

| Lessons | Read | Exercises |
|---|---|---|
| 25–28 | [*Mathematics for Machine Learning*](https://mml-book.github.io/) sections 5.1–5.3 (differentiation, partial derivatives and gradients, gradients of vector-valued functions) | 2–3 per week from the end of [*Mathematics for Machine Learning*](https://mml-book.github.io/) chapter 5 |
| 29–32 | [*Mathematics for Machine Learning*](https://mml-book.github.io/) sections 5.4–5.6 (gradients of matrices, useful identities, backpropagation and automatic differentiation) | 2–3 per week from the end of [*Mathematics for Machine Learning*](https://mml-book.github.io/) chapter 5 |
| 33–36 | [*Mathematics for Machine Learning*](https://mml-book.github.io/) sections 3.5–3.8 (orthonormal bases, orthogonal projections) and sections 4.2, 4.4 (eigenvalues, eigendecomposition) | 2–3 per week from the end of [*Mathematics for Machine Learning*](https://mml-book.github.io/) chapters 3–4 |

## Lessons Outline

| Lesson | Mini-project | Type |
|---|---|---|
| 25 | Calculus pit stop: derivatives, gradients and the chain rule | Mission |
| 26 | Linear regression two ways: least squares and gradient descent | Mission |
| 27 | Classification: a tool router for your agent | Mission |
| 28 | Backpropagation by hand: computational graphs | Mission |
| 29 | A tiny autograd engine that trains a network | Mission |
| 30 | Tensor autograd I: broadcasting and elementwise operations | Mission |
| 31 | Tensor autograd II: matmul, reductions and property tests | Mission |
| 32 | Modules, optimizers and a real dataset | Mission |
| 33 | Training well: initialization, normalization, regularization | Mission |
| 34 | Your first neural language models | Mission |
| 35 | Buffer: catch up or a side quest | Buffer |
| 36 | Milestone: your framework trains real models | Milestone |
