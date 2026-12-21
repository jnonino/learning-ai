---
title: "20- Linear algebra pit stop: embeddings and their geometry"
tags:
  - Mission Lesson
---

## Why

Embeddings power both your retrieval and the model itself. Looking at the geometry of a real embedding matrix makes linear algebra concrete: matrices as transformations, projections, and the decomposition that shows a matrix's structure.

## Learn

- The embedding matrix: a lookup is a one-hot vector times a matrix
- Static vs contextual embeddings
- Matrices as linear transformations; projection onto a direction
- Eigenvectors and eigenvalues (first look)
- The singular value decomposition and what the singular values tell you
- Principal Component Analysis (PCA) as the Singular Value Decomposition (SVD) of centered data

## Materials

- 3Blue1Brown, [*Essence of Linear Algebra*](https://youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab&si=gjuW2ThYksWieHy4), chapters 3–4 and 13–14
- [*Mathematics for Machine Learning*](https://mml-book.github.io/), section 4.2 (eigenvalues and eigenvectors), section 4.5 (the SVD), and sections 10.1–10.2 (PCA)
- Jurafsky & Martin, [*Speech and Language Processing*](https://web.stanford.edu/~jurafsky/slp3/), chapter "Vector Semantics and Embeddings", the remaining sections

## Lesson paper

Ethayarajh 2019, ["How Contextual are Contextualized Word Representations?"](https://arxiv.org/abs/1909.00512), the measured geometry of real embedding spaces.

## Mission

An embedding explorer: the token-embedding matrix of a small model projected to 2-D with your own SVD-based PCA, its singular-value spectrum plotted, nearest-neighbor tokens listed, and a short comparison with your retrieval embedding space.

## Checkpoints

- S1: You can explain a matrix as a transformation and a projection onto a direction.
- S2: On paper, you derive PCA from the SVD for a small example, and compute one 2x2 SVD by hand.
- S3: Your PCA tool (built on a library SVD) and plots work.
- S4: Nearest-neighbor lists for 10 tokens, the singular-value spectrum, and a short comparison with your retrieval embeddings.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why is looking up an embedding the same as multiplying by a one-hot vector?
- What does the first principal component of an embedding matrix capture?
- How many dimensions does the embedding matrix "really" use? What in the spectrum tells you?
- Why are contextual embeddings better for retrieval than token embeddings?

## If stuck

- Center the data before the SVD.
- Try PCA first on a tiny synthetic 2-D example you can check by eye.

## Done when

### Core

- Plots, the spectrum, 10 nearest-neighbor lists and one paragraph of findings
- Your PCA matches a library PCA on a test matrix

### Stretch

An "embedding" view in the inspector for the tokens of one agent step.

## AI help

Plotting.
