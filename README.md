# How to become an AI engineer, for free

I got a master's degree in AI so you don't have to. This is every free link from my Reels, **newest Reel first**. Everything here is free to read or watch.

I'm Nem, an AI engineer. I build apps with Claude. More on Instagram: [@nemblagojevic](https://www.instagram.com/nemblagojevic/)

New to AI? Start at the bottom with [Understand how AI learns](#understand-how-ai-learns) and work your way up.

## Find the Reel you just watched

Newest first. Tap one to jump to its links.

- **Dec 9** · [Forward deployed engineer: what it is and how to get started](#forward-deployed-engineer-what-it-is-and-how-to-get-started)
- **Dec 6** · [Study these 3, in order, to get hired in AI](#study-these-3-in-order-to-get-hired-in-ai)
- **Dec 3** · [Software engineer to AI engineer: the translation](#software-engineer-to-ai-engineer-the-translation)
- **Dec 2** · [3 GitHub repos I'd learn from to get AI interviews](#3-github-repos-id-learn-from-to-get-ai-interviews)
- **Dec 1** · [3 more projects that will get you interviews](#3-more-projects-that-will-get-you-interviews)
- **Dec 1** · [3 questions to answer before an AI engineer interview](#3-questions-to-answer-before-an-ai-engineer-interview)
- **Nov 30** · [3 projects for your resume](#3-projects-for-your-resume)
- **Nov 30** · [Free certificates for an AI job](#free-certificates-for-an-ai-job)
- **Nov 29** · [The papers: how modern LLMs work, in order](#the-papers-how-modern-llms-work-in-order)
- **Nov 28** · [Build an AI agent](#build-an-ai-agent)
- **Nov 27** · [Understand how AI learns](#understand-how-ai-learns)

---

## Forward deployed engineer: what it is and how to get started

*From my Reel on Dec 9, 2026.*

Forward deployed engineer (FDE) job postings went up over 1,000% from January to August 2026, against the same months of 2025, and the median advertised salary is over $188K (Lightcast data, via Fortune). You get embedded inside a company, work with their subject matter experts, and build custom AI solutions that fit into their workflow. You own it end to end.

**What the job is**

1. **Fortune: forward deployed engineers.** The postings data, the pay, and what the role looks like.
   https://fortune.com/2026/09/03/forward-deployed-engineers-fast-growing-six-figure-silicon-valley-job-integrate-ai-with-customers-tech-careers-palantir/

**What you'd build for a client**

2. **Building effective agents** (Anthropic). When to use a simple workflow and when you need an agent. Start here before you build anything for a customer.
   https://www.anthropic.com/research/building-effective-agents
3. **12-Factor Agents** (Dex Horthy, HumanLayer). How to make agents reliable enough for real customers.
   https://github.com/humanlayer/12-factor-agents
4. **Contextual Retrieval** (Anthropic). RAG over a company's own documents, and how to measure when retrieval fails.
   https://www.anthropic.com/research/contextual-retrieval
5. **Build an MCP server** (Model Context Protocol). How you connect a model to a client's own databases and tools.
   https://modelcontextprotocol.io/docs/develop/build-server
6. **Build evaluations** (Claude docs). How you prove to a client that your solution works, and keeps working.
   https://platform.claude.com/docs/en/test-and-evaluate/develop-tests

[↑ Back to the list](#find-the-reel-you-just-watched)

---

## Study these 3, in order, to get hired in AI

*From my Reel on Dec 6, 2026.*

I got hired in AI before finishing my master's. If you want a job in AI, study these three, in this order.

1. **AI Engineering Field Guide** (Alexey Grigorev, on GitHub). Built from thousands of real AI engineer job posts: what to learn, what interviews ask, and how to handle offers.
   https://github.com/alexeygrigorev/ai-engineering-field-guide
2. **12-Factor Agents** (Dex Horthy, HumanLayer). A 17-minute talk and a free guide on making AI agents reliable enough for real customers.
   Talk: https://www.youtube.com/watch?v=8kMaTybvDUw
   Guide: https://github.com/humanlayer/12-factor-agents
3. **Agentic AI** (Andrew Ng, DeepLearning.AI). About 10 hours on reflection, tool use, evals, error analysis, and cost and latency. Free to watch; the certificate needs a paid plan.
   https://www.deeplearning.ai/courses/agentic-ai/

[↑ Back to the list](#find-the-reel-you-just-watched)

---

## Software engineer to AI engineer: the translation

*From my Reel on Dec 3, 2026.*

If you're a software engineer, you already know half of AI engineering. Each skill below maps to something you've done before.

1. **Structured output** (you know: REST APIs). Ask the model to send back JSON that matches a schema.
   Start here: Claude docs, Structured outputs
   https://platform.claude.com/docs/en/build-with-claude/structured-outputs
2. **RAG** (you know: search). Search your own data, then put a model on top of the results.
   Start here: Claude Cookbooks, Retrieval Augmented Generation (basic RAG, then summaries, then reranking, each one measured)
   https://github.com/anthropics/claude-cookbooks/blob/main/capabilities/retrieval_augmented_generation/guide.ipynb
3. **Evals** (you know: unit tests). Same idea, but the answer changes every run.
   Start here: Hamel Husain, AI Evals: Everything You Need to Know
   https://hamel.dev/blog/posts/evals-faq/
4. **Agents** (you know: a while loop). The model decides which function to call each round.
   Start here: Claude docs, Tool use with Claude (read "How tool use works")
   https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview

[↑ Back to the list](#find-the-reel-you-just-watched)

## 3 GitHub repos I'd learn from to get AI interviews

*From my Reel on Dec 2, 2026.*

If I wanted AI engineer interviews next week, these are the three repos I'd learn from. Pick one, learn and build with it, and put it on your resume.

1. **nanochat, by Andrej Karpathy.** Train your own small ChatGPT: tokenizer, pretraining, fine-tuning, evaluation and inference, with a chat UI at the end.
   https://github.com/karpathy/nanochat
2. **RAG Techniques.** Every trick for better retrieval quality, each in its own notebook tutorial.
   https://github.com/NirDiamant/RAG_Techniques
3. **Awesome LLM Apps.** 100+ working agent and RAG apps. Clone one and make it yours to solve a specific problem.
   https://github.com/Shubhamsaboo/awesome-llm-apps

[↑ Back to the list](#find-the-reel-you-just-watched)


## 3 more projects that will get you interviews

*From my Reel on Dec 1, 2026.*

Three more I'd build this week, after [the first three](#3-projects-for-your-resume). Same rule: put each one on GitHub with a short demo video.

1. **An eval suite.** A golden dataset with happy paths, edge cases, adversarial prompts and real production failures. Run it on every change, so you can show a prompt got better instead of guessing.
   Start here: Claude docs, Define success criteria and build evaluations
   https://platform.claude.com/docs/en/test-and-evaluate/develop-tests
   For the adversarial prompts: promptfoo, Red teaming
   https://www.promptfoo.dev/docs/red-team/
2. **An MCP server, built from scratch.** Companies build their own to connect their LLMs to legacy databases and systems. Build one that connects a model to a real database or tool.
   Start here: Model Context Protocol, Build an MCP server
   https://modelcontextprotocol.io/docs/develop/build-server
3. **Fine-tune a small open model with LoRA** (low-rank adaptation) on one narrow task. Show where it beats a prompt, and where it doesn't.
   Start here: Hugging Face LLM Course, LoRA (Low-Rank Adaptation)
   https://huggingface.co/learn/llm-course/chapter11/4
   Free GPU notebooks to run it: Unsloth
   https://unsloth.ai/docs/get-started/unsloth-notebooks

[↑ Back to the list](#find-the-reel-you-just-watched)


## 3 questions to answer before an AI engineer interview

*From my Reel on Dec 1, 2026.*

The three I'd make sure I could answer. The short answer first, then where to go deeper.

1. **Your RAG app gives a wrong answer. Did retrieval break, or generation?** Check what was retrieved first. If the right chunk isn't there, it's retrieval.
   Go deeper: Ragas, Context Recall (measures whether retrieval found what the answer needs)
   https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_recall/
2. **Your agent works 9 out of 10 times. How do you troubleshoot the 10th?** Log every step, add retries and timeouts, and a fallback.
   Go deeper: Anthropic, Building effective agents
   https://www.anthropic.com/research/building-effective-agents
3. **How would you cut the cost of an agent in production?** Cache repeated prompts, route easy requests to smaller models, and trim the context.
   Go deeper: Claude docs, Prompt caching
   https://platform.claude.com/docs/en/build-with-claude/prompt-caching
   RouteLLM (sends easy requests to cheaper models)
   https://github.com/lm-sys/RouteLLM
   Anthropic, Effective context engineering for AI agents
   https://www.anthropic.com/research/effective-context-engineering-for-ai-agents

[↑ Back to the list](#find-the-reel-you-just-watched)


## 3 projects for your resume

*From my Reel on Nov 30, 2026.*

The three I'd put on my resume if I needed an interview tomorrow. Put each one on GitHub with a short demo video.

1. **A RAG system** with vector embeddings, retrieval evaluation and reranking. Check that the right chunk comes back before you tune anything else.
   Start here: Anthropic, Contextual Retrieval (chunking, embeddings, measuring failed retrievals, reranking)
   https://www.anthropic.com/research/contextual-retrieval
2. **A multi-agent pipeline in LangGraph.** One agent plans, a few work in parallel, and one judges the output. Show what happens when one agent fails: it times out, retries, and the judge still checks the result.
   Start here: LangGraph docs, Workflows and agents (parallel workers, orchestrator and workers, evaluator)
   https://docs.langchain.com/oss/python/langgraph/workflows-agents
   Also good: Anthropic, How we built our multi-agent research system
   https://www.anthropic.com/research/multi-agent-research-system
3. **A browser agent.** Give it a goal, and it navigates through web pages until the goal is met.
   Start here: Microsoft, Playwright MCP (lets a model drive a real browser)
   https://github.com/microsoft/playwright-mcp
   Or: browser-use (a Python library for browser agents)
   https://github.com/browser-use/browser-use

[↑ Back to the list](#find-the-reel-you-just-watched)


## Free certificates for an AI job

*From my Reel on Nov 30, 2026.*

The three I'd get if I were looking for an AI job, in order. All free, certificate included.

1. **Anthropic Academy, Building with the Claude API.** Calling the API, tool use and RAG, with a free certificate of completion. The course is moving to academy.claude.com in early December 2026; search for the course name there.
   https://academy.claude.com/
   Current course page until the move: https://anthropic.skilljar.com/claude-with-the-anthropic-api
   Take the free version. The Coursera version charges for its certificate.
2. **Hugging Face, AI Agents Course.** How agents think, call tools and act in a loop, and you build them in smolagents, LlamaIndex and LangGraph. The certificate is free, with no deadline.
   https://huggingface.co/learn/agents-course
3. **Kaggle Learn, Intro to Machine Learning.** Classic machine learning, not just LLMs. Free, about 3 hours.
   https://www.kaggle.com/learn/intro-to-machine-learning

A certificate won't get you hired on its own. Put it next to a project you built, like [the ones above](#3-projects-for-your-resume).

[↑ Back to the list](#find-the-reel-you-just-watched)


## The papers: how modern LLMs work, in order

*From my Reel on Nov 29, 2026.*

Read the abstract and the figures first. All free on arXiv.

1. **Attention Is All You Need** (Vaswani et al., 2017). The Transformer: self-attention, no recurrence. The T in GPT.
   https://arxiv.org/abs/1706.03762
2. **Language Models are Few-Shot Learners** (Brown et al., 2020). GPT-3: 175B parameters, new tasks from a few examples in the prompt, no fine-tuning.
   https://arxiv.org/abs/2005.14165
3. **Training language models to follow instructions with human feedback** (Ouyang et al., 2022). InstructGPT and RLHF: people preferred a 1.3B model's answers over 175B GPT-3's.
   https://arxiv.org/abs/2203.02155
4. **Training Compute-Optimal Large Language Models** (Hoffmann et al., 2022). Chinchilla: double the parameters, double the data. 70B on 4× the data beat 280B Gopher on the same compute.
   https://arxiv.org/abs/2203.15556

[↑ Back to the list](#find-the-reel-you-just-watched)


## Build an AI agent

*From my Reel on Nov 28, 2026.*

### 1. Build it: how agents work in a loop, and tool calling
- ★ **How We Build Effective Agents**, Barry Zhang, Anthropic (talk, ~15 min)
  https://www.youtube.com/watch?v=D7_ipDqhtwk
- **Hugging Face, AI Agents Course** (free certificate)
  https://huggingface.co/learn/agents-course

### 2. Measure it: evals take you from proof of concept to production
- **Hugging Face Agents Course, Observability & Evaluation** (bonus unit)
  https://huggingface.co/learn/agents-course/bonus-unit2/introduction
- ★ **Anthropic, Demystifying evals for AI agents**
  https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
- **Hamel Husain, Your AI Product Needs Evals**
  https://hamel.dev/blog/posts/evals/

### 3. Connect it: MCP servers, tools and retrieval
- **Hugging Face, MCP Course**, built with Anthropic (free certificates)
  https://huggingface.co/learn/mcp-course
- ★ **Building Agents with MCP**, full workshop, Mahesh Murag, Anthropic
  https://www.youtube.com/watch?v=kQmXtrmQ5Zg

### 4. Make it cheap: fewer, cheaper tokens
- **LMSYS, RouteLLM**: model routing, so easy requests go to a cheaper model
  https://lmsys.org/blog/2024-07-01-routellm/
- ★ **Anthropic, Effective context engineering for AI agents**
  https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- **Prompt caching** (Claude docs)
  https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- **Batch processing** (Claude docs)
  https://platform.claude.com/docs/en/build-with-claude/batch-processing

★ = the one I talk about in the Reel.

[↑ Back to the list](#find-the-reel-you-just-watched)


## Understand how AI learns

*From my Reel on Nov 27, 2026.*

1. **3Blue1Brown, Neural networks** (YouTube). The best intuition for how these models actually learn.
   https://www.3blue1brown.com/topics/neural-networks
2. **Andrej Karpathy, Neural Networks: Zero to Hero.** You build a GPT from scratch, in code.
   https://karpathy.ai/zero-to-hero.html
3. **fast.ai, Practical Deep Learning for Coders.** Real models, less maths.
   https://course.fast.ai/
4. **Claude Academy.** Free courses on building with AI, from the API to Claude Code.
   https://academy.claude.com/

Then build one thing with it, like [the AI agent above](#build-an-ai-agent).

[↑ Back to the list](#find-the-reel-you-just-watched)

---

Links checked November and December 2026. If one breaks, open an issue.
