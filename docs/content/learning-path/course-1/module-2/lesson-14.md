---
title: "14- Tokens II: your own BPE and chat templates"
tags:
  - Mission Lesson
---

## Why

Writing the tokenizer yourself removes the last mystery between text and model, and chat templates show how *"roles"* are just tokens.

## Learn

- Encoding and decoding
- Regex pre-tokenization
- Special tokens
- Chat templates: how system, user and assistant roles become tokens
- Round-trip correctness and property-based testing

## Materials

- Andrej Karpathy 2024, ["Let's build the GPT Tokenizer"](https://www.youtube.com/watch?v=zduSFxRajkE), the remaining part (pre-tokenization and special tokens)
- Hugging Face documentation, ["Chat templates"](https://huggingface.co/docs/transformers/en/chat_templating), writing and applying templates
- [karpathy/minbpe](https://github.com/karpathy/minbpe) on GitHub, only after your own attempt, to compare

## Lesson paper

Rust et al. 2021, ["How Good is Your Tokenizer? On the Monolingual Performance of Multilingual Language Models"](https://arxiv.org/abs/2012.15613), why tokenization quality matters for languages like Spanish.

## Mission

Your byte-level BPE, trained on your paper library, with encode/decode, special tokens and a chat template; round-trip tests; and a compression comparison with the GPT-2 tokenizer.

## Checkpoints

- S1: You can explain pre-tokenization and why special tokens are never produced by merges.
- S2: Your tokenizer API and test plan (including random-Unicode round-trips) are designed.
- S3: Encode/decode and special tokens work.
- S4: Your chat template renders the same text as one real model's official template for a two-turn conversation; the compression table is done.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why must `decode(encode(s))` equal `s` exactly?
- What would go wrong if a user could type a special token?
- What does a chat template teach you about how *"roles"* exist for a model?

## If stuck

- Test round-trips on emoji and accented Spanish characters first.
- Compare your merges with minbpe on a tiny corpus.

## Done when

### Core

- Round-trip tests pass on random Unicode
- The chat template matches
- The compression table is committed

## Stretch

Measure your trainer's speed and find its slowest step: you will need a faster path in Lesson 42.

## AI help

None: the tokenizer is on the skills checkpoint.
