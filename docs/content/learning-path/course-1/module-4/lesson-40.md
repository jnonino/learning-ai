---
title: "40- GPT I: the model"
tags:
  - Mission Lesson
---

## Why

Stack the blocks, add embeddings and an output head: that is a GPT. Building it yourself, small enough to understand every line, is the heart of this course.

## Learn

- Decoder-only architecture
- Token and position embeddings; weight tying
- The next-token objective: cross-entropy at every position
- Overfitting one batch as a debugging step

## Materials

- Andrej Karpathy 2023, ["Let's build GPT: from scratch, in code, spelled out"](https://youtu.be/kCc8FmEb1nY), first half
- Raschka 2024, [*Build a Large Language Model (From Scratch)*](https://sebastianraschka.com/llms-from-scratch), chapter 4 (second part)

## Lesson paper

Radford et al. 2018, "[Improving Language Understanding by Generative Pre-Training"](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf) (GPT-1), the first GPT and the pretrain-then-adapt recipe.

## Mission

- Your GPT model in your lab repo
- It overfits a single batch
- Shapes, causality and parameter count are tested

## Checkpoints

- S1: You can draw the full model from tokens to logits.
- S2: Config and test plan; the loss an untrained model should have, computed by hand from the vocabulary size.
- S3: The model runs forward, and its initial loss matches your hand calculation.
- S4: One-batch overfit; tests pass.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- What does weight tying save, and why might it help?
- Why is overfitting one batch a good first test?
- Your initial loss is far from ln(vocabulary size). What does that tell you?

## If stuck

- If one batch won't overfit, check the loss targets and the causal mask.

## Done when

### Core

- Initial loss matches the hand calculation
- Loss near zero on one batch
- Tests pass

### Stretch

None, start Lesson 41's reading.

## AI help

None.
