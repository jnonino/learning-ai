---
title: 10- Evaluating your agent (with error bars)
tags:
  - Mission Lesson
---

## Why

Without measurement you can't tell whether a change helped. This lesson starts the habit that separates engineering from research: an eval set, repeated runs, confidence intervals, and an honest statement of what the numbers can't tell you.

## Learn

- Eval sets: task design, ground truth, automatic checks
- Variance: why the same agent gives different results
- Reporting: success rate with an interval, a paired difference, cost and latency
- The smallest detectable difference as part of every results table
- LLM-as-judge and its biases (concept; you will validate one in Course 2)

## Materials

- Evan Miller 2024, ["Adding Error Bars to Evals"](https://arxiv.org/abs/2411.00640), re-read section 3 on clustered standard errors and paired differences
- Hamel Husain 2024, ["Your AI Product Needs Evals"](https://hamel.dev/blog/posts/evals/index.html) (blog)
- Zheng et al. 2023, ["Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena"](https://arxiv.org/abs/2306.05685), sections 1–3, on judge biases

## Lesson paper

Jimenez et al. 2023, ["SWE-bench: Can Language Models Resolve Real-World GitHub Issues?"](https://arxiv.org/abs/2310.06770), how a well-designed agent benchmark is built and checked.

## Mission

- An eval suite for your assistant, 40 tasks with automatically checkable answers (retrieval, citation, calculation, multi-step), run 3 times per task on your local model and on one paid API model, reported in one table using your Lesson 9 functions.
- Math track activities.

## Checkpoints

- S1: You can explain what makes a task a good eval task, and name two ways an automatic check can be wrong.
- S2: The 40 tasks are written, each with a checkable answer. A model may draft candidates; you verify every task and every answer by hand.
- S3: The runner and automatic checks work; the local runs are launched (they can finish overnight).
- S4: One table: success rates with task-clustered 95% intervals for both models, the paired difference with its interval, cost and latency, and the smallest difference this design could detect.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Is the difference between the two models real? What in your table says so?
- Which failures belong to the model, and which to your harness?
- Which of your tasks turned out to be bad tasks, and why?

## If stuck

- Start with binary pass/fail scoring.
- Run five tasks end to end before writing the other thirty-five.

## Done when

### Core

- One table with success rates and 95% intervals for both models, the paired difference, cost, latency and the smallest detectable difference.
- Three failures analyzed.

## Stretch

60 tasks.

## AI help

Drafting candidate tasks (disclosed in the README) and the results-table formatting. The runner uses your own harness and your own statistics.
