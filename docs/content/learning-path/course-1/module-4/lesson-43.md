---
title: 43- A KV cache in your GPT
tags:
  - Mission Lesson
---

## Why

In Module 2 you measured the KV cache from outside. Now you build it, the clearest example of how a model *"remembers"* within a conversation, and of trading memory for time.

## Learn

- Prefill and decode in your own model
- Cache layout per layer
- Correctness: identical greedy outputs with and without the cache
- Speed-up and memory cost vs sequence length

## Materials

- Sebastian Raschka 2025, ["Understanding and Coding the KV Cache in LLMs from Scratch"](https://magazine.sebastianraschka.com/p/coding-the-kv-cache-in-llms) (Ahead of AI)
- Your Module 2 notes on KV-cache memory

## Lesson paper

Shazeer 2019, ["Fast Transformer Decoding: One Write-Head is All You Need"](https://arxiv.org/abs/1911.02150), shrinking the KV cache by sharing keys and values.

## Mission

A KV cache in your GPT, tested for identical outputs, benchmarked for speed-up, and checked against your Lesson 21 memory formula.

## Checkpoints

- S1: You can explain exactly which tensors the cache stores and why.
- S2: Cache design and tests planned; the expected speed-up as a function of sequence length, on paper.
- S3: Cache implemented.
- S4: Identical greedy outputs; a tokens-per-second table; measured memory vs your formula.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why doesn't the cache change the output?
- What grows linearly with context, and what grows quadratically?

## If stuck

Compare logits step by step with and without the cache for one short prompt.

## Done when

### Core

- Identical outputs
- Speed-up and memory measured and explained

### Stretch

A sliding-window variant, with one example of what it forgets.

## AI help

Benchmark scripting.
