---
title: 05- A safe code-execution tool
tags:
  - Mission Lesson
---

## Why

Running code is the ***most powerful*** tool you can give an agent, and the ***most dangerous***. You might already know about containers; the new part is the threat model when the code's author is a language model that reads untrusted text.

## Learn

- Isolation levels: subprocess vs container vs virtual machine
- Least privilege: filesystem, network, time and memory limits
- Threat modeling: what could model-written code do?
- Returning *stdout*, *stderr* and *exit* status to the agent
- Prompt injection (first look): instructions hidden inside data

## Materials

- [Docker documentation](https://docs.docker.com/), running containers with no network, read-only mounts and memory/CPU limits (Docker Desktop, OrbStack or Colima on macOS)
- Python documentation, the [subprocess](https://docs.python.org/3/library/subprocess.html) module (timeouts)
- [OWASP Top 10 for LLM Applications](https://owasp.org/projects/top-10-for-large-language-model-applications), the entries on prompt injection and excessive agency

## Lesson paper

Greshake et al. 2023, ["Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection"](https://arxiv.org/abs/2302.12173), the attack your sandbox and trust boundaries defend against.

## Mission

- A *run_python* tool that executes model-written code in an isolated container (no network, time and memory limits, only a scratch folder), returns output and errors to the agent, and contains five deliberately dangerous snippets.
- Math track activities.

## Checkpoints

- S1: Your threat model lists what malicious or buggy code could do on your machine.
- S2: Your isolation design and limits are written down, including exactly what the tool may access.
- S3: The tool works inside the agent loop and returns *stdout*, *stderr* and *exit* status.
- S4: Red team: deleting files, a network call, an infinite loop, a memory bomb and reading `~/.ssh` are all contained, and tests prove it.
- S5: You have a lab-notebook entry, an idea log, one recall question, and a paragraph toward the module's post.

## Guiding questions

- Why is "the model wouldn't do that" not a security argument?
- What could a prompt injection hidden in a PDF make your agent do?
- What is the smallest set of permissions this tool needs?

## If stuck

- Get a subprocess-with-timeout version working first, then move it into a container.

## Done when

### Core

- All 5 red-team snippets are contained by automated tests
- The agent uses *run_python* to compute a correct statistic from a CSV file.

## Stretch

A sixth attack of your own design, and one paragraph on what your sandbox still does not protect against.

## AI help

Container configuration files. The threat model and the tests are yours.
