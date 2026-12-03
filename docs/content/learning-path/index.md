---
title: Learning Path
description: This path is designed to help you learn the fundamentals of machine learning and artificial intelligence.
---

*Laptop-Scale Research Lab · Prepared for Julian · December 2026*

How the program works: the goal, the courses and their order, the lesson rhythm, the math track, reviews, mentoring, writing, the portfolio, compute and the road to a research-engineer role.

> Read this first. Each course has its own document; this guide holds the rules they share. Program v4.0 replaces v3.2 (section 17 lists what changed).

## The program in one page

Learning by building. One lesson a week, a mini-project in every lesson, a working public demo at the end of every module, one paper per lesson, and half an hour of math exercises a week.

**Three principles**

- **The slow spiral.** Each course starts from something that works and goes down one layer per module, rebuilding each layer yourself until you reach the math underneath. What doesn't fit is deferred, not crammed.
- **Durable core, replaceable vehicle.** Every lesson teaches something that will still be true in ten years (linear algebra, probability, optimization, an algorithm, an experimental method) through something current (a model, a library, a protocol). The core is what the skill checkpoints test. The vehicle is named so you can start today, and you may swap it at any review.
- **The portfolio is the degree.** Without a diploma, what you built is the proof. Everything you release is tested against a reference, reproducible with one command, reported with error bars and labelled honestly (section 8).

**Structure.** Four courses. Every course has **4 modules**; every module has **12 lessons**: 10 mission lessons, 1 buffer lesson and 1 milestone lesson. That is 48 lessons per course and 192 in the program.

| Courses | Lessons | What it is |
|---|---|---|
| **Course 1: Agents and models** | 48 | Build a research-assistant agent from scratch, then open its brain: what models output, how they learn, and your own Transformer inside your agent. |
| **Course 2: Training models** | 48 | Classical ML and the statistics to judge it; pretrain a modern small model; the science of training; post-train it into an assistant and evaluate it. |
| **Course 3: Scale, reinforcement learning and generative models** | 48 | Training and serving systems on real GPUs; RL from first principles to RL on language models and agents; probabilistic and generative modelling. |
| **Course 4: Understanding models, and your first paper** | 48 | Mechanistic interpretability, features, alignment science and evaluations on your own models; a research project ending in a submitted paper. |

---

## The courses, the order... and why

### Course 1

Title: ***"Agents and models"***. The course is about **what models do** and **how they learn**.

| Module | Durable core | Milestones |
|---|---|---|
| **1: An agent from scratch** | Agent loops, tool calling, isolation, retrieval as geometry, statistics by simulation | Research assistant v1, measured on your own eval set with confidence intervals |
| **2: What the model actually outputs** | Tokenization, probability, information theory, experimental design, linear algebra of embeddings | The agent inspector, a pre-registered experiment and a paper reproduction |
| **3: How models learn** | Calculus, least squares, maximum likelihood, backpropagation, automatic differentiation | Your own deep-learning framework training real models |
| **4: Your own Transformer, inside your agent** | Attention, the Transformer, compute accounting, equivalence testing | Your own GPT, GPT-2's weights in your code, a public storyteller demo, a research note |

### Course 2

Title: ***"Training models"***. The course is about **how to train models** and **how to evaluate them**.

| Module | Durable core | Milestones |
|---|---|---|
| **1: Machine learning beyond neural networks; and the statistics to judge it** | Bias–variance and cross-validation, trees and boosting, clustering and EM, Bayesian inference, hypothesis tests and multiple comparisons, what generalization theory promises | A tabular benchmark: your models vs LightGBM vs your own MLP, analysed properly |
| **2: Modern pretraining at laptop scale** | Resource accounting, the modern Transformer block, data deduplication, filtering and decontamination, a training stack from primitives, ablations | lab-lm v1: a small language model pretrained on your own corpus, released with model and data cards |
| **3: The science of training** | Conditioning and momentum, curvature and Hessian-vector products, adaptive optimizers, gradient noise and batch size, hyperparameter transfer across width, scaling laws with a dated prediction, a first GPU lesson | A training-science report and lab-lm v2, checked against your own prediction |
| **4: Post-training and evaluation** | Supervised fine-tuning and loss masking, low-rank adaptation, preference learning (Bradley–Terry, DPO derived by hand), judge validation, distilling agent trajectories | lab-assistant v1 running as your agent's brain, with an evaluation suite. |

