---
id: "2b3ff94d57d2d714"
title: "Optimize biomedical database agents on AgentCore with reinforcement learning"
url: "https://aws.amazon.com/blogs/machine-learning/optimize-biomedical-database-agents-on-agentcore-with-reinforcement-learning"
link: "https://aws.amazon.com/blogs/machine-learning/optimize-biomedical-database-agents-on-agentcore-with-reinforcement-learning"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-07T16:15:32Z"
published_date: "2026-12-07"
collected_at: "2026-12-08T13:03:58Z"
authors: ["Bryan Lu"]
language: "en"
summary: "A biomedical research question can require a sequence of database queries to identify a phenotype, locate a study, and inspect candidate genes or variants. Many of these tasks share database schemas, query patterns, and evidence requirements. These recurring database tasks offer an opportunity to train a smaller model for a well-defined workflow. After it’s trained, the specialized model can…"
tags: ["Advanced (300)", "Amazon Bedrock AgentCore", "Technical How-to"]
orgs: ["Amazon", "OpenAI"]
topics: ["models & research", "agents & coding", "jobs & society", "chips & infrastructure"]
content_source: "fulltext"
word_count: 1859
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Optimize biomedical database agents on AgentCore with reinforcement learning

AWS Machine Learning Blog · Bryan Lu · 2026-12-07

