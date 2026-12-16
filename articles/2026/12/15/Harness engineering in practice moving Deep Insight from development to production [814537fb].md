---
id: "814537fb560926b1"
title: "Harness engineering in practice: moving Deep Insight from development to production"
url: "https://aws.amazon.com/blogs/machine-learning/harness-engineering-in-practice-moving-deep-insight-from-development-to-production"
link: "https://aws.amazon.com/blogs/machine-learning/harness-engineering-in-practice-moving-deep-insight-from-development-to-production"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-15T16:34:45Z"
published_date: "2026-12-15"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Yoonseo Kim"]
language: "en"
summary: "Production AI agents need an execution environment that manages resources, preserves state, and limits access to data and tools. Designing that environment is part of harness engineering. This three-part series uses Deep Insight, a multi-agent system that turns uploaded CSV data and analysis questions into DOCX reports, to explore the engineering choices involved. \n Part 2 covered context…"
tags: ["Advanced (300)", "Amazon Bedrock AgentCore", "AWS Fargate", "Thought Leadership"]
orgs: ["Amazon", "Anthropic"]
topics: ["agents & coding", "models & research"]
content_source: "fulltext"
word_count: 2611
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Harness engineering in practice: moving Deep Insight from development to production

AWS Machine Learning Blog · Yoonseo Kim · 2026-12-15

