---
id: "a74ccdaf548395bb"
title: "5 Open-Source Tools to Debug and Monitor AI Agents"
url: "https://kdnuggets.com/5-open-source-tools-to-debug-and-monitor-ai-agents"
link: "https://kdnuggets.com/5-open-source-tools-to-debug-and-monitor-ai-agents"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-28T13:00:00Z"
published_date: "2026-12-28"
collected_at: "2026-12-28T13:04:42Z"
authors: ["Shittu Olumide"]
language: "en"
summary: "Compare Langfuse, Opik, OpenLLMetry, MLflow Tracing and Laminar for tracing, evaluating and self-hosting AI agents, with the same example agent instrumented in each so you can pick the right one for your stack."
tags: []
orgs: ["OpenAI"]
topics: ["agents & coding", "models & research", "chips & infrastructure", "search & media"]
content_source: "fulltext"
word_count: 3018
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# 5 Open-Source Tools to Debug and Monitor AI Agents

KDnuggets · Shittu Olumide · 2026-12-28

5 Open-Source Tools to Debug and Monitor AI Agents
Compare Langfuse, Opik, OpenLLMetry, MLflow Tracing and Laminar for tracing, evaluating and self-hosting AI agents, with the same example agent instrumented in each so you can pick the right one for your stack.
AI agents are hard to debug. One request can turn into a dozen model calls, a handful of tool calls and a few retries, and when the final answer comes out wrong, a stack trace won't tell you which step went off the rails. You need to see the whole run. These five open-source tools let you do exactly that:
- Langfuse: the all-rounder, with tracing, prompt management and evaluations in one place
- Opik: tracing from Comet, with especially strong evaluation and testing tools
- OpenLLMetry: OpenTelemetry instrumentation that sends agent traces to the monitoring tools you already use
- MLflow Tracing: agent tracing built into the most widely used open-source machine learning platform
- Laminar: built for agents from day one, with session recordings for browser agents
Here's how they compare at a glance:
What to Look for in an Agent Debugging Tool
All five tools cover the basics, but it helps to know what "the basics" are before you compare them:
- Nested traces: One agent run should show up as a tree: the overall task at the top, with every model call and tool call nested underneath. That tree is how you spot the step where things went wrong.
- Cost and latency per step: Agents can burn tokens fast. You want to see which call was slow or expensive, not just the total.
- Evaluations: Once you change a prompt or swap a model, you need a way to tell if the agent got better or worse, instead of eyeballing a few runs.
- Self-hosting: Traces contain your prompts and your users' data. Being able to run the tool on your own servers keeps all of that in-house.
To keep the comparison fair, every code example below traces the same tiny agent. It looks up some context with a tool, then asks a model to answer. Here it is without any tracing:
from openai import OpenAI
client = OpenAI()
def search_docs(query: str) -> str:
    """A stand-in tool. In a real agent, this would call a search API."""
    return "Refunds are accepted within 30 days of purchase."
def answer(question: str) -> str:
    context = search_docs(question)
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": f"Answer using this context: {context}"},
            {"role": "user", "content": question},
        ],
    )
    return response.choices[0].message.content
print(answer("Can I get a refund after three weeks?"))
It uses the OpenAI Python SDK, which every tool here supports out of the box. The same SDK also works with local models through Ollama's OpenAI-compatible API, so you can follow along without paying for API calls.
1. Langfuse
Langfuse is the most complete open-source platform on this list. It started as a large language model (LLM) tracing tool and has grown into a full workbench for agents, with tracing, prompt management, evaluations and datasets in one UI. If you only want to adopt one tool, this is the safest bet.
Key features for agents:
- Typed observations: You can mark each step as an agent, a tool, a retriever or a model call, so traces read like your agent's actual structure
- Sessions group multi-turn conversations, so you can replay a whole chat with a user, not just one request
- Cost and token tracking for each model call, rolled up per trace, user and session
- Prompt management and evals: Version your prompts, run LLM-as-a-judge scores on live traffic, and test changes against saved datasets
- Wide integrations, including OpenAI, LangChain, LlamaIndex, the OpenAI Agents SDK and anything that speaks OpenTelemetry
To get started, install the SDK:
pip install langfuse openai
Create a project in Langfuse Cloud or your self-hosted instance, then set your keys as environment variables:
export LANGFUSE_PUBLIC_KEY="pk-lf-..."
export LANGFUSE_SECRET_KEY="sk-lf-..."
export LANGFUSE_BASE_URL="https://cloud.langfuse.com"  # or http://localhost:3000 if self-hosted
Now add tracing to the example agent. It takes two imports and two decorators:
from langfuse import get_client, observe
from langfuse.openai import OpenAI  # Drop-in replacement that traces every call
client = OpenAI()
@observe(as_type="tool")
def search_docs(query: str) -> str:
    """A stand-in tool. In a real agent, this would call a search API."""
    return "Refunds are accepted within 30 days of purchase."
