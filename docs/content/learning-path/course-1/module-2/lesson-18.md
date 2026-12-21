---
title: 18- Likelihood, perplexity and information
tags:
  - Mission Lesson
---

## Why

How surprised is a model by a text? Cross-entropy and perplexity measure it, and they are exactly what training minimizes. This is your information-theory pit stop.

## Learn

- Likelihood of a sequence and the sum of log-probabilities
- Entropy of a distribution Entropy of the next-token distribution
- Cross-entropy and negative log-likelihood
- Perplexity
- KL divergence: definition, asymmetry, and what it measures

## Materials

- Chris Olah 2015, ["Visual Information Theory"](https://colah.github.io/posts/2015-09-Visual-Information/)
- MacKay, [*Information Theory, Inference, and Learning Algorithms*](https://www.cambridge.org/gb/universitypress/subjects/computer-science/pattern-recognition-and-machine-learning/information-theory-inference-and-learning-algorithms), chapter 2, entropy and KL divergence. Many exercises have worked solutions
- Jurafsky & Martin, [*Speech and Language Processing*](https://web.stanford.edu/~jurafsky/slp3/), chapter "N-gram Language Models", the section on evaluating language models and perplexity

## Lesson paper

Shannon 1951, ["Prediction and Entropy of Printed English"](https://ieeexplore.ieee.org/document/6773263?googsrc=ai-uk), the original experiment measuring how predictable text is.

## Mission

A perplexity tool, used on four kinds of text (your notes, paper abstracts, Spanish text, shuffled text), and an entropy-per-token view in your inspector showing where the model is unsure during an answer.

## Checkpoints

- S1: By hand, you compute the entropy of a small distribution, the KL divergence between two, and the perplexity of a tiny example.
- S2: Your measurement design and text sets are ready.
- S3: The perplexity tool works.
- S4: Results table and an entropy plot along one agent answer.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why is perplexity the exponential of cross-entropy?
- What would you expect for shuffled text, and why?
- Is a high-entropy token always a sign of a problem?
- Why is KL(p‖q) different from KL(q‖p)? Give an example where the difference matters.

## If stuck

- Check that you sum log-probabilities only over predicted tokens, not the prompt.
- Re-read Olah's section on cross-entropy.

## Done when

### Core

- A table of perplexities for four text types and an entropy plot are in the notebook
- The three hand computations are done.

### Stretch

- Two exercises from MacKay chapter 2.

## AI help

Plotting and the inspector's display code.
