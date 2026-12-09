---
title: A paper library and a vector index from scratch
tags:
  - Mission Lesson
---

## Why

A research assistant must find the right paragraph among thousands. Embeddings turn text into vectors, and *"similar meaning"* becomes geometry, your first contact with linear algebra doing real work.

## Learn

- Why PDF extraction is lossy; chunking by section or by fixed size with overlap
- Provenance: what you must store now to cite a sentence later
- Vectors: dot product, norm, angle; cosine similarity and normalization
- Embeddings: text as vectors (what an embedding model does, at black-box level)
- A matrix–vector product as "score every document at once"
- Evaluating retrieval: *recall@k*

## Materials

- 3Blue1Brown, [*Essence of Linear Algebra*](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab), chapters 1–3 (you are watching these in the math track)
- Jurafsky & Martin, [*Speech and Language Processing* (3rd ed. draft, free)](https://web.stanford.edu/~jurafsky/slp3/), chapter "Vector Semantics and Embeddings", the sections up to cosine similarity
- Chip Huyen 2025, [*AI Engineering*](https://www.oreilly.com/library/view/ai-engineering/9781098166298/), chapter 6 "RAG and Agents", the section on chunking
- [arXiv API User's Manual](https://info.arxiv.org/help/api/user-manual.html), the basics and the rate-limit guidance
- [PyMuPDF documentation](https://pymupdf.readthedocs.io/en/latest/), text extraction
- S. Keshav, ["How to Read a Paper"](https://dl.acm.org/doi/10.1145/1273445.1273458) (3 pages), for yourself, and to design how your assistant reads

## Lesson paper

Mikolov et al. 2013, ["Efficient Estimation of Word Representations in Vector Space"](https://arxiv.org/abs/1301.3781) (word2vec), where meaning-as-vectors became practical.

## Mission

- A paper library and its index. One command downloads an arXiv paper by ID, extracts the text and splits it into chunks with provenance (paper, section, page). Every chunk is embedded with a local embedding model, stored as a NumPy matrix, and searched by cosine similarity, no vector database.
- Math track activities.

## Checkpoints

- S1: On paper, you compute cosine similarity for three small vectors and explain why normalization matters. You can explain the chunking trade-offs.
- S2: The chunk format with provenance and the index format are designed; 15 evaluation questions with their correct chunks are written.
- S3: Ingestion works on three papers, then on ten; you have read 10 random chunks for quality.
- S4: The index and search work; *recall@5* is measured on your 15 questions.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why cosine similarity rather than the raw dot product?
- What breaks in PDF extraction: equations, tables, two-column layouts?
- Why might the right chunk not appear in the top 5?

## If stuck

- When a PDF is hopeless, fall back to the abstract from the arXiv API.
- Check that your vectors are normalized.
- For one failing question, read the top results by hand and ask why they scored higher.

## Done when

### Core

- Ten papers from your reading list are in the library
- A search over all chunks takes under 100 ms
- *recall@5* is reported on 15 questions

### Stretch

- Twenty papers
- *recall@5* is reported on 15 questions for two chunk sizes.

## AI help

The arXiv download and PDF-extraction code. Chunking with provenance, the index and the recall measurement are hand-written.