Artificial Intelligence
Harness engineering in practice: moving Deep Insight from development to production
Production AI agents need an execution environment that manages resources, preserves state, and limits access to data and tools. Designing that environment is part of harness engineering. This three-part series uses Deep Insight, a multi-agent system that turns uploaded CSV data and analysis questions into DOCX reports, to explore the engineering choices involved.
Part 2 covered context engineering for agents working over extended sessions. This post explains how workload separation, external storage, and layered security can support those agents in production. It uses Deep Insight to illustrate the implementation of these principles and examines the behavior observed in one execution.
View the blog series
- Part 1: 5 production challenges in multi-agent systems and how Deep Insight solved them.
- Part 2: Four layers of context engineering for production AI agents: how Deep Insight applies them in working code.
- Part 3: Harness engineering in practice: moving Deep Insight from dev to production.
The gap between agent reasoning and production reliability
Between late 2024 and early 2026, AI agents moved past the proof of concept (PoC) stage and met the practical challenges of production. Gartner projects a third of enterprise software will incorporate agentic AI by 2028. During the same period, guidance such as Anthropic’s “Building Effective Agents” and interoperability standards like Model Context Protocol (MCP) and Agent-to-Agent (A2A) took shape. Alongside reasoning and orchestration, teams also need to address production infrastructure and operations.
Agents can produce different results across runs, maintain long sessions, and call external tools autonomously. These characteristics make their operating environment an engineering concern in its own right. Research includes empirical findings on how the surrounding harness affects system performance and security reports on prompt injection, alongside agent-specific Zero Trust and OWASP threat-model work.
Managed services such as Amazon Bedrock AgentCore provide infrastructure for running agents. Teams still need to decide how agent reasoning, tools, storage, and security controls fit together. This post focuses on that infrastructure aspect of harness engineering.
What harness engineering covers
An agent harness is the environment and set of controls within which an agent operates. Its scope extends beyond prompts and model behavior to include:
- The list of tools and scope of permissions granted to the agent.
- Management of the context scope fed into the agent.
- The execution environment for APIs/functions the agent can invoke.
- Logging and monitoring layers.
Harness engineering brings these components together so agents can carry out tasks over extended sessions. It connects prompt composition and tool definitions with execution environments, session management, authentication, and monitoring. How these components interact affects the system’s behavior and reliability.
Applying harness engineering to Deep Insight
The following example addresses two related design objectives:
- Agent behavior control: Guide agents toward correct results and make those results verifiable.
- Infrastructure design: Support reliable execution and control access to resources and data.
Context engineering in Part 2
Part 2 addressed agent behavior through context engineering. It covered note-taking, file-based externalization, skills, and prompt caching to manage context over long tasks, along with Validators and Trackers to check results and monitor progress.
Infrastructure design in Part 3
Moving an agent from local development to production introduces additional requirements around concurrency, state, and access control. These requirements raise several design questions:
- Where should we execute the code generated by the agent?
- If a tool runs long, is it efficient to run it on the same infrastructure as the agent?
- If the agent has gone the wrong way for 30 minutes, how do we intervene mid-stream?
- How do we keep a system handling sensitive data off the internet?
The following sections examine three principles that address these questions and show how Deep Insight applies them.
Running Deep Insight on Amazon Bedrock AgentCore
Deep Insight runs its agents on AgentCore runtime, a capability of Amazon Bedrock AgentCore. The runtime provides the foundation for the implementation examples that follow.
Amazon Bedrock AgentCore is a platform for building, connecting, and optimizing agents at scale, with any framework or model. Its AgentCore runtime component is a serverless execution environment that manages servers, scaling, session management, and authentication. Four capabilities are relevant to this implementation:
- microVM-based session isolation: Each user session gets an independent microVM that separates CPU, memory, and filesystem and resets when the session ends. This kernel-level boundary helps isolate customer data between sessions in a multi-tenant environment.
- Long-running session support (up to 8 hours per session): Deep Insight’s analysis tasks can run well over 30 minutes. AgentCore runtime maintains state mid-session across multiple invocations, fitting complex multi-turn workflows.
- Active CPU-based billing and auto scaling: AI agents spend 30–70 percent of their time in I/O wait. AgentCore runtime charges only for active CPU time, not I/O wait. It also scales automatically from zero when idle up to sudden spikes for reliable production availability.
- Private connectivity through virtual private cloud (VPC) mode: In this deployment, AgentCore runtime connects to resources in private subnets and accesses AWS services through VPC endpoints, including AWS PrivateLink interface endpoints. The section on layered security describes the VPC, security group, and AWS Identity and Access Management (IAM) role configuration.
The first design consideration is how the agent runtime connects to the environment that executes generated code.
Decision 1: Separating agent reasoning from code execution
The AWS Well-Architected Framework recommends loosely coupled dependencies to limit the impact of failures and allow components to scale according to their resource needs. For an agent system, separating generated-code execution from orchestration can help when the two workloads have different resource requirements or need different isolation boundaries.
Three considerations help determine whether separate execution environments are appropriate:
Isolation: Generated code may behave unexpectedly or consume resources needed by the agent. Session isolation protects the boundary between users. Separating code execution also limits its effect on the orchestration process within a session.
Resource requirements: Agent orchestration often waits for model and tool responses, while data analysis can require substantial CPU and memory. Separate environments allow each workload to use resources suited to its needs.
Scaling: Separate components can scale independently, so an increase in analysis demand does not require the same increase in agent runtime capacity.
Deep Insight applies this separation by keeping agent orchestration and code generation in AgentCore runtime and running the generated analysis code in AWS Fargate.
The Coder agent generates Python and invokes write_and_execute_tool. In the local self-hosted version, this tool saves the code as a .py file and executes it with subprocess.run():
The early self-hosted version ran on Amazon Elastic Compute Cloud (Amazon EC2) and handled single requests successfully. Under concurrent requests, however, only one succeeded while the others failed as agent reasoning and code execution competed for resources in the same runtime. This development experience illustrates the resource contention that the production design addresses.
Building a custom code interpreter with AWS Fargate
Deep Insight’s code execution environment had to meet four requirements:
For these requirements, Deep Insight uses Fargate with the ALB and session manager described in the following sections.
Fargate also gives control over the execution environment at build time. By packaging it with a Dockerfile, we can pin system libraries, language packs (for example, the Korean fonts matplotlib needs for chart labels), Python versions, and SQL drivers. Once the image is in Amazon Elastic Container Registry (Amazon ECR), every Fargate task starts with the identical environment and needs no per-session setup.
We packaged a Docker image with the pinned dependencies of write_and_execute_tool (such as pandas, numpy, matplotlib, and seaborn) and registered it in ECR. Fargate provisions identical tasks from it as traffic grows. The following Dockerfile excerpt shows how:
We also refresh the font cache with fc-cache and call matplotlib.font_manager once at build time, removing font-scan delays on the first chart after startup.
Executing code inside Fargate
In the Fargate deployment, generated code travels over HTTP through an Application Load Balancer (ALB) before the container saves and executes it. The code may contain special characters, multiline strings, Korean text, and quotes. To preserve that content during transport, write_and_execute_tool separates file writing from execution.
The first stage only writes the file. Piping raw code through the HTTP → ALB → bash path risks escaping conflicts at each layer, so the code is Base64-encoded into an ASCII-safe form and restored with base64.b64decode on the container before being saved.
The second stage executes the saved file in a subprocess. A BASH: prefix marks the execution path, and a timeout utility caps long runs.
Separating file writing from execution makes each stage easier to handle: Base64 encoding avoids shell-escaping conflicts while transferring the code, and the timeout limits how long the resulting process can run.
Connecting AgentCore runtime and Fargate through an ALB
An ALB (Application Load Balancer) sits between AgentCore runtime and Fargate. When the Coder agent invokes write_and_execute_tool, the generated code reaches one of the Fargate tasks as an HTTP request routed through the ALB.
The ALB does more than load balancing:
- Request distribution: When multiple users request analysis simultaneously, each request can be distributed to different Fargate tasks.
- Readiness checks: ALB target group health checks keep new Fargate tasks out of the routing pool until they pass the configured checks, reducing failures during container startup.
- Session continuity through sticky sessions: Sticky sessions route subsequent requests from the same analysis session to the same Fargate task. Data analysis involves executing code multiple times in sequence. Intermediate files or loaded DataFrames from previous executions must remain in the same container for the next step to continue.
Managing Fargate sessions
A custom module, GlobalFargateSessionManager (see global_fargate_coordinator.py in the GitHub repo), manages the full lifecycle of Fargate tasks from creation to termination.
Decision 2: Preserving intermediate results outside the runtime
Long-running agents need a way to retain information beyond their current context. In Effective context engineering for AI agents, Anthropic describes structured note-taking: agents persist notes outside the context window and retrieve them when needed. This provides a basis for the file-based note-taking approach introduced in Part 2.
Deep Insight stores these notes and other intermediate artifacts in Amazon Simple Storage Service (Amazon S3). S3 gives AgentCore runtime and Fargate a shared storage location that remains available after an individual process ends. The deployment accesses S3 through a VPC endpoint.
Deep Insight organizes objects under a separate prefix for each session:
A single session’s directory looks like this:
In this implementation, S3 serves three purposes:
Artifact storage: Fargate produces matplotlib charts, preprocessed CSV/Parquet files, and summary statistics. These artifacts are uploaded to S3 when the session completes.
External memory: The file-based note-taking approach from Part 2 stores intermediate results outside the agent’s context. Other agents can retrieve the details they need, such as the Reporter reading all_results.txt.
Human feedback: Deep Insight also uses S3 to return plan-review feedback to the running workflow. The client writes a feedback file and the agent polls for it, as shown in the following code. This polling mechanism is a separate implementation choice from the note-taking pattern.
Receiving human feedback during execution
Decision 3: Applying layered security controls
The AWS Well-Architected Security Pillar recommends least-privilege access and security controls at multiple layers. For agent systems, these principles apply to the runtime, tool execution environment, service connections, and stored data. The aim is to limit permitted actions and reduce the impact of a failure in any one control.
Deep Insight applies these principles with private subnets, VPC endpoints, security groups, and IAM roles. Together, these controls govern the path from uploaded CSV data through model inference and Fargate analysis to results stored in S3.
Private subnets and VPC endpoints
Deep Insight’s runtime connections, Fargate tasks, and internal ALB use private subnets with no route to an internet gateway. Configured VPC endpoints provide access to the AWS services used by the workflow.
The VPC endpoints configured by Deep Insight are:
Controlling communication with security groups
Deep Insight’s security groups allow the service-to-service connections required by the workflow:
Deploying AgentCore runtime in VPC mode
These controls address different parts of the access path: private subnets limit direct internet exposure, VPC endpoints provide private service connectivity, security groups restrict network traffic, and IAM roles limit permitted actions. Their effectiveness depends on the configuration and permissions at each layer.
Measuring agent and tool execution
Collect metrics that distinguish model activity, tool execution, failures, and cost. The AWS Well-Architected guidance on workload metrics recommends using measurements to understand behavior and guide improvements. Anthropic’s Writing effective tools for agents also recommends tracking runtime, tool calls, token consumption, and tool errors when evaluating tools.
Deep Insight records per-execution latency and per-agent token usage. In one traced 22.5-minute session, it analyzed 14 days of sales data containing 830 transactions. The Coder generated 9 charts across 14 scripts in the first 8 minutes, the Validator ran 7 verification steps in 2 minutes, and the Reporter compiled the final DOCX over 11 steps.
Across all 79 Fargate executions in that session, code execution totaled 19.8 seconds. LLM reasoning time was 61 times the code execution time. This ratio describes where time was spent in one run. It is not a before-and-after speedup or a benchmark comparing architectures.
Returning execution feedback to the agent
Agents need tool results to assess progress and decide what to do next. Anthropic’s Building effective agents describes using feedback from the environment, including tool calls and code execution, during this process. Deep Insight’s execution tool returns failure messages and stderr to the agent rather than discarding them. In the traced session, the agent rewrote two failed scripts and continued the analysis.
The same session also provides a basis for estimating the cost of model calls and supporting infrastructure.
Estimated session cost
The estimated cost per session based on public pricing is shown in this table (April 2026, us-west-2):
Development and production implementations
Development and production environments serve different needs. Local execution makes it easier to test and debug a workflow, while production requires controls for concurrency, persistent state, access, and scaling.
Deep Insight maintains two versions for these purposes. The managed version implements the workload separation, external storage, and layered security described in the preceding sections:
Conclusion
Harness engineering connects agent behavior with the environment in which it runs. Part 2 examined how agents manage context and check results. This post applied workload separation, external storage, and layered security to a production deployment, using Deep Insight as an implementation example.
When applying these principles to another agent system, consider the following:
- Separate workloads when their resource or isolation requirements differ. Deep Insight keeps orchestration in AgentCore runtime and executes generated analysis code in Fargate, allowing those components to be managed independently.
- Plan how state and requests move between components. Deep Insight uses ALB health checks and sticky sessions to support request routing and session continuity, while S3 stores notes and artifacts outside the runtime.
- Return execution feedback so the agent can assess its next step. Deep Insight passes errors and stderr back to the agent. In the traced session, that feedback supported recovery from two failed scripts.
- Use measurements to guide changes and state the scope of the evidence. Separate latency and token records showed how time and cost were distributed in one Deep Insight session. Further runs are needed to establish typical behavior across workloads.
- Apply layered access controls and define responsibilities around managed services. Deep Insight combines private connectivity, security groups, and IAM permissions with application logic for session coordination, failure feedback, and monitoring.
Deep Insight is open source. Check out the code and extend it for your domain.
- GitHub
- Workshop: Deep Insight Workshop