@observe(as_type="agent")
def answer(question: str) -> str:
    context = search_docs(question)
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": f"Answer using this context: {context}"},
            {"role": "user", "content": question},
        ],
    )
    return response.choices[0].message.content
print(answer("Can I get a refund after three weeks?"))
get_client().flush()  # Send any buffered traces before a short script exits
The @observe decorator turns each function into a step in the trace, and as_type tells Langfuse what kind of step it is. Importing OpenAI from langfuse.openai instead of openai logs every model call with its prompt, response, model name and token counts. Langfuse sends traces in the background, so the flush() call matters for short scripts; in a long-running server you can leave it out.
In the Langfuse UI, you'll see one trace called answer (an agent) with two children: search_docs (a tool) and an OpenAI-generation with its token usage and cost.
Self-hosting and license: Langfuse's core is MIT-licensed, and a few enterprise features are licensed separately. You can run the whole platform locally with Docker Compose:
git clone https://github.com/langfuse/langfuse.git
cd langfuse
docker compose up
That starts the UI at http://localhost:3000, along with the databases it needs. The self-hosting docs cover production setups on Kubernetes and the major clouds.
Best for: teams that want tracing, prompts and evals in one place, without stitching tools together.
Links: GitHub - Docs - Self-hosting
2. Opik
Opik comes from Comet, the company behind a popular machine learning experiment tracker. It covers tracing well, but where it really stands out is evaluation: it ships with a large library of ready-made metrics and treats "is my agent getting better?" as a first-class question.
Key features for agents:
- Tracing with typed spans, so tool calls, model calls and your own steps show up clearly in each trace.
- Built-in evaluation metrics, including hallucination checks, answer relevance, context precision and agent-specific judges like AgentToolCorrectnessJudge and AgentTaskCompletionJudge.
- Testing in pytest. The @llm_unit decorator turns your agent tests into tracked experiments, so your continuous integration pipeline can catch a regression before it ships.
- Prompt and agent optimization through the separate opik-optimizer package, which searches for better prompts against your own dataset.
To get started, install the SDK:
pip install opik openai
Then point it at Comet's hosted Opik or your local instance. The command-line interface walks you through it:
opik configure            # for Comet's hosted version
opik configure --use_local  # for a self-hosted instance on localhost
Here's the example agent with Opik tracing:
import opik
from openai import OpenAI
from opik import track
from opik.integrations.openai import track_openai
client = track_openai(OpenAI())  # Logs every OpenAI call as an "llm" span
@track(type="tool")
def search_docs(query: str) -> str:
    """A stand-in tool. In a real agent, this would call a search API."""
    return "Refunds are accepted within 30 days of purchase."
@track
def answer(question: str) -> str:
    context = search_docs(question)
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": f"Answer using this context: {context}"},
            {"role": "user", "content": question},
        ],
    )
    return response.choices[0].message.content
print(answer("Can I get a refund after three weeks?"))
opik.flush_tracker()  # Send any buffered traces before a short script exits
The pattern is close to Langfuse's. track_openai() wraps your existing client rather than replacing the import, and @track marks each step, with type="tool" for tools. The outermost tracked function, answer, becomes the trace, and everything it calls nests underneath. Set OPIK_PROJECT_NAME to keep each agent's traces in its own project.
One thing worth knowing: by default, the SDK reports anonymous usage stats and errors to Comet. Set OPIK_ANALYTICS_ENABLE=false and OPIK_SENTRY_ENABLE=false if you want it fully quiet.
Self-hosting and license: Opik is Apache 2.0. To run it locally, clone the repo and use its start script:
git clone https://github.com/comet-ml/opik.git
cd opik
./opik.sh
The UI opens at http://localhost:5173. The self-hosting guide also covers Kubernetes.
Best for: teams that want to test and score their agents seriously, not just look at traces.
Links: GitHub - Docs - Evaluation metrics
3. OpenLLMetry
OpenLLMetry, from Traceloop, works differently from the others. It isn't a dashboard. It's a set of OpenTelemetry instrumentations that turn your agent's model calls, tool calls and vector database queries into standard traces. Those traces can then go to whatever backend you already use, whether that's Jaeger, Grafana, Datadog, Honeycomb or even Langfuse.
If your company already has an observability stack, this is the tool that lets your AI agents show up in it, next to the rest of your services.
Key features for agents:
- Automatic instrumentation for most model providers (OpenAI, Anthropic, Bedrock, Gemini, Ollama and more), agent frameworks (LangChain, LlamaIndex, CrewAI, the OpenAI Agents SDK) and vector databases (Pinecone, Qdrant, Chroma and others).
- Decorators like @agent, @tool, @workflow and @task to add structure to your own code.
- Standard attribute names. Model calls follow the OpenTelemetry semantic conventions for generative AI, so any OpenTelemetry tool can read them.
- No lock-in. Switch backends by changing one environment variable, not your code.
To get started, install the SDK:
pip install traceloop-sdk openai
Heads-up: With traceloop-sdk 0.64.0, the newest OpenTelemetry SDK (1.46) causes an ImportError: cannot import name 'LogExporter' on import. If you hit it, pin the older version with pip install "opentelemetry-sdk<1.46". A newer Traceloop release may have fixed this by the time you read this.
Then tell it where to send traces. To try it locally, run Jaeger, a free open-source trace viewer, in Docker and point OpenLLMetry at it:
docker run --rm -d -p 16686:16686 -p 4318:4318 jaegertracing/jaeger:latest
export TRACELOOP_BASE_URL="http://localhost:4318"
Here's the example agent:
from openai import OpenAI
from traceloop.sdk import Traceloop
from traceloop.sdk.decorators import agent, tool
Traceloop.init(app_name="refund-agent", disable_batch=True)
client = OpenAI()  # No wrapper needed: OpenAI calls are instrumented automatically
@tool(name="search_docs")
def search_docs(query: str) -> str:
    """A stand-in tool. In a real agent, this would call a search API."""
    return "Refunds are accepted within 30 days of purchase."
