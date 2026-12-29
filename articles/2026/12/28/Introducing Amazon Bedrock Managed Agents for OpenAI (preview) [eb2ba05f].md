---
id: "eb2ba05f71bcec22"
title: "Introducing Amazon Bedrock Managed Agents for OpenAI (preview)"
url: "https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview"
link: "https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-28T17:08:11Z"
published_date: "2026-12-28"
collected_at: "2026-12-29T13:03:43Z"
authors: ["Fahad Ahmed"]
language: "en"
summary: "With Amazon Bedrock Managed Agents for OpenAI (BMA), you can build and run stateful, long-running agents with OpenAI models. Inference and session state stay on Amazon Bedrock, tool execution stays on compute you control, and your existing identity and permissions apply. \n Building an agent usually means writing and running the agent loop, establishing a safe place for it to run code, and…"
tags: ["Amazon Bedrock", "Intermediate (200)", "Technical How-to"]
orgs: ["Amazon", "OpenAI"]
topics: ["agents & coding", "models & research", "chips & infrastructure"]
content_source: "fulltext"
word_count: 2577
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Introducing Amazon Bedrock Managed Agents for OpenAI (preview)

AWS Machine Learning Blog · Fahad Ahmed · 2026-12-28

Artificial Intelligence
Introducing Amazon Bedrock Managed Agents for OpenAI (preview)
With Amazon Bedrock Managed Agents for OpenAI (BMA), you can build and run stateful, long-running agents with OpenAI models. Inference and session state stay on Amazon Bedrock, tool execution stays on compute you control, and your existing identity and permissions apply.
Building an agent usually means writing and running the agent loop, establishing a safe place for it to run code, and maintaining storage for its sessions. BMA provides that loop as a managed offering, running OpenAI’s Codex harness on Amazon Bedrock.
In this post, we explain what an agent is and show how BMA works through one representative example: an invoice that initially arrives 15% over its approved purchase order. An agent checks it, then checks it again in the same session when the supplier later corrects it. Then, we walk you through starting your first agent and session.
What an agent is, and why run it managed
A model answers a single question. An agent works through a task: it asks the model for the next step, takes that step with a tool, reads the result, and repeats until the task is done. Around that loop are the parts that make an agent yours:
- Instructions that describe the job.
- Skills: reusable instructions the agent loads when a task needs them.
- Tools exposed by Model Context Protocol (MCP) servers.
- The execution environment where the agent runs commands.
- The AWS Identity and Access Management (IAM) roles that limit what it can reach.
With BMA, you create an agent with these, such as an invoice checker. Each invoice gets its own session, the ongoing conversation, and each message you send, such as “Should we pay this?”, starts a turn.
Figure 1 shows these parts and which of them BMA runs for you.
Building the loop yourself takes more than a prompt. You need to write and host the loop, store sessions, trim context as history grows, run tools safely, recover from interruptions, and wire in authentication and audit. Teams end up rebuilding the same plumbing for every agent, and it gets harder in production, where agents run continuously for hours and touch real systems.
With BMA, the agent loop is managed and run by AWS. You can then focus on what makes the agent yours and helps you achieve your business objectives: instructions, tools, the environment, and its limits.
When to use BMA
BMA is a good fit for agent work that takes many steps. Use it when you want AWS to run the harness and you want to keep control of your tools and data.
- Long-running, multi-step tasks. Agents that make many tool calls over minutes or hours, such as investigating a codebase, processing documents, or reviewing contracts. Sessions are durable, so an agent can pick up where it stopped, even days later.
- AWS identity, data, and audit. Inference and session state stay on Amazon Bedrock, and commands run in an environment you control, next to your files. Requests are authorized with IAM and signed with AWS Signature Version 4 (SigV4) instead of an API key, and you can record them in AWS CloudTrail.
- A familiar API. The API follows OpenAI’s Agents API, so teams that already build with OpenAI can bring their existing patterns.
What BMA manages for you
BMA runs the Codex harness, the agent loop behind OpenAI’s Codex products, as a managed capability on Amazon Bedrock. The harness is the software around the model that turns a request into finished work, and it’s tailored to how OpenAI models reason, manage context, and use tools. With BMA, you choose the model and provide the instructions and tools. BMA runs the rest, so you don’t build or operate your own orchestration or session stores.
How it works
BMA runs the agent loop, calls the model, and stores the conversation. When the agent needs to run commands or use local tools, it uses an execution environment that you provide. A small process called the exec server (codex exec-server) connects your environment to BMA using an outbound connection, so it does not need inbound ports. The agent can also call remote MCP tools through Amazon Bedrock AgentCore gateway, with or without an execution environment.
A turn runs like this:
- Your application signs a request to the regional Amazon Bedrock endpoint (bedrock.<region>.amazonaws.com/openai/v1) to create a session or submit a message.
- BMA assumes the session role and calls the OpenAI model on Amazon Bedrock.
- When the model asks to run a command or a local tool, BMA sends it to the exec server in your execution environment. Remote MCP tools go through AgentCore gateway instead and don’t need an execution environment.
- The command or tool runs and returns its output. BMA feeds it back to the model and repeats until the turn ends.
- Your application streams events as the turn runs, then reads the durable items.
The session and your workspace files have separate lifecycles.
Key concepts
The following table defines the terms used in the rest of this post.
Choosing an execution environment
An execution environment is optional. The following table compares the three options and when to use each.
All three use the same session API. You choose one in the session’s environment block: environment={"type": "none"}, "self_hosted", or "aws_bedrock_agentcore".
How sessions work and what your agents can use in them
Sessions. Send a new message hours or days later and the agent continues where it stopped. Several clients can work in the same session. A new session starts fresh. Context doesn’t carry over between sessions.
Evidence. Each turn leaves items, the session’s durable record of what happened. A command execution item records the command, its exit code, and its output, and every item carries the turn_id of the turn that produced it. Events show the same work live while the turn runs. Items let you check it afterwards against real output.
Skills. Put skill folders under a path listed in environment.capability_directories. Skills need an execution environment.
MCP tools. Run local MCP servers over standard input and output (STDIO) in the execution environment and expose only the tools listed in allowed_tools. Remote MCP tools through AgentCore gateway work with or without an execution environment.
Example: An invoice-checking agent
A supplier invoices $18,400 for 400 monitor arms. The purchase order agreed on 400 units at $40 each, or $16,000 in total, so the invoice is $2,400 (15%) over. The agent assists the finance team by checking the invoice against the purchase order and the delivery, and flagging discrepancies. When it finds one, it places a hold so that the invoice waits for review. It can’t pay. A person reviews the finding and decides whether to pay. One session handles the invoice from arrival to payment.
Figure 3 shows the components in this example and how an invoice flows through them, from the finance system to the agent and back.
The following table describes what each component adds to the agent.
Turn 1: “Should we pay this $18,400 invoice?”
Your app sends one message. BMA runs the rest of the turn on its own: it reasons with the model, calls tools, runs code in your environment, and returns one response. Here the agent compares the invoice with the order and the delivery, finds the $2,400 overcharge, and calls hold_payment. Figure 4 shows the items it records.
Turn 2, same session: “They sent a new one for $16,000. OK now?”
- Your app makes the corrected invoice available to the agent, for example in the workspace, then sends only the new message. The agent already knows the $2,400 overcharge from turn 1.
- It checks the corrected invoice: 400 at $40, matching the order.
- It calls clear_hold. A person makes the payment. Your app exports the items the finance team must keep, then deletes the session.
Each row in Figure 4 is a durable item you can list after the turn, including every command’s exit code and every tool result. From those items, the finance team can see exactly why a payment was held, while the session exists or from the record your app exported.
This example shows the basic pattern behind BMA. The same pattern fits similar applications, such as claims processing, access reviews, and contract checks. Many other use cases can also benefit from BMA.
Getting started
To get started, create a session with no execution environment. Because it needs no container build and no host, you can learn the API and add compute later.
You can also follow the GitHub repo for step-by-step instructions and various examples.
Prerequisites
Before you run the example, make sure that you have the following:
- An AWS account in a Region where BMA is available (see Supported Regions and pricing).
- Access to a BMA-supported OpenAI model in that Region. BMA takes the model’s inference profile ID, such as global.openai.gpt-5.6-luna, not a foundation model ID such as openai.gpt-5.6-luna. The prefix depends on the Region. The documentation lists the IDs to use.
- Two IAM identities. Your code calls the BMA API with credentials from an IAM role session. IAM users and the root user are refused. BMA itself assumes a session role, tagged ManagedAgentsExecutionRole=enabled, whose ARN you pass as role_arn. Set up permissions and prerequisites shows how to create both.
- Python 3.12 or later, the AWS Command Line Interface (AWS CLI) version 2, and the openai[bedrock] and boto3 packages.
The API at a glance
Create an agent once, then every session moves through four stages. All paths are on https://bedrock.<region>.amazonaws.com.
Starting your first session
The following example walks through the four stages with the OpenAI Python SDK. It creates an agent, creates a session with its first message, waits for that turn, then sends a follow-up that depends on it. It reads the items and cleans up at the end. For the follow-up, it opens the event stream before sending, so no events are missed. With no execution environment, it tests session state, not tools. Before you run it, set BMA_ROLE_ARN to your session role’s ARN, and optionally set AWS_REGION.
First, install the OpenAI Python SDK with the Amazon Bedrock provider:
Then run the following script:
Each turn prints one JSON event whose response text is OK for the first turn and 14 for the second, which shows the session kept the number between turns. The script then prints the type of each item from both turns and deletes the session and the agent when it finishes. In your own application, keep the agent and start more sessions from its ID.
Giving the agent compute
To let the agent run commands and work with files, change only the environment argument. In the preceding code, replace environment={"type": "none"} with this value, which runs the agent on AgentCore runtime:
The Runtime must contain the exec server (codex exec-server). To build one, see Get started with Amazon Bedrock Managed Agents on AgentCore runtime. The session role also needs bedrock-agentcore:InvokeAgentRuntime and bedrock-agentcore:StopRuntimeSession on that Runtime.
For a self-hosted environment, start codex exec-server on your host with the environment ID returned when you create the session.
How BMA works with your environment
In both compute-backed options, BMA runs the agent loop and the exec server connects out to the BMA endpoint, never the other way. What changes is who starts the exec server, and when. Figures 5 and 6 show a turn with each option.
Security and governance
BMA uses the same AWS controls as the rest of your workloads. The following sections cover who can do what, how to handle untrusted input, what BMA stores, and how you audit it.
Identity and authorization
BMA uses IAM end to end. Three identities keep duties apart, each with its own least-privilege permissions:
The caller is your application. It creates agents and sessions and sends messages, signing each request with SigV4 from an IAM role session. IAM users and the root user are refused. It also needs permission to pass the session role to the BMA.
The session role is the role BMA assumes to do the agent’s work: calling the model and, with AgentCore runtime, starting the Runtime. BMA only assumes a role tagged ManagedAgentsExecutionRole=enabled, and you can limit it to the models the agent should use.
The execution environment identity is what commands and local tools run as: the AgentCore runtime execution role, or the host’s IAM role and an operating system user when self-hosted.
The agent’s commands and local tools, including local MCP servers, can reach whatever the execution environment identity can reach. Remote tools reached through AgentCore gateway don’t run in the execution environment, so authorize them in the gateway and in the tools behind it. Give the execution environment a dedicated workspace and only the files, credentials, network destinations, and tools the task needs. Keep deployment credentials out of the runtime.
For the policies, trust relationships, and condition keys, see Set up permissions and prerequisites.
Agents often act on input you don’t control, such as documents, web content, or the invoices in our example, so plan for this before production. Treat that content and every tool result as untrusted, because it can carry instructions meant to redirect the agent (prompt injection). Keep a person in the loop for actions with external effects. Consider whether your use case also needs content filtering, sensitive-information protection, or grounding checks, such as those that Amazon Bedrock Guardrails provides. Test the agent on realistic and adversarial inputs.
Data
BMA keeps what it needs to run a session: its conversation items and events. They’re stored in Amazon Bedrock in the session’s Region until you delete the session. By default, BMA encrypts this stored content at rest with an AWS owned key. Optionally, you can encrypt it with a customer managed AWS Key Management Service (AWS KMS) key in your account.
Monitoring
AWS CloudTrail records calls to the BMA API as Amazon Bedrock events, with the IAM action as the event name, such as CreateOpenAISession. Management events are logged automatically. Sending events, and reading a session’s items, events, and subagents, are data events. To log data events, add an advanced event selector for the AWS::Bedrock::OpenAISession resource type. CloudTrail data event charges apply.
For more details, follow Security and IAM in the documentation.
Supported Regions and pricing
The preview is available in select AWS Regions. For the full list, see Supported Regions and Endpoints.
There is no separate charge to use BMA in preview. You pay for the OpenAI model inference and for the AWS resources your agents use at their standard rates. See Amazon Bedrock pricing and Amazon Bedrock AgentCore pricing.
Conclusion
With Amazon Bedrock Managed Agents for OpenAI, you can focus on what makes your agent yours. You decide what an agent does and what tools it can reach, instead of building and maintaining the agent loop. BMA runs the Codex harness that does the work, keeps each session’s history across turns, orchestrates subagents, and records every step as items you can inspect. Inference and session state stay on Amazon Bedrock, and tools run on compute you control.
We built BMA based on what customers told us about running agents in production, and we continue to develop it with your feedback. Try it and share your feedback on AWS re:Post or through your AWS account team.
To continue building, and for more details, see the Amazon Bedrock Managed Agents for OpenAI documentation and the sample repository.
