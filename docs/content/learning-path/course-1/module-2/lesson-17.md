---
title: 17- Sampling by hand
tags:
  - Mission Lesson
---

## Why

The same probabilities can produce very different text depending on how you sample. Implementing sampling yourself turns *"temperature"* from a knob into an idea.

## Learn

- Sampling from a categorical distribution (inverse CDF)
- Greedy decoding
- Temperature as logit scaling
- Top-k and top-p (nucleus) sampling
- Repetition and degeneration
- Seeds and reproducibility
- Testing a random procedure: the chi-square goodness-of-fit test

## Materials

- Holtzman et al. 2019, ["The Curious Case of Neural Text Degeneration"](https://arxiv.org/abs/1904.09751), sections 1–3
- Patrick von Platen 2020, ["How to generate text"](https://huggingface.co/blog/how-to-generate) (Hugging Face blog)
- [*OpenIntro Statistics*](https://www.openintro.org/book), chapter 6, the section on the chi-square goodness-of-fit test

## Lesson paper

Fan, Lewis & Dauphin 2018, ["Hierarchical Neural Story Generation"](https://arxiv.org/abs/1805.04833), where top-k sampling was introduced for open-ended generation.

## Mission

Your own decoding loop that generates text token by token from the small open model using your implementations of greedy, temperature, top-k and top-p, with statistical tests.

## Checkpoints

- S1: On paper, you show what temperature does as it goes to 0 and to infinity.
- S2: Your test design: a statistical test that your sampler matches a known distribution.
- S3: The decoding loop works.
- S4: Chi-square tests pass. Samples at four settings are saved and compared.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why does greedy decoding often repeat itself?
- What does top-p adapt to that top-k does not?
- Why would an agent and a storyteller want different settings?
- Your test passes at the 5% level. How often would a correct sampler fail it?

## If stuck

- Test your sampler on a hand-made distribution before using model logits.
- Fix the seed when debugging.

## Done when

### Core

- Chi-square tests pass
- Samples at four settings are in the notebook with your comments.

### Stretch

A repetition penalty, with one example where it helps and one where it hurts.

## AI help

None: the samplers are on the skills checkpoint.
