# AI Engineer Roadmap

<p align="center"><img src="media/ai-engineer-roadmap.png" width="80%" alt="AI Engineer Roadmap: four stages from foundations to production"></p>

What to learn, build and ship to get hired as an AI engineer. Written for students who can give it a few hours a week alongside a degree. Last reviewed in December 2026.

**Contents:** [The job](#what-an-ai-engineer-does-now) · [What the market wants](#what-the-market-wants) · [Stage 0](#stage-0-foundations) · [Stage 1](#stage-1-how-models-learn) · [Stage 2](#stage-2-build-with-llms) · [Stage 3](#stage-3-production-and-a-specialty) · [Projects](#the-project-ladder) · [Year by year](#your-degree-year-by-year) · [Interviews](#interviews) · [Staying current](#staying-current)

## What an AI engineer does now

An AI engineer builds products on top of models. Most days look like software engineering with a new set of parts: calling models through APIs, connecting them to tools and data, measuring whether the output is any good, and keeping cost, speed and safety under control.

It overlaps with three other roles:

- **ML engineer:** trains, fine-tunes and serves models. More math, data and GPUs.
- **Research engineer:** helps researchers run experiments at scale.
- **Data scientist:** answers questions with data, and sometimes builds models.

This roadmap aims at the AI engineer role, then shows where you can branch out in Stage 3.

## What the market wants

Job posts for AI engineers in 2026 ask for people who can build and run LLM systems, not people who only write prompts:

- **Agents and RAG keep growing.** One monthly tracker of postings in Europe, the US and India saw agent mentions rise from about half to 60% between February and September 2026, and RAG from a third to 45% ([Alexey Grigorev](https://aishippingblog.com/p/trends-in-ai-engineering)).
- **Backend skills and observability are expected.** A study of 3,647 postings at 198 AI companies found APIs, agents and observability at roughly 80% of companies, far ahead of classic ML topics like distributed training ([AIJobPrep](https://aijobprep.app/ai-engineer-skills)).
- **Evals are where you stand out.** In an analysis of 390 postings, evals came up more often than any classic ML framework ([DEV Community](https://dev.to/ali_82f3409ed625e8ba8515b/ai-engineer-roadmap-2026-what-390-job-postings-actually-require-3jdo)), yet few candidates can show real evaluation work.
- **Prompting is a skill, not a job title.** It now sits inside AI engineering, next to structured output, tool design and evals.

These studies use different samples and methods, so read the numbers as direction, not precision.

What has turned into commodity work: thin chatbot wrappers, prompt tricks and demos with no tests. What stays valuable: owning a system end to end, measuring it, and making it cheaper, faster and safer.

## How to use this roadmap

- Go through the stages in order, but start building from day one. Every stage ends with a project.
- Put every project on GitHub with a README that says **what you built, how you measured it and what you learned**. That is your proof of work.
- Use coding agents while you learn, then read and test everything they write. Reviewing AI-written code is part of the job now.

## Stage 0: Foundations

_About 2 to 3 months_

- [ ] Python: functions, classes, packages, virtual environments, type hints.
- [ ] Git and GitHub, the command line, and one editor you know well.
- [ ] HTTP, JSON and calling an API from its docs.
- [ ] SQL basics.
- [ ] Math for ML: vectors and matrices, derivatives, probability and statistics.
- [ ] Data structures and algorithms at interview level. Keep practising through every stage.

Learn with:

- [CS50x](https://cs50.harvard.edu/x/) for a strong start in programming.
- [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/) for the shell, Git and tooling.
- [Mathematics for Machine Learning](https://mml-book.github.io/), a free book.
- [3Blue1Brown on linear algebra](https://www.3blue1brown.com/topics/linear-algebra) for intuition.

**Project:** a command-line tool that calls an LLM API and returns structured JSON, for example turning a messy receipt into a clean record. Done when it handles errors and retries, validates the JSON against a schema and has a few tests.

## Stage 1: How models learn

_About 3 months_

- [ ] Classical ML: train, validation and test splits, overfitting, metrics beyond accuracy.
- [ ] Neural networks and backpropagation, written by hand once.
- [ ] PyTorch.
- [ ] Transformers: tokens, embeddings, attention, context windows.
- [ ] How LLMs are made: pretraining, instruction tuning, preference tuning and reinforcement learning.
- [ ] Reading a paper and reproducing one result.

Learn with:

- [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) by Andrej Karpathy.
- [Practical Deep Learning for Coders](https://course.fast.ai/) by fast.ai.
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course).
- [Build a Large Language Model (From Scratch)](https://github.com/rasbt/LLMs-from-scratch), code and notebooks.
- [Stanford CS336: Language Modeling from Scratch](https://cs336.stanford.edu/) when you want depth.

**Project:** train a small language model yourself, for example with [nanochat](https://github.com/karpathy/nanochat). Done when you can explain every step of the pipeline, show your loss curves and write up what changed when you varied the data or the model size.

## Stage 2: Build with LLMs

_About 3 months. This is the core of the job._

- [ ] Frontier and open-weight models: when to use which, pricing, context and rate limits.
- [ ] Prompts as specifications, structured output and tool calling.
- [ ] RAG: chunking, embeddings, hybrid search, reranking, and knowing when not to use RAG.
- [ ] Agents: tools, planning, memory, multi-step workflows, and when a simple chain works better.
- [ ] [Model Context Protocol](https://modelcontextprotocol.io) servers and [Agent Skills](https://agentskills.io).
- [ ] **Evals:** a test set built from real examples, automatic checks, model-graded checks you have compared against human judgement, and regression tests that run in CI.
- [ ] Observability: traces, logs, and cost and latency per request.
- [ ] Security: prompt injection, data leaks, tool permissions and sandboxing. Start with the [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/).
- [ ] Working with coding agents: writing specs, reviewing diffs and keeping tests honest. [Spec Kit](https://github.com/github/spec-kit) is one approach.

Learn with:

- [Hugging Face AI Agents Course](https://huggingface.co/learn/agents-course).
- [LLM Zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp), a free course on RAG, agents and evals.
- [Claude Cookbooks](https://github.com/anthropics/claude-cookbooks) and the [OpenAI Cookbook](https://developers.openai.com/cookbook) for patterns that work.
- [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) and [promptfoo](https://github.com/promptfoo/promptfoo) for running evals.

**Projects:**

1. A RAG system over documents you care about: course notes, a codebase, a set of regulations. Done when you have a test set of at least 50 real questions and you report retrieval and answer quality before and after one improvement.
2. An agent with tools, running in a sandbox with permission checks. Done when it has evals for success rate, cost and failure modes, plus a write-up of the worst failure you found.
3. An MCP server or agent skill that other people can install. Done when someone who isn't you has used it.

## Stage 3: Production and a specialty

_About 3 to 6 months_

Production skills everyone needs:

- [ ] Serving and inference: batching, KV cache and quantization with [vLLM](https://github.com/vllm-project/vllm), [SGLang](https://github.com/sgl-project/sglang) or [llama.cpp](https://github.com/ggml-org/llama.cpp).
- [ ] Fine-tuning when prompting isn't enough: LoRA and preference tuning with [TRL](https://github.com/huggingface/trl) or [Unsloth](https://github.com/unslothai/unsloth).
- [ ] Deployment: containers, one cloud, autoscaling, GPUs on demand.
- [ ] Evals and monitoring in production: drift, feedback loops, A/B tests.
- [ ] Privacy and compliance basics for the data you handle.

Then pick one specialty:

- **Agents and AI products:** product sense, UX for AI, reliability. Forward-deployed and solutions engineering roles now show up at most AI companies.
- **ML infrastructure:** GPU programming, distributed training, inference performance. Start with the [GPU MODE lectures](https://github.com/gpu-mode/lectures) and the [Ultra-Scale Playbook](https://huggingface.co/spaces/nanotron/ultrascale-playbook).
- **Applied research:** reproduce papers, run ablations, publish.
- **AI in your branch:** robotics, chip design, energy, health or finance, where domain knowledge plus AI is rare. Find your branch in the [main list](README.md).
- **AI security:** red-teaming, safety evals and secure agent design.

**Project:** fine-tune a small open model for one narrow task and compare it with the best prompt on a frontier model. Done when you report quality, cost per 1,000 requests and latency for both, and explain which one you would ship.

## The project ladder

| # | Project | What it proves |
| --- | --- | --- |
| 1 | LLM command-line tool with structured output | You can call models reliably |
| 2 | Small language model trained yourself | You understand what's inside |
| 3 | RAG system with a real test set | You can measure quality |
| 4 | Sandboxed agent with evals | You can build agents safely |
| 5 | MCP server or skill other people use | You can ship to others |
| 6 | Fine-tuned model versus prompt, with costs | You can make engineering trade-offs |
| 7 | A product with real users and monitoring | You can own a system end to end |
| 8 | Merged pull requests to an AI open-source project | You can work in someone else's codebase |

## Your degree, year by year

- **Year 1:** Stage 0. Programming, math and Git. Start your GitHub profile.
- **Year 2:** Stage 1 and your first RAG project. Join a club, a hackathon or an open-source program.
- **Year 3:** Stage 2 and an internship. Ship projects 3 to 5.
- **Year 4:** Stage 3, a specialty and a capstone that uses AI in your branch.

Already in your final year? Move through Stage 0 quickly, then go straight to projects 3, 4 and 6. Together they show most of what employers ask for.

## Interviews

Expect four kinds of rounds:

- **Coding:** data structures and algorithms still matter.
- **ML and LLM fundamentals:** attention, training, evaluation metrics, fine-tuning versus RAG.
- **LLM system design:** design a support agent or a document search system, covering evals, cost, latency and failure modes.
- **Project deep dive or take-home:** be ready to defend every number in your READMEs.

Free prep: [Machine Learning Interviews](https://huyenchip.com/ml-interviews-book/) by Chip Huyen.

## Staying current

Give it an hour a week:

- [Hugging Face Papers](https://huggingface.co/papers) for new research.
- [GitHub Trending](https://github.com/trending) for the tools people are adopting.
- [Simon Willison's Weblog](https://simonwillison.net/) for careful, hands-on notes on new models and tools.

Then build something small with whatever is new. That habit compounds faster than any course.

---

This roadmap is reviewed every few months. To suggest a change, read the [contribution guidelines](contributing.md) and open an issue or pull request.
