---
title: 02- A chat loop from scratch
tags:
  - Mission Lesson
---

## Why

Every agent is built on a conversation, a list of messages the model reads on every call. The model itself remembers nothing, your code holds the memory. This is the foundation of everything that follows.

## Learn

- Chat messages and roles: system, user, assistant
- Statelessness: the whole history is re-sent on every call
- Chat templates (preview): how roles become text the model reads
- Streaming responses
- Counting tokens and the context limit
- Truncation strategies (first look)

## Materials

- [Ollama chat API](https://docs.ollama.com/api/chat) documentation
- Hugging Face documentation, [Chat templates](https://huggingface.co/docs/transformers/en/chat_templating), the introduction
- Chip Huyen 2025, [*AI Engineering*](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) (O'Reilly), chapter 5 "Prompt Engineering", the sections on system prompts and context

## Lesson paper

Brown et al. 2020, ["Language Models are Few-Shot Learners"](https://arxiv.org/abs/2005.14165), sections 1–2 in-context learning: why the messages you send work like a program.

## Mission

- A command-line chat with your local model in which your code keeps the conversation, streams replies, shows token usage per turn, and warns before the context window fills up.
- Math track activities.

## Checkpoints

- S1: You can draw how the message list grows over five turns and explain why the model needs all of it every time.
- S2: Your Message and Conversation data structures are designed, plus a token-budget rule for when history is too long.
- S3: The chat works with streaming and history.
- S4: Token accounting per turn is logged, and your truncation rule has a test.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- If the model is stateless, what exactly is the *"memory"* of a chatbot?
- What is lost when you drop old messages, and who decides what to drop?
- How does a system prompt differ from a user message from the model's point of view?

## If stuck

- Print the exact JSON you send on each call and compare it with the API documentation example.
- Use your model's tokenizer (Hugging Face tokenizers) to count tokens locally.

## Done when

### Core

- A 10-turn conversation works.
- Token counts per turn are logged.
- The truncation test passes.

### Stretch

A second truncation rule (keep the system prompt and the last N turns) compared with the first on one long conversation.

## AI help

Terminal formatting only.
