---
title: Classification, a tool router for your agent
tags:
  - Mission Lesson
---

## Why

Classification is the simplest "learning to decide". Training a router for your own agent makes it useful immediately, and it is softmax and cross-entropy again, now learned.

## Learn

- Logistic regression and the sigmoid
- Softmax regression for several classes
- Maximum likelihood: why minimizing cross-entropy is maximizing the probability of the data
- The gradient $p − y$
- Train/validation/test splits; accuracy and the confusion matrix

## Materials

- [Stanford CS229 lecture notes](https://cs229.stanford.edu/main_notes.pdf), chapter 2, logistic and softmax regression
- Jurafsky & Martin, [*Speech and Language Processing*](https://web.stanford.edu/~jurafsky/slp3/), chapter "Logistic Regression" — through the cross-entropy and gradient sections
- Bishop, [*Pattern Recognition and Machine Learning*](https://www.microsoft.com/en-us/research/wp-content/uploads/2006/01/Bishop-Pattern-Recognition-and-Machine-Learning-2006.pdf), section 4.3.2 (logistic regression), for the maximum-likelihood derivation

## Lesson paper

Ng & Jordan 2001, ["On Discriminative vs. Generative Classifiers: A comparison of logistic regression and naive Bayes"](https://papers.nips.cc/paper_files/paper/2001/hash/7b7a53e239400a13bd6be6c91c4f6c4e-Abstract.html), when your router's model family is the right choice.

## Mission

- About 200 labelled queries (which tool should handle them: search, calculator, run_python, none), partly taken from your agent traces
- A softmax-regression router trained on their embeddings in NumPy, plugged into your harness behind a flag.

## Checkpoints

- S1: You can derive $p − y$ for softmax cross-entropy, and explain cross-entropy as a negative log-likelihood.
- S2: Labelling guidelines and the data split are written. A model may draft queries; you label every one.
- S3: The router trains and reports held-out accuracy with a confidence interval.
- S4: Integrated in the harness; latency and success measured with and without it on your eval set.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Which tools does the router confuse, and why?
- Is a wrong routing decision worse than an extra model call?
- With your test-set size, how wide is the interval on accuracy? Is that enough to compare two routers?

## If stuck

- Look at the confusion matrix before changing the model.

## Done when

### Core

- Held-out accuracy with an interval
- A confusion matrix
- The with/without-router comparison on your eval set

### Stretch

- 300 queries, and a learning curve (accuracy vs number of training examples).

## AI help

Plotting only (the same for every lesson in this module).
