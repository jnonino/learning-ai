---
title: Linear regression two ways, least squares and gradient descent
tags:
  - Mission Lesson
---

## Why

Linear regression is the one model you can solve exactly and also train by gradient descent. Doing both shows what "training" approximates, and the exact solution tells you in advance when gradient descent will converge, oscillate or explode.

## Learn

- A linear model as a matrix equation; mean squared error
- The normal equations; least squares as an orthogonal projection
- The gradient-descent update
- The loss as a quadratic bowl: its curvature is the eigenvalues of $X^T X$
- Learning rate: convergence, oscillation, divergence (divergence when the rate exceeds 2 / largest curvature)
- Condition number and why feature scaling helps

## Materials

- [Stanford CS229 lecture notes](https://cs229.stanford.edu/main_notes.pdf), chapter 1, linear regression, the normal equations and gradient descent
- [*Mathematics for Machine Learning*](https://mml-book.github.io/) sections 9.1–9.2 (linear regression: problem formulation and parameter estimation) and section 9.4 (maximum likelihood as orthogonal projection)
- [*Mathematics for Machine Learning*](https://mml-book.github.io/), section 7.1 (optimization using gradient descent)

## Lesson paper

Robbins & Monro 1951, ["A Stochastic Approximation Method"](https://projecteuclid.org/journals/annals-of-mathematical-statistics/volume-22/issue-3/A-Stochastic-Approximation-Method/10.1214/aoms/1177729586.full), the origin of stochastic gradient descent.

## Mission

- Linear regression on a real dataset, solved in closed form and by your own gradient descent
- A learning-rate sweep
- The divergence threshold predicted from the largest eigenvalue before you run the sweep.

## Checkpoints

- S1: You can explain why the least-squares solution is a projection, and why the learning rate can make training explode.
- S2: On paper: the normal equations and the MSE gradient derived; the divergence threshold for your dataset predicted from an eigenvalue.
- S3: Gradient descent matches the closed form.
- S4: The sweep plot, with your predicted threshold drawn on it; the same sweep with and without feature scaling.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why does feature scaling change how fast gradient descent converges?
- Your prediction of the divergence threshold: how close was it, and why isn't it exact?
- If the closed form exists, why does anyone use gradient descent?

## If stuck

- Plot the loss every step; divergence is obvious in the plot.
- Solve a 2-feature problem first and draw the bowl.

## Done when

### Core

- Gradient descent matches the closed form to $\approx 10^{-6}$
- The sweep plot shows convergence, oscillation and divergence, with the predicted threshold marked

### Stretch

The condition number before and after scaling, next to the number of steps to converge.

## AI help

Plotting only (the same for every lesson in this module).
