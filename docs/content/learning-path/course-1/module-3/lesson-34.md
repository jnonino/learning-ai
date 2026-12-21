---
title: 34- Your first neural language models
tags:
  - Mission Lesson
---

## Why

A language model is a next-token classifier. With your own training code you can now build one, first from counts, then with learned embeddings.

## Learn

- Bigram models from counts; maximum likelihood by counting
- The same model as a neural network
- Embeddings and context windows: the MLP language model
- Negative log-likelihood and perplexity on held-out text
- Generating with your own sampler

## Materials

- Andrej Karpathy, [*Neural Networks: Zero to Hero*](https://karpathy.ai/zero-to-hero.html), lesson 2 (the bigram part, first ~30 minutes) and lesson 3 "Building makemore Part 2: MLP"
- Jurafsky & Martin, [*Speech and Language Processing*](https://web.stanford.edu/~jurafsky/slp3/), chapter "N-gram Language Models", the first sections

## Lesson paper

Bengio et al. 2003, ["A Neural Probabilistic Language Model"](https://dl.acm.org/doi/10.5555/944919.944966), the model you are building, and the idea of learned word features.

## Mission

- A bigram model (from counts, and as a neural network) and a Bengio-style MLP language model, trained with your framework on TinyShakespeare at character level
- Perplexities compared on held-out text over 3 seeds
- Samples generated with your Module 2 sampler.

## Checkpoints

- S1: You can explain why the neural bigram and the count bigram converge to the same thing.
- S2: Model and data design; the perplexity a uniform model would get, computed by hand, as your baseline.
- S3: Both bigram models trained; their perplexities agree.
- S4: MLP language model trained; perplexity table (3 seeds); samples.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- What do the learned character embeddings capture?
- Why does a longer context help, and when does it stop helping?

## If stuck

- Compare your neural bigram's perplexity with the count-based one before training the MLP.

## Done when

### Core

- A perplexity table (uniform vs bigram vs MLP, 3 seeds) and samples. Keep the held-out split: Module 4's GPT will be compared on it

### Stretch

A 2-D plot of the learned character embeddings with your Lesson 20 PCA.

## AI help

Plotting only.