@agent(name="refund_agent")
def answer(question: str) -> str:
    context = search_docs(question)
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": f"Answer using this context: {context}"},
            {"role": "user", "content": question},
        ],
    )
    return response.choices[0].message.content
print(answer("Can I get a refund after three weeks?"))
Traceloop.init() is the only setup. It finds the OpenAI library and instruments it, so you don't wrap the client at all. disable_batch=True sends each span right away, which is handy while you develop; leave it off in production. Open Jaeger at http://localhost:16686 and you'll find a refund_agent.agent span with two children: search_docs.tool and openai.chat, which carries the model name and input and output token counts as standard gen_ai.* attributes.
Self-hosting and license: OpenLLMetry is Apache 2.0. There's nothing to host: it's a library that runs inside your app and sends data to the backend you choose. Traceloop also sells a hosted platform that receives these traces, but you don't need it.
Best for: teams that already run OpenTelemetry and want agent traces in the same place as everything else.
Links: GitHub - Docs - Supported backends
4. MLflow Tracing
MLflow has been the go-to open-source platform for tracking machine learning experiments for years. Since MLflow 3, it has grown a full set of tools for generative AI, and tracing is the centerpiece. If your team already logs models and experiments in MLflow, your agent traces can now live right beside them, with no new service to run.
Key features for agents:
- One-line autologging for a long list of libraries, including OpenAI, Anthropic, Gemini, Bedrock, LangChain, LlamaIndex, DSPy, CrewAI, AutoGen, smolagents and PydanticAI.
- Rich span types, such as AGENT, TOOL, RETRIEVER and CHAT_MODEL, so the trace view reflects what each step actually does.
- Token usage on every trace, totaled across all the model calls inside it.
- Built-in evaluation. mlflow.genai.evaluate() scores agents with ready-made judges such as Correctness, Safety, RelevanceToQuery and RetrievalGroundedness, or with your own rules written as Guidelines.
To get started, install MLflow and start a local tracking server:
pip install mlflow openai
mlflow server --port 5000
Here's the example agent with MLflow tracing:
import mlflow
from mlflow.entities import SpanType
from openai import OpenAI
mlflow.set_tracking_uri("http://localhost:5000")
mlflow.set_experiment("refund-agent")
mlflow.openai.autolog()  # Trace every OpenAI call automatically
client = OpenAI()
@mlflow.trace(span_type=SpanType.TOOL)
def search_docs(query: str) -> str:
    """A stand-in tool. In a real agent, this would call a search API."""
    return "Refunds are accepted within 30 days of purchase."
@mlflow.trace(span_type=SpanType.AGENT)
def answer(question: str) -> str:
    context = search_docs(question)
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": f"Answer using this context: {context}"},
            {"role": "user", "content": question},
        ],
    )
    return response.choices[0].message.content