Artificial Intelligence
Optimize biomedical database agents on AgentCore with reinforcement learning
A biomedical research question can require a sequence of database queries to identify a phenotype, locate a study, and inspect candidate genes or variants. Many of these tasks share database schemas, query patterns, and evidence requirements. These recurring database tasks offer an opportunity to train a smaller model for a well-defined workflow. After it’s trained, the specialized model can handle requests that would otherwise require frontier-model inference, allowing the frontier model to focus on broader research planning, analysis, and scientific synthesis.
We explored this pattern with two biomedical database agents on tasks from Biomni. Amazon Bedrock AgentCore is a platform to build, connect, and optimize agents at scale, with any framework or model. Using the AgentCore RL Toolkit (ART) and AgentCore runtime, a capability of Amazon Bedrock AgentCore, we trained two database agents built with Strands and powered by Qwen3.6-27B. One agent queries Open Targets and the other queries GWAS Catalog. We exposed the trained agents as Model Context Protocol (MCP) tools so teams can plug them into their existing agents. The main agent submits a complete database task in natural language and receives an answer with supporting evidence. Each database agent handles query construction, follow-up retrieval, and stopping.
Across 138 evaluation questions, reinforcement learning (RL) improved the database agents’ accuracy from 47.8 percent to 73.2 percent. In a separate integration comparison, Codex with GPT Astra achieved 73.9 percent accuracy using the trained agents through MCP, compared with 71.7 percent using raw database tools directly. Delegating database tasks to the trained agents also reduced Astra token usage by 75 percent.
In this post, we show how we trained two specialized biomedical database agents with reinforcement learning and made them available to any agent as MCP tools. The implementation is available in ART’s Strands biomedical database agent example. It includes the agent code, database integrations, training recipe, and MCP deployment guide.
A database task inside a broader research workflow
Biomedical research often involves a series of connected tasks, from investigating disease biology to assessing genetic support and clinical relevance. Phylo’s Target Atlas, for example, assembles genetics, expression, clinical activity, and other evidence into target–disease profiles.
A recurring task in this kind of research is to retrieve genetic associations and use them to prioritize candidate genes or variants. We explore this task with two trained database agents: one queries Open Targets through GraphQL, and the other queries GWAS Catalog through SQL.
Table 1. Database agents, interfaces, and evaluated tasks.
Each request supplies the question, candidates, relevant context, and output requirements. The agent uses the database schema to construct queries, inspects the results, and decides whether to refine the query, retrieve more evidence, or finish. Its responsibilities include identifier grounding, query execution, error recovery, and stopping.
To train and evaluate these agents, we adapted tasks from the open source Biomni Eval1 benchmark, auditing and clarifying the source questions while preserving their original reference answers. For example, we added variant identifiers to ambiguous GWAS questions and specified when Open Targets gene tasks should prioritize clinical and known-drug evidence over genetic evidence.
To provide stable infrastructure for training and evaluation, we host a fixed Open Targets release on Amazon Elastic Compute Cloud (Amazon EC2) and use DuckDB to query a versioned GWAS Catalog snapshot stored in Amazon Simple Storage Service (Amazon S3). Fixed versions prevent database updates from changing the available evidence while reference answers remain unchanged. Hosting these resources ourselves also avoids public API rate limits during parallel rollouts, keeping throttling failures from interfering with training rewards and evaluation results.
Training the agent with AgentCore and ART
Both models start from Qwen3.6-27B and use reinforcement learning with Group Relative Policy Optimization (GRPO) and Low-Rank Adaptation (LoRA) adapters. The outcome reward is 1 when the completed answer matches a supplied reference answer and 0 otherwise.
Open Targets training combines 497 gene tasks and 148 variant tasks. We upsample the variant tasks to balance the two families across 994 training rows. GWAS training uses 370 tasks.
To execute these training runs, we implement each database agent with Strands and run it in an isolated AgentCore runtime session. Each rollout executes a complete database task, including the agent loop and tool calls. Model sampling and optimization run on the training infrastructure. This separation lets us scale concurrent database rollouts while keeping agent dependencies and database access separate from the GPU training environment.
To connect these two environments, ART’s rollout gateway routes the agent’s standard model API calls to the training backend. It captures the original token IDs and other training metadata without invasive changes to the agent harness, and provides a common interface to multiple training backends.
For a Strands agent using an OpenAI-compatible Chat Completions interface, these are the only harness-side changes needed to connect to ART’s rollout gateway:
The agent keeps its existing prompts, tools, and execution loop. As it runs, the gateway records sampled token IDs, log probabilities, and loss masks across model calls. The trainer combines these trajectories with the reward returned by the agent application.
Through this common interface, ART supports verl, slime, and SkyRL-tx for training on GPU clusters, and Amazon SageMaker Training Sessions for serverless GPU training through an API. For a fully managed training workflow without a separate CPU host, teams can use Amazon SageMaker AI multi-turn reinforcement learning (MTRL).
For the results in this post, both models used ART’s verl integration on an Amazon SageMaker HyperPod cluster. After training, we deploy the same Strands agent with the trained model hosted on Amazon SageMaker, reusing its database tools and task workflow.
What changed after RL
We evaluated the original and trained models on the same 138 questions. RL improved accuracy by 25.4 percentage points: 17.4 points from correctly answering questions that previously hit context or turn limits, and 8.0 points from better answer selection on tasks that already completed.
Table 2. Accuracy before and after RL. Accuracy measures exact agreement with the reference answers.
The following paired replays highlight two examples of improved retrieval behavior after RL.
GWAS Catalog: Gathering more evidence before selecting a gene
The trained agent gathers and compares a broader set of association evidence and variant annotations before selecting a candidate gene. Across the GWAS evaluation set, accuracy increased from 52.0 percent to 72.0 percent, with 160 percent more combined prefill and output tokens. In the Moyamoya replay, the original agent selects ENDOV based on positional annotations and variant p-values. After RL, the agent searches across disease-specific studies and retrieves a study record identifying RNF213 as a Moyamoya disease gene, changing its answer to RNF213.
Open Targets: Keeping retrieval focused
The trained agent retrieves more compact evidence targeted to the requested phenotype and candidates, reducing the number of queries and the volume of intermediate results. Across the Open Targets evaluation sets, combined prefill and output tokens decreased by 37.1 percent for gene selection and 12.0 percent for variant prioritization. In the D-dimer replay, the original agent’s broad, nested query is rejected as too expensive, leading to additional retrieval steps. After RL, the agent retrieves compact study-level evidence and checks the candidates in a single batch. Both return rs6687813, but the trained agent uses fewer tokens and reduces GraphQL calls from 10 to 3.
Across all 138 questions, RL improved accuracy by 25.4 percentage points.
Exposing the trained agents through MCP
Deploying the trained agents through an MCP service makes their capabilities available to any MCP-compatible agent harness. Teams can plug these database tools into an existing workflow while keeping their choice of agent framework and underlying model. These tools can also be made available through AgentCore Gateway, a capability of Amazon Bedrock AgentCore. For a related example, see Build a biomedical research agent with Biomni tools and Amazon Bedrock AgentCore Gateway.
The service exposes two tools:
Each accepts a self-contained natural-language request and returns three fields: status, answer, and decision_summary. The decision summary provides supporting evidence and record identifiers.
The main agent owns the conversation and overall workflow. The database subagent owns the internal retrieval loop. Detailed queries and intermediate results stay inside that invocation, while the main agent receives the structured result it needs to continue.
For our integration evaluation, we use Codex with GPT Astra through Amazon Bedrock. Codex delegates complete database tasks to the trained agents through their MCP service on AgentCore runtime, then uses the returned answers and supporting evidence to respond to the user.
Performance and token usage
We compared three configurations on the same 138 questions: Astra with raw database tools, the trained database agents called directly through MCP, and Astra using the database-agent MCP tools. Each configuration ran twice. The database-agent configurations used SGLang serving with multi-token prediction enabled, and the same trained checkpoints.
Table 3. Mean results over two runs per configuration. Tokens shown as prefill/output, averaged per question. Failed tasks remain in the accuracy, token, and latency aggregates.
Delegating database tasks reduced Astra’s combined prefill and output tokens by 74.8 percent, from 23,466 to 5,917 per question. The main model receives the task and compact result, while the specialized models handle the database queries and intermediate results.
The integrated system achieved 73.9 percent accuracy versus 71.7 percent for the raw-tools baseline. Mean task latency fell from 35.0 to 28.8 seconds, an approximately 18 percent reduction. Standalone database-agent execution averaged 20.1 seconds. Adding the main agent supplies the surrounding conversation and explanation.
Across Astra and Qwen combined, total prefill and output tokens fell from 23,466 to 20,236 per question, a 13.8 percent reduction. The trained models handled most of the inference work, reducing demand on Astra while improving overall accuracy. In future work, we will explore ways to help the trained models complete database tasks with even fewer tokens.
Looking ahead with Phylo
        “At Phylo, we’re excited about the potential of post-training to customize open-weight models for biomedical research. This work from AWS shows how agentic reinforcement learning can improve these models’ ability to retrieve and use biomedical evidence. Looking ahead, we see post-training as a promising way to empower researchers with AI agents tailored to their needs and workflows, helping them tackle increasingly complex questions in biology and medicine.”
— Kexin Huang, CEO and co-founder, Phylo
Conclusion
This example shows how agentic reinforcement learning can specialize open-weight models for biomedical database tasks. Training on complete tool-use trajectories with outcome-based rewards improved the agents’ ability to retrieve evidence and complete tasks. With MCP, you can integrate the trained agents into existing agent harnesses. In our integration evaluation, delegating database work improved accuracy while reducing total token usage.
To get started with agentic RL using AgentCore, explore the biomedical database agent example to see how multi-turn rollouts and outcome-based rewards come together to train a specialized agent. Explore other ART examples and the setup guides to find a starting point for training and customizing agents for your own tasks.
If you already have production traces, look for recurring tasks that account for substantial effort and have outcomes you can evaluate. Use those tasks as a starting point to build training examples, define outcome-based rewards, and train agents that specialize in the recurring work within your workflows.
