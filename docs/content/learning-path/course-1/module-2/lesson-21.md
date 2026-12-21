---
title: 21- The context window and the KV cache
tags:
  - Mission Lesson
---

## Why

The context window is a model's working memory. Understanding prefill, decode and the KV cache explains why long prompts are slow and expensive, and how caching helps your agent.

## Learn

- The context window as working memory
- Prefill vs decode
- The KV-cache idea: store keys and values to avoid recomputation
- KV-cache memory: 2 x layers x KV heads x head dimension x tokens x bytes per value
- Prompt caching across calls
- Why attention cost grows quickly with context length

## Materials

- Sebastian Raschka 2025, ["Understanding and Coding the KV Cache in LLMs from Scratch"](https://magazine.sebastianraschka.com/p/coding-the-kv-cache-in-llms) (Ahead of AI), read the concepts; you will code it in Module 4
- Hugging Face transformers documentation, ["Understanding caching"](https://huggingface.co/docs/huggingface_hub/en/guides/manage-cache), ["How caching works"](https://huggingface.co/docs/transformers/en/cache_explanation)
- Your local server's documentation on context length and prompt caching

## Lesson paper

Pope et al. 2022, ["Efficiently Scaling Transformer Inference"](https://arxiv.org/abs/2211.05102), prefill, decode and KV-cache memory explained by people who served large models.

## Mission

Measurements of your model's in-context memory: time-to-first-token and tokens per second vs prompt length, the KV-cache size computed from the model's config, and whether prompt caching speeds up repeated agent calls. The inspector gains its third view: context use per step.

## Checkpoints

- S1: You can explain prefill vs decode and why the cache helps.
- S2: By hand, you compute your model's KV-cache size at 4k and 32k tokens.
- S3: Latency measurements across prompt lengths (at least five repetitions per point).
- S4: A prompt-caching experiment inside your agent loop; the context-use view in the inspector.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why is the first token slow and the following ones fast?
- Where does the KV cache live, and what limits it on your laptop?
- How should your agent order its context to benefit from prompt caching?

## If stuck

- Read the model's config file for layers, KV heads and head dimension.

## Done when

### Core

- A latency-vs-length plot, the KV-cache calculation and a measured caching speed-up are in the notebook
- The inspector shows context use

### Stretch

Reorder your agent's context to make it cache-friendly and measure the gain on five tasks.

## AI help

Benchmark scripting and plotting.
