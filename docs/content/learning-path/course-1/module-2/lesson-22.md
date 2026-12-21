---
title: "22- Paper Reproduction: \"Lost in the Middle\" at small scale"
tags:
  - Mission Lesson
---

## Why

Your first paper reproduction. Do small local models also miss information placed in the middle of a long context? Reproducing a claim carefully is a core research skill, and a reproduction report is one of the strongest things a portfolio can hold.

## Learn

- Position effects in long contexts
- Multi-document question answering and needle-in-a-haystack tests
- Controls and confounds
- Reproduction methodology: claim, setup differences, verdict

## Materials

- Liu et al. 2023, ["Lost in the Middle: How Language Models Use Long Contexts"](https://arxiv.org/abs/2307.03172), sections 1–3 and the main figure
- S. Keshav, ["How to Read a Paper"](https://dl.acm.org/doi/10.1145/1273445.1273458), re-read with a reproducer's eye
- The reproduction-report template in the Program Guide

## Lesson paper

Levy, Jacoby & Goldberg 2024, ["Same Task, More Tokens: the Impact of Input Length on the Reasoning Performance of Large Language Models"](https://arxiv.org/abs/2402.14848), another angle on why long inputs hurt.

## Mission

- A small-scale reproduction: multi-document question answering with the answer placed at different positions among 10–20 documents, on one local model
- Accuracy vs position with confidence intervals
- A REPORT.md file with an honest verdict.

## Checkpoints

- S1: The paper's claim and setup summarized in five lines.
- S2: Your smaller design, with every difference from the paper listed, the number of questions per position justified by a power calculation, and what would count as "reproduced" written down before running.
- S3: Runs launched (overnight).
- S4: Analysis and the reproduction report.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- What would count as "reproduced" at your scale?
- What could make a position effect appear that has nothing to do with memory?
- How does this change how your agent should place retrieved chunks?

## If stuck

- Start with 5 documents; scale up once it works.
- Use the paper's figure as the target shape.

## Done when

### Core

- An accuracy-vs-position plot with intervals for one model
- An entry in the papers section with a REPORT.md file (e.g., papers/liu2023/REPORT.md) with a verdict

### Stretch

A second model of a different size.

## AI help

Dataset download and formatting, plotting.