print(answer("Can I get a refund after three weeks?"))
mlflow.openai.autolog() handles the model calls, and @mlflow.trace adds your own functions to the trace. Open http://localhost:5000, pick the refund-agent experiment and go to the Traces tab. You'll see an answer span (type AGENT) containing search_docs (type TOOL) and a Completions span (type CHAT_MODEL) with its input and output token counts.
MLflow also collects anonymous usage data by default. Set MLFLOW_DISABLE_TELEMETRY=true to turn it off.
Self-hosting and license: MLflow is Apache 2.0 and is backed by the Linux Foundation. The mlflow server command above is already a self-hosted instance. For a team, point it at a real database with --backend-store-uri postgresql://... and at cloud storage for artifacts. Databricks offers a managed version if you'd rather not run it yourself.
Best for: teams already using MLflow, and anyone who wants agent traces and classic machine learning experiments in the same tool.
Links: GitHub - Tracing docs - Evaluation docs
5. Laminar
Laminar is the newest tool on this list and the most focused on agents. The others grew out of LLM tracing or machine learning tooling; Laminar was designed from the start for long, messy agent runs. Its standout trick is for browser agents: it records the browser session and syncs it with the trace, so you can watch what the agent saw at each step.
Key features for agents:
- Browser session recordings for agents built with Browser Use, Playwright, Skyvern and other browser tools, lined up with each step of the trace.
- Automatic instrumentation for OpenAI, Anthropic, Gemini, LangChain, LangGraph, the OpenAI Agents SDK, the Claude Agent SDK, MCP and more.
- Evaluations from the command line. Write an eval in Python and run it with lmnr eval, then compare runs in the UI.
- Built on OpenTelemetry, and it can also pull in traces from other SDKs, such as Langfuse or LangSmith, if you're migrating.
To get started, install the SDK:
pip install lmnr openai
Create a project in Laminar's hosted version or your self-hosted instance, then set your project API key:
export LMNR_PROJECT_API_KEY="your-project-api-key"
Here's the example agent with Laminar:
from lmnr import Laminar, observe
from openai import OpenAI
Laminar.initialize()  # Reads LMNR_PROJECT_API_KEY from the environment
client = OpenAI()  # Instrumented automatically by Laminar.initialize()
@observe(span_type="TOOL")
def search_docs(query: str) -> str:
    """A stand-in tool. In a real agent, this would call a search API."""
    return "Refunds are accepted within 30 days of purchase."
@observe(name="refund_agent")
def answer(question: str) -> str:
    context = search_docs(question)
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": f"Answer using this context: {context}"},
            {"role": "user", "content": question},
        ],
    )
    return response.choices[0].message.content
print(answer("Can I get a refund after three weeks?"))
Laminar.flush()  # Send any buffered traces before a short script exits
Like OpenLLMetry, Laminar.initialize() instruments the OpenAI library for you, so there's no wrapper. Note that @observe() always needs parentheses, even with no arguments. The trace shows a refund_agent span containing search_docs (marked as a tool) and openai.chat (marked as an LLM call), with the model name and token counts.
Self-hosting and license: Laminar is Apache 2.0. You can run it with Docker Compose:
git clone https://github.com/lmnr-ai/lmnr.git
cd lmnr
docker compose up -d
When self-hosting, point the SDK at your own server with Laminar.initialize(base_url="http://localhost", http_port=8000, grpc_port=8001). The README lists the ports and where to open the UI.
Best for: browser agents and long-running agents where you need to replay exactly what happened.
Links: GitHub - Docs - Website
Wrapping Up
A few more tools are worth knowing about, even though they didn't make the main five:
- Arize Phoenix is one of the most popular tools in this space, with excellent tracing and evals. It's left out of the main list only because it's licensed under the Elastic License 2.0. That makes it free to use and self-host, but it isn't a license approved by the Open Source Initiative, so it doesn't fit this list's title.
- Helicone takes a different approach: it sits between your app and the model provider as a proxy, so you can log every call by changing one base URL, with no SDK at all.
- AgentOps is an MIT-licensed SDK focused on agent session replays, with integrations for CrewAI, AutoGen, the OpenAI Agents SDK and other agent frameworks.
Which One Should You Pick?
There's no single winner, but the right choice is usually obvious once you know your situation:
- If you want one tool that does it all, pick Langfuse. Tracing, prompts and evals in one place, with a large, active community.
- If you care most about testing and scoring your agent, pick Opik. Its evaluation metrics and pytest integration are the strongest here.
- If you already run OpenTelemetry, pick OpenLLMetry, and send agent traces to the backend your team already watches.
- If your team already uses MLflow, pick MLflow Tracing. There's nothing new to deploy.
- If you're building browser agents, pick Laminar. Watching the browser recording next to the trace is hard to beat.
One practical tip: give each tool its own virtual environment while you try them out. Several of them depend on different versions of the OpenTelemetry packages, and installing all five into one environment can cause import errors that have nothing to do with your code.
 
Shittu Olumide is a software engineer and technical writer passionate about leveraging cutting-edge technologies to craft compelling narratives, with a keen eye for detail and a knack for simplifying complex concepts. You can also find Shittu on Twitter.