### Course 3

Title: ***"Scale, reinforcement learning and generative models"***. The course is about **how to train at scale** and **how to use RL and generative models**.

| Module | Durable core | Milestones |
|---|---|---|
| **1: Systems for training and inference** | Profiling, mixed precision, data loading, multi-GPU training, quantization, batching and serving, experiment and eval infrastructure | A reproducible train-and-evaluate pipeline on rented GPUs with a cost report.
| **2: Reinforcement learning from first principles** | MDPs and Bellman equations, value iteration, temporal-difference learning, policy gradients, baselines and advantages, PPO | Your own RL library, verified on control tasks |
| **3: RL for language models and agents** | Policy gradients on token sequences, verifiable rewards, group-relative methods, what RL changed (pass@k, KL), reward hacking, RL for tool use | lab-agent-rl: a model that measurably improves at a task inside your agent |
| **4: Probabilistic and generative modelling** | Kernels, Gaussian processes and Bayesian optimization, variational inference and the ELBO, VAEs, diffusion and flow matching, evaluating generative models | A generative lab (VAE vs flow matching, head to head) and a Bayesian optimizer you reuse |

### Course 4

Title: ***"Understanding models, and your first paper"***. The course is about **mechanistic interpretability**, **alignment science** and **research methods**.

| Module | Durable core | Milestones |
|---|---|---|
| **1: Looking inside** | The residual stream, logit attribution, circuits, causal interventions (patching), probing with controls | lab-viz and three reproductions |
| **2: Features and knowledge** | Superposition, dictionary learning, steering, model diffing, knowledge in weights (causal tracing and rank-one editing) | A feature lab and an audit of your own post-training |
| **3: Alignment science and evaluations** | Evals as experiments, model organisms, monitors, chain-of-thought faithfulness, control evaluations | A public audit kit |
| **4: Research: your first paper** | Choosing a question, novelty, pilots, pre-registration, controls, robustness, writing, outside review | A submitted workshop or journal paper |

**Order.** Course 1 → Course 2 → Course 3 → Course 4. Courses 3 and 4 can be swapped at the end of Course 2. Course 4 first is the more direct route to AI-safety; Course 3 first is the stronger preparation for training and infrastructure.

---

## How a lesson works

A lesson is about five and a half hours: four and a half in five sessions, plus the lesson paper and the math track.

| Session | Time | What you do |
|---|---|---|
| **S1: Understand** | ~45 min | Start with five minutes of recall. Work through the materials; be able to explain the lesson's concepts in your own words. |
| **S2: Design or derive** | ~45 min | Pen and paper: derive the math, or design the experiment or the code. |
| **S3: Build** | ~75 min | Implement. Start with the test you want to pass. |
| **S4: Build and test** | ~75 min | Finish, test, run, measure, make the figure. |
| **S5: Write and show** | ~30 min | Lab-notebook entry, idea log, one recall question, and a paragraph toward the module's post. |
| **Lesson paper** | ~30 min | First pass (title, abstract, introduction, figures, conclusion), then the one section that matters most. A 5-line note in papers/log.md. |
| **Math track** | ~30 min | The module's textbook exercises (section 4). |

Every mission lesson has the same parts: **Why**, **Learn**, **Materials**, **Lesson paper**, **Mission**, **Checkpoints**, **Guiding questions**, **If stuck** and **Done when**.

**Rules**

- **Done when has two levels.**
  - **Core** is the contract: the lesson is finished when the core criteria are true.
  - **Stretch** is what to do if time remains. Skipping stretch is never a failure; skipping core means the lesson is still open.
- **Measure, then adjust.** Log your hours every lesson.
- **Overflow:** if a lesson's core clearly needs more than about seven hours, split it. Never skip tests to save time.
- **Testing out:** if you already know a lesson's material, meet its core quickly and move on.
- **Recall:** each S5 adds one question about this lesson to `notes/recall.md`. Each S1 starts by answering, from memory and on paper, the question from the last lesson and one from about eight lessons ago.
- **Parking notes:** when a session ends mid-task, write the next concrete step in your notebook.
- **Idea log:** every question goes into `notes/ideas.md`. Mini-projects and papers come from it.
- **Unattended compute is free:** overnight training doesn't count against your hours. One job per night.
- **Derive before you code** whenever a lesson has math, let check_grad or a reference implementation confirm it.

