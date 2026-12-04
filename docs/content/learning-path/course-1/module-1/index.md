---
title: An agent from scratch
---

## Milestone

Research assistant v1: a command-line agent you wrote from scratch (no agent frameworks) running on a local model on your laptop. It searches your paper library, answers with verified citations, runs Python in a sandbox, handles multi-step tasks within a budget, and is measured on your own eval set with confidence intervals against one paid API model.

## Durable Core

- The agent loop as a state machine over messages
- Structured output and parsing
- Isolation and least privilege
- Similarity search as linear algebra
- Estimating a success rate and knowing how far to trust it

## Vehicles (replace freely)

- Ollama or mlx-lm
- Qwen3
- Docker
- PyMuPDF
- A local embedding model

## Hand-written Core

- The chat loop
- The tool-call parser and dispatcher
- The sandbox wrapper
- Chunking with provenance
- The vector index
- The citation check
- The statistics functions.

Writing and creating all of this by hand is useful, first for your learning process, and second because it gives you a small, readable agent harness with nothing hidden. You can see every message that flows through it, and you can explain every line of code. You will use it in every lesson from now on, and readers who want a small, readable agent harness with nothing hidden will find it useful too.


- **Post this module (Spanish):** Construí un agente de investigación desde cero (sin frameworks)
- **Research element:** a power analysis before your first evaluation, then the evaluation itself: your tasks × 3 runs on a local model vs a paid API model, with task-clustered 95% confidence intervals and a paired comparison.

## Skills Checkpoint

By the milestone lesson you can say:

- I can explain the agent loop end to end, including every message that flows through it.
- I can implement tool calling from scratch with a text-only model, including errors and stop conditions.
- I can explain what my sandbox does and does not protect against.
- I can explain embeddings and cosine similarity, and build a vector index without a library.
- I can compute a standard error and a confidence interval, explain the bootstrap, and say how small a difference my eval can detect.

## Math Track - Linear Algebra I

- [*Mathematics for Machine Learning*](https://mml-book.github.io/), Deisenroth, Faisal & Ong. Chapters 2–3, "Linear Algebra" and "Principal Component Analysis" (free PDF).
- [*Essence of Linear Algebra* (3Blue1Brown)](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab).

| Lessons | Read | Exercises |
|---|---|---|
| 1–4 | 3Blue1Brown chapters 1–4; Mathematics for Machine Learning, sections 2.1–2.3 (systems of linear equations, matrices, solving systems) | 2–3 per week from the end of Mathematics for Machine Learning chapter 2 |
| 5–8 | 3Blue1Brown chapters 5–9; Mathematics for Machine Learning, sections 2.4–2.6 (vector spaces, linear independence, basis and rank) | 2–3 per week from the end of Mathematics for Machine Learning chapter 2 |
| 9–12 | Mathematics for Machine Learning, sections 2.7 (linear mappings) and 3.1–3.4 (norms, inner products, lengths, angles) | 2–3 per week from the end of Mathematics for Machine Learning chapters 2–3 |

## Lessons Outline

| Lesson | Mini-project | Type |
|---|---|---|
| 1 | Set up your lab and meet your local model | Mission |
| 2 | A chat loop from scratch | Mission |
| 3 | Structured output: making the model answer in JSON | Mission |
| 4 | Tool calling from scratch | Mission |
| 5 | A safe code-execution tool | Mission |
| 6 | A paper library and a vector index from scratch | Mission |
| 7 | Grounded answers with citations | Mission |
| 8 | Multi-step tasks: planning, budgets and traces | Mission |
| 9 | Statistics by simulation: error bars, the bootstrap and power | Mission |
| 10 | Evaluating your agent — with error bars | Mission |
| 11 | Buffer: catch up or a side quest | Buffer |
| 12 | Milestone: research assistant v1 | Milestone |
