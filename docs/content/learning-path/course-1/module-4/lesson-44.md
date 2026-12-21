---
title: "44- Real weights in your code: GPT-2 small"
tags:
  - Mission Lesson
---

## Why

If your implementation can run real GPT-2 weights and produce the same outputs, you truly understand the architecture, and you have a real model to study in later courses. For a portfolio, "matches the reference to $10^{-4}$" is the kind of claim a reviewer can check.

## Learn

- GPT-2 details: GELU, LayerNorm placement, tied embeddings
- Mapping pretrained weights to your own modules
- Numerical equivalence testing
- Finding a discrepancy by bisection: comparing activations layer by layer

## Materials

- Radford et al. 2019, ["Language Models are Unsupervised Multitask Learners"](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) (GPT-2)
- Andrej Karpathy 2024, ["Let's reproduce GPT-2 (124M)"](https://www.youtube.com/watch?v=l8pRSuU81PU), the first ~45 minutes
- Sebastian Raschka 2024, [*Build a Large Language Model (From Scratch)*](https://www.manning.com/books/build-a-large-language-model-from-scratch), chapter 5, loading pretrained weights

## Lesson paper

Wolf et al. 2020, ["HuggingFace's Transformers: State-of-the-Art Natural Language Processing"](https://arxiv.org/abs/1910.03771), the library whose weights you are now loading yourself.

## Mission

GPT-2 small's public weights loaded into your GPT, logits matching the reference implementation, and generation with your sampler and KV cache.

## Checkpoints

- S1: You can list every difference between your GPT and GPT-2.
- S2: Weight-mapping table written.
- S3: Weights load with no missing or unexpected parameters.
- S4: Logits match; generation works with your cache.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Which detail was hardest to match, and why?
- What does matching logits prove, and not prove?

## If stuck

- Compare activations layer by layer to find where outputs diverge.

## Done when

### Core

- Maximum logit difference below 1e-4 on a batch of prompts
- Generation works

### Stretch

The equivalence test runs in CI on a tiny random-weight model.

## AI help

None for the mapping, the download helper is plumbing.
