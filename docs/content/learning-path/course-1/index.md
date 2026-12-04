---
title: Agents and Models
description: This course is about what models do and how they learn.
---

*Laptop-Scale Research Lab - December 2026*

## The project

Build a research-assistant agent from scratch, then open its brain. In Module 1 you write the agent itself (loop, tools, sandbox, retrieval, evals) on a local model. In Module 2 you look at what the model really outputs: tokens, probabilities, sampling and the context window. In Module 3 you learn how models learn, down to the math, with your own deep-learning framework. In Module 4 you build your own Transformer, train it, and plug it into your agent. Each layer is rebuilt by you, one at a time.

### Why it matters

Starting from a working agent keeps every lesson concrete and gives you something to show from the first month. Going down one layer per module guarantees you reach the math (probability, linear algebra, calculus) not as abstractions, but as the explanation of something you already built. The agent will look dated in a few years. What you learn underneath it will not.

---

## By the end you can show

- Research assistant v1: an agent you wrote from scratch, with tools, a sandbox, retrieval with verified citations and an eval suite with confidence intervals.
- An agent inspector that shows tokens, probabilities and context use at every step.
- A pre-registered experiment and a paper reproduction (["Lost in the Middle"](https://arxiv.org/abs/2307.03172)), each with an honest report.
- Your own deep-learning framework, a tool router trained with it, and your first language model.
- Your own GPT with a KV cache, GPT-2's real weights running in your code, and a public storyteller demo.
- A public research note with outside feedback, four blog posts, a portfolio page, and about 100 hand-worked math exercises.

### Modules and milestones

| Module | Lessons | Durable core | Milestone (working demo) | Kind |
|---|---|---|---|---|
| **Module 1** | 1–12 | Agent loops, tool calling, isolation, retrieval as geometry, statistics by simulation | Research assistant v1: a command-line agent you wrote from scratch (no agent frameworks) on a local model. It searches your paper library, answers with verified citations, runs Python in a sandbox, handles multi-step tasks within a budget, and is measured on your own eval set with confidence intervals against one paid API model. | Learning artifact |
| **Module 2** | 13–24 | Tokenization, probability, information theory, experimental design, linear algebra of embeddings | An agent inspector: for any agent step it shows the tokens the model saw, the probability of each chosen token and its alternatives, and how much of the context window is used. A pre-registered decoding experiment and a small-scale reproduction of "Lost in the Middle" ship with it. | Learning artifact + reproduction |
| **Module 3** | 25–36 | Calculus, least squares, maximum likelihood, backpropagation, automatic differentiation | Your own deep-learning framework trains real networks: a tool router inside your agent and a character-level language model, both trained with code you wrote end to end and tested against PyTorch. | Learning artifact |
| **Module 4** | 37–48 | Attention, the Transformer, compute accounting, equivalence testing | Your own GPT — trained on TinyStories over a few nights, with a KV cache you implemented — and GPT-2 small's real weights running in your code. Your harness runs any of your models behind one interface, your storyteller is public, and a short report explains, with numbers, why your own models can't yet be the agent's brain. | Learning artifact + public demo |
