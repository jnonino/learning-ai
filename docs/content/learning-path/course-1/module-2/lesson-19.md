---
title: 19- Experiment, does decoding change your agent's success?
tags:
  - Experiment Lesson
  - Mission Lesson
---

## Why

Your first real experiment: a hypothesis written before running, a power analysis, repeated measurements and a paired analysis. This is research method, not just engineering.

## Learn

- Writing hypotheses and the analysis plan before running (pre-registration)
- Power analysis with your own pilot data
- The paired bootstrap, used in earnest
- Multiple comparisons: why testing many settings inflates false positives
- "Inconclusive" as a legitimate result
- The cost of an experiment

## Materials

- Evan Miller 2024, ["Adding Error Bars to Evals"](https://arxiv.org/abs/2411.00640), the section on paired differences
- Dror et al. 2018, ["The Hitchhiker's Guide to Testing Statistical Significance in NLP"](https://aclanthology.org/P18-1128/?googsrc=ai-uk), sections 1–3
- Your Lesson 9 power simulator and your Lesson 10 results (your pilot data)

## Lesson paper

Wang et al. 2022, ["Self-Consistency Improves Chain of Thought Reasoning in Language Models"](https://arxiv.org/abs/2203.11171), sampling many answers and voting: decoding as a lever for accuracy.

## Mission

Your eval, grown to 60 tasks, run at two decoding settings (greedy; temperature 0.7 with top-p 0.9), 3 runs each, with a paired difference and its confidence interval, following a plan committed before the first run.

## Checkpoints

- S1: Hypothesis and analysis plan committed (dated before any run), including what result would count as "no detectable effect".
- S2: Power analysis with the variance from Lesson 10: the smallest difference 60 tasks, 3 runs each can detect. Twenty new tasks are written and verified.
- S3: Runs launched overnight.
- S4: Analysis: the paired interval, the conclusion, and whether your hypothesis held.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why are paired comparisons more powerful here?
- What would make you trust a 3-point difference?
- What did you predict, and what does it say if you were wrong?

## If stuck

- Run the analysis on fake data where you know the true answer.

## Done when

### Core

- A pre-registered plan dated before the results
- A table with the paired interval and the smallest detectable difference
- A conclusion paragraph that says "inconclusive" if that is what the data say

### Stretch

A third setting (temperature 1.0), analysed with a correction for multiple comparisons.

## AI help

Drafting candidate tasks (verified by hand) and plotting.
