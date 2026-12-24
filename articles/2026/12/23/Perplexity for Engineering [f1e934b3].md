---
id: "f1e934b3ab8e01b4"
title: "Perplexity for Engineering"
url: "https://perplexity.ai/hub/blog/introducing-perplexity-for-engineering"
link: "https://perplexity.ai/hub/blog/introducing-perplexity-for-engineering"
source: "Perplexity AI"
domain: "perplexity.ai"
source_type: "community"
collector: "hackernews"
date: "2026-12-23T20:41:53Z"
published_date: "2026-12-23"
collected_at: "2026-12-24T13:03:37Z"
authors: ["gmays"]
language: "en"
summary: "Introducing Perplexity for Engineering\nA coding agent that switches frontier models mid-task, runs on any machine, and keeps working after the laptop closes.\nNot long ago, an engineer worked with one agent in one terminal on a single idea. Now engineers run many coding agents in parallel, across different models and machines, building multiple features at once. This shift requires models suited…"
tags: []
orgs: ["Perplexity", "Anthropic", "Google", "Nvidia", "OpenAI"]
topics: ["agents & coding", "models & research", "chips & infrastructure", "products & launches"]
content_source: "fulltext"
word_count: 1288
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51028620"
score: 86
comments: 37
community: "Hacker News"
---

# Perplexity for Engineering

Perplexity AI · gmays · 2026-12-23

Introducing Perplexity for Engineering
A coding agent that switches frontier models mid-task, runs on any machine, and keeps working after the laptop closes.
Not long ago, an engineer worked with one agent in one terminal on a single idea. Now engineers run many coding agents in parallel, across different models and machines, building multiple features at once. This shift requires models suited to each task, more compute than a single laptop holds, and agents that keep working after sessions end.
Today, we’re launching Perplexity for Engineering, a coding agent built for the way engineers want to work, across local development environments, remote machines, and the cloud. It was months in the making, driven by our own engineers’ need for a better way to work with agents.
Perplexity for Engineering lets engineers orchestrate frontier models from one workspace, in the Mac app or the Perplexity CLI, and put the right model on each task. With Connected Devices, a task can run on a laptop, a workstation, or a remote Linux or GPU server. Perplexity Teammates, our persistent agents, take on long-running work and keep going after the laptop closes.
Context independent of the model
Perplexity for Engineering makes it easy to switch between models from any frontier provider while staying in the same harness, the software that gives a model its tools, files, and instructions. Every task runs on the same harness, Code Mode. The context a coding agent needs including the back-and-forth with the agent, the knowledge of the code base, and the major product decisions lives in the harness.
An engineer can choose a different model for each task. Even within a single task, between two messages, an engineer can switch to a model from a different provider and the task keeps its history. Two models can also work as a pair, with one writing code and the other reviewing it.
When a new frontier model is released, an engineer can move to it in the same task and keep the context already built.
The right compute on demand
Perplexity for Engineering is designed to make it easy, fast, and secure to deploy the hardware a specific task needs.
Connected Devices link a laptop, a workstation, and remote Linux or GPU servers to the Mac app and the Perplexity CLI. Existing SSH configs can be imported, so machines an engineer already uses are ready to connect.
As engineers scale up their use of agents, multiple worktrees and many running copies of the development environment strain a single laptop. Some software also needs hardware a laptop doesn’t have, like a high-end GPU for a load test.
Perplexity for Engineering lets the engineer choose the machine for each task.
A unit test that needs only the checkout can run on a laptop. An integration test that uses a staging database with no public address can run only on a machine that can reach that database. GPU load tests can be run on an NVIDIA DGX, NVIDIA’s purpose-built AI hardware.
Engineers can keep an eye on many agents running on many devices at once. A task that started in the Mac app or the CLI can be tracked from the web, Slack, iOS, or Android, where an engineer can also review diffs. An engineer can close the laptop, head home, and check from a phone during a commute that the agents are on track.
Persistent agents for long-running work
With Teammates, engineers can give persistent agents standing assignments, and the agents can follow up on their own. A Teammate lives in the sidebar next to the engineer’s projects and history, and it keeps working on long-running tasks after the laptop closes.
Engineers hand off work to a Teammate in Perplexity or in Slack. Teammates check in and report on their work, and they don't take consequential actions without approval. A Teammate stays on its assignment and keeps a history of what it has done and when.
Shared Projects on the web and in Slack bring a team and multiple Teammates into one workspace with a live repository state.
Many engineering workflows are built around a single task, for a single period of time, which typically ends with a merged PR. Many engineers working with agents know the cost of returning to a three-month-old session to fix a new issue around that task. As agents take on more of the coding, they need to follow up on their own for the life of the product, well beyond a single session.
The highest score in the Coding Agent Index
On the Artificial Analysis Coding Agent Index, an independent benchmark of coding agents, Perplexity CLI ranks at the top at 60.2.
The index averages three benchmarks covering 322 tasks including software engineering changes to open-source repositories, work in the terminal, and questions about changes in codebases. It scores each agent as a model plus its harness.
Perplexity's score comes from a multi-model configuration in which Gemini 4 Carbon writes the code and Claude Opus 5.5 reviews it. In their providers' own tools, Gemini 4 Carbon scores 55 and Claude Opus 5.5 scores 58.
Comparable results at lower cost
An engineer can pick the model that suits the task, or change partway through, and get results comparable to that provider’s own tool, usually for less.
We ran Terminal-Bench 4.1, a benchmark of 66 command-line tasks, on frontier models from Anthropic, OpenAI, and Google. Each model ran in Computer and in its provider’s own harness (Claude Code, Codex, or Antigravity) at low, medium and high effort.
Computer’s pass rates landed within two percentage points of the native harness on every model. Computer achieves this at cost parity with Antigravity, 21% lower API cost than Codex, and 28% lower API cost than Claude Code.
Perplexity on Perplexity
Perplexity for Engineering comes from our habit of building something new when existing tools don’t meet our needs. Every component was developed by engineers and agents using those components.
Today, the vast majority of pull requests across Perplexity's repositories are authored, reviewed, and merged end-to-end with Perplexity Computer.
On CobbleDB, the storage system Perplexity uses to retrieve web pages at search time, two engineers worked with hundreds of coding agents to build the core infrastructure in two months. The engineers set the architecture and decided what went into production. The agents followed the work across code reviews, builds, and rollouts, catching configurations that would fail at runtime, preparing fixes and tests, and checking that each rollout met the team’s criteria. After the migration, median time to read a batch of pages fell from 31.4 ms to 5.6 ms.
For individual engineers and enterprise teams
Tools get adopted when they make people more effective in their work. With Perplexity for Engineering, an individual engineer with a laptop gets every frontier model through one Perplexity subscription and can pick the best one for each task. The work can run on hardware they already have, or on a GPU rented for the afternoon.
Perplexity for Engineering also scales for enterprise customers. Perplexity Enterprise is built with the identity, governance, sharing, and resource-management controls IT and security teams expect from day one. Engineering, analytics, and operations teams can share org-level skills under one model-agnostic budget.
Available today on Pro and Max plans
Perplexity for Engineering is available today in the Mac app and the Perplexity CLI (macOS and Linux) for all Pro and Max plans.
Engineers already using Claude Code or Codex can migrate their chats, skills, and remote MCP servers into Computer. Visit The emerging computer architecture of intelligence to learn more about the research behind Perplexity for Engineering.
Download Perplexity for Mac, install the CLI, and connect a development machine. To bring Perplexity to an engineering team, contact the enterprise team.
