---
title: "15- Probability pit stop: random variables, expectation and Bayes"
tags:
  - Mission Lesson
---

## Why

Everything from here on (logits, sampling, likelihood, training) is probability. In Lesson 9 you met it through simulation; now you learn the rules that let you get the answer on paper, and you use your own agent's data to practice them.

## Learn

- Events, conditional probability and independence
- Bayes' rule and base rates
- Random variables; expectation and variance
- Bernoulli, binomial, geometric, categorical and normal distributions
- The law of large numbers and the central limit theorem, what your Lesson 9 simulations were showing
- A first Bayesian model: a Beta prior and a binomial likelihood

## Materials

- Blitzstein & Hwang, [*Introduction to Probability*](https://stat110.hsites.harvard.edu/?googsrc=ai-uk), chapter 2 (conditional probability) and chapter 4 (expectation), the sections your math track has reached
- 3Blue1Brown, ["Bayes theorem, the geometry of changing beliefs"](https://youtu.be/HZGCoVF3YvM)
- Seeing Theory, the ["Basic Probability"](https://seeing-theory.brown.edu/basic-probability/index.html), ["Probability Distributions"](https://seeing-theory.brown.edu/probability-distributions/index.html) and ["Bayesian Inference"](https://seeing-theory.brown.edu/bayesian-inference/index.html) chapters
- [*Mathematics for Machine Learning*](https://mml-book.github.io/), sections 6.1–6.4, sum rule, product rule, Bayes' theorem, summary statistics

## Lesson paper

Efron 1986, ["Why Isn't Everyone a Bayesian?"](https://www2.stat.duke.edu/courses/Spring09/sta122/Readings/EfronWhyEveryone.pdf), a short, fair account of the two ways of doing statistics you have now both used.

## Mission

A probability notebook built on your agent's own data. Three problems solved on paper and checked by Monte Carlo:
1. Your citation check flags an answer, given its error rates and the base rate of bad citations, how likely is the citation really wrong?
2. The number of attempts until valid JSON in Lesson 3, as a geometric distribution, expected retries, and how well the model fits your counts
3. The number of successes on your eval as a binomial. Then a Beta–Binomial posterior for your local model's success rate, plotted next to your Lesson 10 confidence interval.

Checkpoints

- S1: You can state Bayes' rule and explain a base-rate mistake with your own example.
- S2: All three problems are solved on paper, and the Beta–Binomial update is derived.
- S3: Monte Carlo simulations agree with your three paper answers within simulation error.
- S4: The posterior plot for your agent's success rate, with one paragraph comparing it with the confidence interval from Lesson 10.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Your check has a 5% false-alarm rate. Why isn't a flagged citation 95% likely to be wrong?
- When do the Bayesian interval and the confidence interval nearly coincide, and when don't they?
- Which of your modelling assumptions (independence, a constant success rate) is least true for your agent?

## If stuck

- Draw the 2x2 table of counts before using the formula.
- If simulation and paper disagree, trust neither until you find out why.

## Done when

### Core

- Three problems with paper answers that match simulation
- The posterior plot and the comparison paragraph are in the notebook

### Stretch

- The probability that the API model is better than the local model, from two posteriors
- A check of how much the prior matters.

## AI help

Plotting.
