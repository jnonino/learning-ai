---
title: "13- Tokens I: what the model actually reads"
tags:
  - Mission Lesson
---

## Why

A model never sees characters or words, it sees tokens. Tokenization explains costs, context limits, odd failures with numbers and why Spanish can cost more than English.

## Learn

- Characters, bytes and tokens, Unicode and UTF-8
- Why subword tokenization
- The byte-pair encoding (BPE) algorithm: counting pairs and merging
- Vocabulary size trade-offs
- Token counts across languages, code and math

## Materials

- Andrej Karpathy 2024, ["Let's build the GPT Tokenizer"](https://www.youtube.com/watch?v=zduSFxRajkE), the first ~60 minutes
- Sennrich, Haddow & Birch 2016, ["Neural Machine Translation of Rare Words with Subword Units"](https://arxiv.org/abs/1508.07909), section 3
- Alammar & Grootendorst 2024, [*Hands-On Large Language Models*](https://www.oreilly.com/library/view/hands-on-large-language/9781098150952/?googsrc=ai-uk) (O'Reilly), chapter 2 "Tokens and Embeddings", the tokenizer sections

## Lesson paper

Kudo & Richardson 2018, ["SentencePiece: A simple and language independent subword tokenizer and detokenizer"](https://arxiv.org/abs/1808.06226), the tokenizer design used by many multilingual models.

## Mission

A comparison of three real tokenizers (for example GPT-2, Qwen3 and Llama 3) on English, Spanish, code and math, plus version 0 of your own BPE trainer.

## Checkpoints

- S1: By hand, you run three BPE merges on a tiny example.
- S2: Your measurement design, token counts for 4 text types on 3 tokenizers.
- S3: Measurements and a plot.
- S4: Your BPE trainer learns merges on a small corpus and reproduces your hand example.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why might the same sentence cost more tokens in Spanish than in English?
- What happens to rare words and to numbers under BPE?
- What does a larger vocabulary buy, and what does it cost?

## If stuck

- Re-watch the part of the video where the first merges happen, with your hand example next to you.
- Print tokens as their byte strings to see the boundaries.

## Done when

### Core

- A table and plot comparing the three tokenizers
- Your trainer reproduces the hand-computed merges.

### Stretch

- A fifth text type of your choice (for example LaTeX, or your own notes).

## AI help

Plotting.