---

## The math track

Half an hour a week, separate from the lessons, in the module's textbook. The lessons use math when they need it; the track makes sure you can do it without the code in front of you.

- Each module names its chapters in a small table. Do **two or three end-of-section exercises a week**, on paper: at least one you can do and one you can't yet.
- Mark every exercise you could not finish. The last block of each course is cumulative review: you redo the marked ones.
- If a week is short, the math track is the last thing to drop, not the first. It is the part of the program that will never go out of date.

| Course | Module 1 | Module 2 | Module 3 | Module 4 |
|---|---|---|---|---|
| **Course 1** | Linear algebra I | Probability | Vector calculus and eigenvalues | SVD, optimization, review |
| **Course 2** | Statistics | Linear algebra II, joint distributions | Optimization, the bootstrap | Information theory |

Course 3's math track is probability II, Markov chains, importance sampling and Gaussians. Course 4's is causal inference, linear algebra for interpretability and inference for rates, with a reading track in its research module.

---

## Modules and milestones

Each module ends with a **buffer lesson** and a **milestone lesson**. The milestone has six parts:

- **Demo:** the module's working system, shown in two minutes.
- **Release:** code with a README, an English summary and an honest label (a learning artifact, a reproduction or a contribution).
- **Post:** the module's post (**≤1,500 words**), assembled from your S5 paragraphs.
- **Human review:** one person other than you looks at the code or the post and tells you one thing to fix. A study partner, a colleague, or someone in a community counts.
- **Skill checkpoint:** an oral exam on the module's skills, plus two questions from earlier modules. Each skill is marked solid, shaky or missing. Shaky skills get a review slot in the next buffer lesson.
- **Module review:** hours vs plan, overrun factor, what overflowed, the fun meter (1–5), what to change in the next module.

## The course review

At the end of every course:

- **Portfolio:** go through the course's "By the end you can show" list (done, partial or skipped, and why). Update your portfolio page.
- **Numbers:** median hours per lesson, overrun factor, overflowed lessons, side quests taken, papers read, math exercises done and marked.
- **Fun check:** what you loved, what you dreaded, what you want more of.
- **Learning check:** an oral exam on a sample of the course's skill-checkpoint questions, and one derivation from the math track.
- **Field scan:** new course editions, notable papers, new tools, what research-engineer job descriptions ask for this year.
- **Vehicle swap:** which models, libraries and tools in the next course should be replaced by current ones.
- **Decisions:** AI-assistance policy, research home, what to change in the next course.
- **Output:** the next course document revised and agreed before you start it.

---

## The portfolio is the degree

What you build has to convince someone who has never met you. That takes more than code that runs.

- **A portfolio page**, in English, updated at every milestone: one line per artifact, what it shows you can do, a link, and its honest label.
- **Proof standards for every release:**
  - *Verified:* tests against a reference implementation or a hand-computed case.
  - *Reproducible:* one command regenerates every number and figure.
  - *Measured:* results come with uncertainty and the number of seeds or tasks.
  - *Honest:* the README says what it is (learning artifact, reproduction, contribution), what it is not, and what failed.
- **Depth over count.** A reviewer will open one repository, not twelve. At each course review, choose the one artifact you would show first and spend a buffer lesson making it excellent.
- **Writing is part of the proof.** One post per module (≤1,500 words): The problem · Intuition · The mathematics · Implementation · Results · What went wrong · References. Research notes, reproduction reports and papers.
- **Lab notebook every lesson** (notes/lessons/lNN.md) and **paper log every lesson** (papers/log.md).

## Reading and research methods

**Reading:** every mission lesson has a lesson paper, usually a classic behind that lesson's topic. Over the program that is about 160 papers, read in context. Frontier reading happens through the field scan at each course review and in Course 4.

**Research methods are taught from the first module, not saved for the end.**

