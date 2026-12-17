---
title: Backpropagation by hand, computational graphs
tags:
  - Mission Lesson
---

## Why

Backpropagation is the chain rule applied to a graph of operations. Doing it by hand once makes every framework transparent forever.

## Learn

- Computational graphs
- Forward and backward passes
- Local derivatives and the chain rule on a graph
- Gradient accumulation when a value is reused
- Topological ordering
- Why reverse mode is the efficient one for a scalar loss

## Materials

- Andrej Karpathy, [*Neural Networks: Zero to Hero*](https://karpathy.ai/zero-to-hero.html), lesson 1 (micrograd), first half. Watch, close it, then write your own.
- [Stanford CS231n notes](https://cs231n.github.io), "Backpropagation, Intuitions"
- 3Blue1Brown, [*Neural Networks*](https://youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi&si=oMDN02npaIJLtdPp), chapters 3–4

## Lesson paper

Rumelhart, Hinton & Williams 1986, ["Learning representations by back-propagating errors"](https://www.nature.com/articles/323533a0), the paper that made backpropagation famous.

## Mission

Three backward passes done by hand on drawn graphs, and the first version of a scalar autograd Value class (+, ×, tanh) that reproduces them.

## Checkpoints

- S1: You can explain why reverse mode is efficient for a scalar loss.
- S2: Three graphs worked by hand.
- S3: Value class with +, × and backward.
- S4: tanh added; code matches your hand results and check_grad.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- What happens to the gradient when a value is used twice?
- Why must nodes be processed in reverse topological order?

## If stuck

- Draw the graph before writing code.

## Done when

### Core

Your code matches your hand-derived gradients on all three graphs.

### Stretch

A fourth graph with a value reused three times.

## AI help

Plotting only (the same for every lesson in this module).
