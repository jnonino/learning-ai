---
title: "38- Attention: memory you can look up"
tags:
  - Mission Lesson
---

## Why

Attention lets every position look up any earlier position by content, a soft, learned lookup table. It is the core of every modern language model.

## Learn

- Queries, keys and values
- Scaled dot-product attention; why divide by $\sqrt{d}$ (a variance argument, like initialization)
- Causal masking
- Attention as a content-addressable memory read
- Multi-head attention

## Materials

- 3Blue1Brown, [*Neural Networks*](https://youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi&si=oMDN02npaIJLtdPp), chapter 6, "Attention in transformers, step-by-step"
- Bahdanau, Cho & Bengio 2014, ["Neural Machine Translation by Jointly Learning to Align and Translate"](https://arxiv.org/abs/1409.0473), sections 1–3
- Jay Alammar, ["The Illustrated Transformer"](https://jalammar.github.io/illustrated-transformer/), the self-attention sections
- Prince, [*Understanding Deep Learning*](https://mitpress.mit.edu/9780262048644/understanding-deep-learning/), chapter 12 "Transformers", the self-attention sections

## Lesson paper

Luong, Pham & Manning 2015, ["Effective Approaches to Attention-based Neural Machine Translation"](https://arxiv.org/abs/1508.04025), the dot-product attention variants that led to Transformers.

## Mission

Scaled dot-product attention with a causal mask and a multi-head wrapper, tested against PyTorch's implementation and for causality, with attention heatmaps on a toy copy task.

## Checkpoints

- S1: You can compute attention for 3 tokens by hand.
- S2: Test plan: equality with the reference, causality, shapes. On paper: why dot products of d-dimensional random vectors grow like $\sqrt{d}$.
- S3: Attention and multi-head work.
- S4: Tests pass; heatmaps on the copy task.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why does attention need a causal mask during training?
- What would happen without the $\sqrt{d}$ scaling?
- In what sense is attention a memory, and what is its capacity limited by?

## If stuck

- Test causality by changing one future token and checking that past outputs don't change.

## Done when

### Core

- All tests pass
- Heatmaps show the model looking back at the token it copies

### Stretch

Two problems on self-attention from the end of [*Understanding Deep Learning*](https://mitpress.mit.edu/9780262048644/understanding-deep-learning/), chapter 12.

## AI help

Heatmap plotting.
