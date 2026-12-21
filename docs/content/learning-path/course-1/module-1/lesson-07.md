---
title: 07- Grounded answers with citations
tags:
  - Mission Lesson
---
##Why

Retrieval only helps if the model uses it correctly. Putting the right text into the context grounds the answer, and a citation you can check automatically is the difference between an assistant and a confident guesser.

## Learn

- Retrieval-augmented generation (RAG)
- Context assembly: what to include, and in what order
- Citation formats and automatic citation checks
- Hallucination and faithfulness
- What a check can and cannot verify (a quoted span exists vs the claim follows from it)

## Materials

- Lewis et al. 2020, ["Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"](https://arxiv.org/abs/2005.11401), sections 1 and 2
- Chip Huyen 2025, [*AI Engineering*](https://www.oreilly.com/library/view/ai-engineering/9781098166298/), chapter 6, the RAG section
- Anthropic 2024, ["Introducing Contextual Retrieval"](https://www.anthropic.com/research/contextual-retrieval), the problem it solves and the idea

## Lesson paper

Guu et al. 2020, ["REALM: Retrieval-Augmented Language Model Pre-Training"](https://arxiv.org/abs/2002.08909), retrieval built into the model itself, not only around it.

## Mission

- Your assistant answers questions about your library with quoted citations (paper, section), and an automatic check verifies that every quoted span really appears in the cited chunk.
- Math track activities.

## Checkpoints

- S1: You can explain RAG and where hallucinations still come from even with retrieval.
- S2: The prompt layout for retrieved chunks and your citation format are designed.
- S3: Cited answers work.
- S4: The automatic citation check runs on 10 questions, you have read every failure.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- How do you know an answer is supported by its citation?
- What happens when retrieval returns the wrong chunks?
- What does your check let through that it shouldn't?

## If stuck

- Give the model fewer, better chunks before giving it more.
- Print the fully assembled context for one question and read it as if you were the model.

## Done when

### Core

- On 10 questions, at least 8 answers have citations that pass the automatic check.
- Two failures are analyzed.

## Stretch

A notes tool ("remember that…", "what did I note about…") that persists across sessions.

## AI help

None needed.
