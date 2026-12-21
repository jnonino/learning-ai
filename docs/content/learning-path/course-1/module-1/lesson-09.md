---
title: "09- Statistics by simulation: error bars, the bootstrap and power"
tags:
  - Mission Lesson
---

## Why

Now you will measure your agent. Before you do, you need to know how far to trust a number like "70% success", and how many tasks it takes before a difference between two systems means anything. You will learn it the way engineers learn best: by simulating it.

## Learn

- A success rate as an estimate, sampling variability
- The standard error of a mean and of a proportion
- 95% confidence intervals: the normal approximation and the bootstrap
- Coverage: what "95%" actually promises, checked by simulation
- Repeated runs of the same task are not independent: resample tasks, not runs
- Paired vs unpaired comparisons
- Power and the smallest detectable difference

## Materials

- Evan Miller 2024, ["Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations"](https://arxiv.org/abs/2411.00640) (Anthropic), sections 1–3
- Seeing Theory (Brown University), the ["Frequentist Inference"](https://seeing-theory.brown.edu/frequentist-inference/index.html) chapter, interactive
- Diez, Çetinkaya-Rundel & Barr, [*OpenIntro Statistics*](https://leanpub.com/os), chapter 5 "Foundations for inference", point estimates and confidence intervals

## Lesson paper

Card et al. 2020, ["With Little Power Comes Great Responsibility"](https://arxiv.org/abs/2010.06595), how often NLP experiments are too small to detect the differences they report.

## Mission

- A small statistics module for your lab, each function tested on simulated data where you know the truth: mean and standard error, a normal-approximation interval, a bootstrap interval that resamples tasks, a paired bootstrap for the difference between two systems, and a power simulator. With it you write a one-page power table that decides the size of your eval set.
- Math track activities.

## Checkpoints

- S1: By hand, you compute a mean, a standard error and a 95% interval for a small example, and explain what the interval does and does not say.
- S2: On paper, the simulation that will check coverage, and the simulation that will estimate power for a paired comparison of two agents with given success rates.
- S3: The functions work, in 2000 simulated experiments your 95% intervals contain the true value about 95% of the time.
- S4: The power table: for 30, 60, 100 and 200 tasks, 3 runs each, the smallest difference in success rate you would detect 80% of the time, paired and unpaired.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why does running each task three times not give you three times the information?
- Why is a paired comparison more powerful than comparing two separate averages?
- With 30 tasks, could you tell a 60% agent from a 70% agent? What would it take?

## If stuck

- Simulate one experiment by hand with ten coin flips before writing the loop.
- If coverage is far from 95%, check whether you are resampling runs when you should be resampling tasks.

## Done when

### Core

- The statistics functions pass tests against simulated data with known truth.
- The coverage check is between 93% and 97%.
- The power table is in the notebook with a written decision on the eval-set size for Lesson 10.

## Stretch

A Wilson interval for proportions compared with the normal approximation at small sample sizes.

## AI help

Plotting only. The statistics functions are part of the hand-written core.
