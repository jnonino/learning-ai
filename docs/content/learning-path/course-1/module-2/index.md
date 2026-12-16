---
title: What the model actually outputs
---

## Milestone

An agent inspector inside your harness: for any agent step it shows the tokens the model saw, the probability of each chosen token and its alternatives, and how much of the context window is used. A pre-registered decoding experiment and a small-scale reproduction of ["Lost in the Middle"](https://arxiv.org/abs/2307.03172) ship with it.

## Durable core

- Subword tokenization
- Probability (conditional probability, Bayes' rule, expectation)
- The categorical distribution, *softmax* and log-probabilities
- Entropy, cross-entropy and KL divergence
- Pre-registered paired experiments
- Matrices, projections and the Singular Value Decomposition (SVD)

## Vehicles (replace freely)

- GPT-2 and Qwen3 tokenizers
- Qwen3-0.6B or GPT-2 small for logits, your local server

## Hand-written core

- The Byte Pair Encoding (BPE) trainer and tokenizer
- The stable softmax
- Every sampler
- The perplexity tool
- Principal Component Analysis (PCA) from Singular Value Decomposition (SVD)
- The experiment analysis

This is to learn what an LLM really produces (inspector: learning artifact). And determine whether position effects in long context hold for small local models (the reproduction report).

## Post for this module

Title: *"What a model really outputs, tokens, probabilities and context window"*.

## Skills checkpoint

By the milestone lesson you can say:

- I can explain tokenization and implement a byte-level BPE tokenizer.
- I can use Bayes' rule and expectations on paper, and check an answer by simulation.
- I can derive softmax and log-probabilities, and implement greedy, temperature, top-k and top-p sampling.
- I can explain cross-entropy, perplexity, entropy and KL divergence with examples.
- I can explain the context window, the KV cache and how to compute its memory cost.
- I can design a paired experiment, write the analysis plan before running it, and report what it could and could not detect.

## Math Track - Probability

- [*Introduction to Probability*](https://stat110.hsites.harvard.edu/?googsrc=ai-uk), Blitzstein & Hwang.
-  MML ch. 6 as a second view)
- [*Mathematics for Machine Learning*](https://mml-book.github.io/), Deisenroth, Faisal & Ong. Chapter 6, "Probability and Distribution".

| Lessons | Read | Exercises |
|---|---|---|
| 13–16 | Blitzstein & Hwang chapters 1–2 (probability and counting; conditional probability and Bayes' rule) | 2–3 per week from the end of chapters 1–2 |
| 17–20 | Blitzstein & Hwang chapters 3–4 (random variables and their distributions; expectation) | 2–3 per week from the end of chapters 3–4 |
| 21–24 | Blitzstein & Hwang chapters 5 (continuous random variables, the Normal) and the law of large numbers and central limit theorem sections of chapter 10; Mathematics for Machine Learning section 6.5 (the Gaussian) | 2–3 per week from the end of chapter 5 |

## Lessons Outline

| Lesson | Mini-project | Type |
|---|---|---|
| 13 | Tokens I: what the model actually reads | Mission |
| 14 | Tokens II: your own BPE and chat templates | Mission |
| 15 | Probability pit stop: random variables, expectation and Bayes | Mission |
| 16 | Logits, softmax and log-probabilities | Mission |
| 17 | Sampling by hand | Mission |
| 18 | Likelihood, perplexity and information | Mission |
| 19 | Experiment: does decoding change your agent's success? | Mission |
| 20 | Linear algebra pit stop: embeddings and their geometry | Mission |
| 21 | The context window and the KV cache | Mission |
| 22 | Reproduction: "Lost in the Middle" at small scale | Mission |
| 23 | Buffer: catch up or a side quest | Buffer |
| 24 | Milestone: the agent inspector | Milestone |