| Course | Research elements |
|---|---|
| **Course 1** | Statistics by simulation and a power analysis before your first eval; an eval suite with confidence intervals; a pre-registered experiment; a reproduction of "Lost in the Middle"; a mini research project with an English note and outside feedback |
| **Course 2** | A properly analysed benchmark; ablations with seeds; a hyperparameter-transfer reproduction; a scaling-law fit with a dated prediction; post-training evaluated with paired intervals and a validated judge |
| **Course 3** | RL results over seeds; a pre-registered test of what RL changed; a reward-hacking audit; a fair head-to-head of generative models |
| **Course 4** | Reproductions of classic interpretability results; model organisms and evals; a research project ending in a submitted paper |

**Three habits that never change:**
- Write the hypothesis and the analysis plan before running.
- Ask how small a difference your experiment could detect before believing its result.
- Report "inconclusive" when that is the truth.

---

## AI assistance

The rule follows the skill checkpoints.

- **Write by hand** everything a skill checkpoint tests: the agent loop, parsers, samplers, tokenizers, gradients, autograd, attention, training loops, statistics. Each module lists its hand-written core.
- **AI coding help is allowed for plumbing:** plotting, command-line interfaces, CI configuration, file and download handling, HTML demos, LaTeX. Each lesson says where. You still read and test what it wrote.
- **LLMs are allowed as research instruments and as the product:** your agent's brain, data generators, judges, labelers and critics, always disclosed.
- **AI is allowed to explain concepts** and to review code you already wrote.
- **A simple test:** if someone asked you to rewrite it on a whiteboard, could you? If it is on a skill checkpoint, the answer must be yes.
- **Reviewed at every course review.** Working well with coding agents is itself a research-engineering skill.

---

## Responsible research

- **Sandbox anything that runs model-written code,** and treat third-party tools and servers as untrusted.
- **Model organisms stay private by default** (Course 4): backdoored or misaligned models are not published as weights unless the original authors did so and you follow their practice.
- **No capability uplift for harm;** keep harmful data out of public repos when the source paper did.
- **Data hygiene:** respect licenses and terms; mask personal information; document provenance.
- **Disclose instruments:** say when an LLM generated data, judged outputs or labelled anything.

---

## Vehicles in use (replace freely)

These are today's tools for the durable ideas. None of them is the point.

| Durable idea | Today's vehicle |
|---|---|
| A local language model behind an HTTP API | Ollama or the mlx-lm server; Qwen3 4B–8B in 4-bit |
| A small open model you can read logits from | Qwen3-0.6B or GPT-2 small |
| Tensors with automatic differentiation | Your own framework, then PyTorch (MPS) |
| Isolation for untrusted code | A container with no network |
| A reference Transformer with public weights | GPT-2 small |
| A small story corpus | TinyStories; TinyShakespeare for character-level work |
| A place to publish a demo | Hugging Face Spaces |

---

## Templates

### Paper note (papers/log.md, 5 lines)

```
## <Authors year, "Title"> — Lesson N
1. Problem: what question does it answer?
2. Key idea: the one idea that matters, in my words.
3. Evidence: the main experiment or proof, and how convincing it is.
4. Doubts: what I'd question, or what has changed since.
5. Link: how it connects to this lesson's build.
```

### Lab-notebook entry (notes/lessons/<lesson-number>.md)

```
# Course N — Module M — Lesson NN — <title>
Hours: S1, S2, S3, S4, S5, paper or math
What I did:
  - What I learned (one paragraph, no notes)
  - What surprised me
Core done-when: ✓/✗
Stretch: ✓/✗/skipped
Recall question added
Open questions (→ ideas.md)
Next step (parking note)
```

### Experiment README

```
Question
  - Hypothesis (written before running)
  - Smallest difference this design can detect
Setup (model, data, config, seeds, compute, git commit)
Results (tables/figures from logs, with uncertainty)
Conclusion (or "inconclusive")
```

### Reproduction report (papers/<author><year>/REPORT.md)

```
Claim reproduced (one sentence)
What I reproduced vs skipped
Setup differences
Results side by side with the paper
Verdict and why
What I learned that the paper didn't say
```

### Portfolio entry (one line per artifact)

```
Name: <Name>
Purpose: <what it shows I can do>
Label: <learning artifact / reproduction / contribution>
Link: <link>
Verification: <how it was verified>
```
