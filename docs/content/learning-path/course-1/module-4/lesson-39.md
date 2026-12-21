---
title: 39- The Transformer block
tags:
  - Mission Lesson
---

## Why

A Transformer is the same block stacked many times. Understanding one block line by line means understanding the whole model.

## Learn

- Residual connections and the residual stream
- LayerNorm; pre-norm vs post-norm
- The MLP sub-block
- Positional embeddings: why attention alone is blind to order
- Counting a Transformer's parameters

## Materials

- Vaswani et al. 2017, ["Attention Is All You Need"](https://arxiv.org/abs/1706.03762), section §3
- Sebastian Raschka 2024, [*Build a Large Language Model (From Scratch)*](https://www.manning.com/books/build-a-large-language-model-from-scratch) (Manning), chapter 4, implementing a GPT model
- Jay Alammar, ["The Illustrated Transformer"](https://jalammar.github.io/illustrated-transformer/), the block sections

## Lesson paper

He, Zhang, Ren & Sun 2016, ["Deep Residual Learning for Image Recognition"](https://arxiv.org/abs/1512.03385), sections 1–3, where residual connections come from.

## Mission

A pre-norm Transformer block with learned positional embeddings, a causality test for the whole block, and a parameter-count function that matches your hand calculation.

## Checkpoints

- S1: You can explain what each sub-layer adds to the residual stream.
- S2: Parameter count derived by hand.
- S3: The block works.
- S4: Causality test passes; code and hand counts match.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why do residual connections make deep stacks trainable?
- Where do most of a Transformer's parameters live?
- What would the model lose with no positional information at all?

## If stuck

- Compare your block with [Raschka's chapter 4](https://sebastianraschka.com/llms-from-scratch/ch04/) structure only after yours works.

## Done when

### Core

- Tests pass
- Parameter counts match exactly

### Stretch

- A post-norm option, and one paragraph on what changes.

## AI help

None.
