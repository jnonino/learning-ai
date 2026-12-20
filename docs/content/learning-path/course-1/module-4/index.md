---
title: Your own Transformer, inside your agent
---

## Milestone

Your own GPT, trained on TinyStories over a few nights, with a KV cache you implemented, and GPT-2 small's real weights running in your code. Your harness runs any of your models behind one interface, your storyteller is public, and a short report explains, with numbers, why your own models can't yet be the agent's brain.

## Durable core

- Attention as a content-addressed lookup
- Residual connections and normalization
- The decoder-only Transformer
- Estimating compute and memory before a run
- Proving two implementations equal
- Seeds and variance in training results

## Vehicles (replace freely)

- PyTorch on MPS
- TinyShakespeare
- TinyStories
- GPT-2 small
- Hugging Face Spaces

## Hand-written core

Attention, the block, the GPT, the training loop, the KV cache, the weight mapping. AI help for the demo page, plots and data download.

## Post for this module

Title: *My own GPT inside my agent*

## Skill checkpoint

By the milestone lesson you can say:

- I can implement attention with a causal mask, a Transformer block and a GPT from scratch.
- I can explain what each part of the block does to the residual stream.
- I can estimate training compute ($\approx 6 \cdot \text{parameters} \cdot \text{tokens}$) and memory before launching a run.
- I can implement and verify a KV cache.
- I can load real pre-trained weights into my own implementation and prove it is correct.
- I can say whether a difference between two training runs is real.

## Math track - Singular Value Decomposition (SVD), optimization and review

- [*Mathematics for Machine Learning*](https://mml-book.github.io/), Deisenroth, Faisal & Ong. Chapters 4 and 7.

| Lessons | Read | Exercises |
|---|---|---|
| 37–40 | [*Mathematics for Machine Learning*](https://mml-book.github.io/) sections 4.5–4.6 (the singular value decomposition, matrix approximation) | 2–3 per week from the end of [*Mathematics for Machine Learning*](https://mml-book.github.io/) chapter 4 |
| 41–44 | [*Mathematics for Machine Learning*](https://mml-book.github.io/) sections 7.1 and 7.3 (gradient descent; convex optimization) | 2–3 per week from the end of [*Mathematics for Machine Learning*](https://mml-book.github.io/) chapter 7 |
| 45–48 | Cumulative review | Redo every exercise you marked this course; one from each earlier block |

## Lessons outline

| Lesson | Mini-project | Type |
|---|---|---|
| 37 | PyTorch, proven equal, and what seeds tell you | Mission |
| 38 | Attention, memory you can look up | Mission |
| 39 | The Transformer block | Mission |
| 40 | GPT I, the model | Mission |
| 41 | GPT II, training and generation | Mission |
| 42 | Compute accounting and the storyteller run | Mission |
| 43 | A KV cache in your GPT | Mission |
| 44 | Real weights in your code, GPT-2 small | Mission |
| 45 | One harness, many brains, and a public demo | Mission |
| 46 | Mini research project: one lesson, one question | Mission |
| 47 | Buffer: catch up or a side quest | Buffer |
| 48 | Milestone and course review: the full stack | Milestone |
