---
id: "05e0d99b3abbb995"
title: "Show HN: Local agent memory that learns from agent trajectories, in Rust"
url: "https://github.com/A79-ai/ampup-memory"
link: "https://github.com/A79-ai/ampup-memory"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-11T18:12:12Z"
published_date: "2026-12-11"
collected_at: "2026-12-12T13:04:23Z"
authors: ["irodov_rg"]
language: "en"
summary: "Hi, Hacker News. This is Rahul Goel, a co-founder at Ampup. We have been thinking about how to make agents improve themselves, just like humans do. Skill files and Claude.md files are popular for this use case, but they're hard to maintain, and Agents/Claude often ignore them. Memory naturally ends up being the place to store user feedback for agents. So we built Ampup Memory, which not only…"
tags: []
orgs: ["Anthropic", "Apple", "Intel"]
topics: ["agents & coding", "search & media", "models & research"]
content_source: "fulltext"
word_count: 1969
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50856791"
score: 12
comments: 5
community: "Hacker News"
---

# Show HN: Local agent memory that learns from agent trajectories, in Rust

GitHub · irodov_rg · 2026-12-11

The memory for agents that gets better with use: it learns advice from successful runs and serves it before the next one.
Docs · Website · Quickstart · Benchmarks
- ORCA-bench: root-cause accuracy 6.3% → 35.2% (+28.9 pts, 95% CI [+20.4, +37.5]) at 26.3% lower cost per task (Claude Haiku 5.5, advice learned from 454 runs).
- CRMArena-Pro: CRM questions answered right 57.6% → 76.7% (+19.1 pts, 95% CI [+14.5, +23.9]) at 49.6% lower cost per question (Claude Haiku 5.5 with SQL, advice learned from 660 runs).
- DolphinBench: assistant requests done right 46.5% → 71.9% (+25.4 pts, 95% CI [+19.7, +31.1]) on held-out test requests, at a higher $0.0096 per task against $0.00722 (Claude Haiku 5.5, advice learned from 180 runs).
- Not a recall engine: built to improve across runs, not to recall one fact from a chat; Mem0 scores higher on LoCoMo and LongMemEval (why).
Every result, with its method, intervals, per-task scores and the harness that ran it, is in benchmarks.
flowchart LR
    task([Agent starts a task]) -->|get_advice| advice[Advice for this kind of task]
    advice --> work[Agent does the work]
    work -->|"end_session: transcript, outcome"| judged{Judged or rewarded}
    judged -->|"successful runs"| learned[Learned advice]
    learned --> advice
    sources[(Docs, chats, PRs, issues)] -->|extracted| facts[Facts that cite their source]
    facts -->|search_memory| work
    - Advice learned from outcomes. Before each task, the agent asks for advice and gets one skill for that kind of task. Advice is learned from successful past runs. Before you have run history, it compiles a procedure from your docs.
- Facts with sources and permissions. Notes, documents and conversations become searchable passages and facts. Every fact cites its source and enforces source-level read permissions.
- Storage you own. Everything is kept as Apache Iceberg tables, in a catalog and bucket you run, or on your
laptop with serve --local.
The Studio, AmpUp Memory's web UI, on sample data. It runs at http://127.0.0.1:8080/studio/ with any local server.
Advice learned from successful runs. A team note learned from 16 runs by 4 people: when to use it, the steps, the pitfall to avoid, and how often it was served and helped.
Every session as a trace. Each session with how it went, the advice it was handed and whether that helped, and every tool call it made.
Skills that improve from how they're used. A skill's versions, how the sessions that loaded it went, and the revision the memory proposes from the ones that failed.
If you need to find a fact from a long chat again, fact memory does that better: see how it compares.
curl -fsSL https://raw.githubusercontent.com/A79-ai/ampup-memory/main/install.sh | sh
This puts ampup-memory (the server and CLI) and ampup-memory-client (the agent side) in ~/.local/bin. It runs
on macOS 13.4 or newer (Apple Silicon or Intel) and on Linux with glibc 2.39 or newer (Ubuntu 24.04, Debian 13, or
newer). Other ways to install, including Windows, are below.
If you use Claude Code, the last 30 days of your sessions are already on your laptop. Three commands turn them into a memory you can open in your browser:
# Start the memory on this machine. AMPUP_MEMORY_LLM=claude runs its model calls through the
# Claude Code you're signed in to, so there's no API key to set.
AMPUP_MEMORY_LLM=claude ampup-memory serve --local --background   # data in ~/.ampup-memory
# Index your Claude Code sessions (~/.claude/projects, the last 30 days)
ampup-memory-client index --estimate   # how many sessions and tokens it would take; changes nothing
ampup-memory-client index --open       # send them, and open Memory Replay in your browser
# Open the UI
ampup-memory studio                    # opens http://127.0.0.1:8080/studio/
The UI is the Studio, at http://127.0.0.1:8080/studio/. The local server serves it, so there's nothing else to install or sign in to.
index --open opens Memory Replay: the lookups your sessions repeated, the tokens that wasted, and advice drawn
from your corrections.
Memory Replay, from sample sessions
In the Studio:
- Facts: what the memory learned from your sessions, grouped by what each fact is about.
- Search → Look up: ask about your code or decisions and get the facts an agent would, each linked to its session.
- Traces: every session, with the advice it was given.
The Studio's Facts page, from sample data
Search works as soon as the sessions are in. Facts are extracted in the background: the first appear within minutes, and a full month of sessions takes longer. Advice comes last, as the memory learns from prior outcomes.
The memory is stored on your machine, in ~/.ampup-memory. Secret-looking strings are redacted before a session is
sent to it, and its model calls go through your own Claude Code.
Install the Claude Code plugin, and every new session asks for advice at its start and teaches the memory at its end:
/plugin marketplace add A79-ai/ampup-memory
/plugin install ampup-memory@ampup-memory
In the Claude desktop app, /plugin opens its plugin settings instead: there, Add → Add marketplace, paste
https://github.com/A79-ai/ampup-memory, and install AmpUp Memory. With the plugin, /ampup-memory:index runs the
index step for you. The plugin starts the local server itself when nothing is running on port 8080
(AMPUP_MEMORY_AUTOSTART=0 turns that off). Other agents: coding agents.
To keep the server running with no terminal open, install it as a background service (a LaunchAgent on macOS, a systemd user unit on Linux):
AMPUP_MEMORY_LLM=claude ampup-memory service install   # starts now, at login, and whenever it stops
ampup-memory service status                            # also: logs, restart, uninstall (your data stays)
Prefer not to run anything? Hosted AmpUp Memory needs only the plugin, and its Starter plan is free for 30 days (hosted quickstart).
PyPI, Windows, the Python and TypeScript clients, and building from source
PyPI. The same server and client, as ampup-memory-cli:
uv tool install ampup-memory-cli     # or: pipx install ampup-memory-cli
The server is larger than PyPI allows, so the first run downloads it from the matching GitHub release into
~/.ampup-memory/bin/ and checks it against the sha256 the package was built with.
Windows. Releases include the client for Windows, and the Claude Code plugin downloads it for you. Run the server under WSL 2 (Ubuntu 24.04 or newer) or use the hosted memory.
Just the client. AMPUP_MEMORY_INSTALL=client makes the installer fetch only ampup-memory-client. On Linux
that needs glibc 2.28 or newer.
What's downloaded later. The installed server is a slim build. On first use it fetches only what a machine needs,
each file checked against its sha256 and kept under ~/.ampup-memory: ONNX Runtime for local embeddings (search
ranks by keyword until then), and the cloud build when a command needs cloud storage (AMPUP_MEMORY_PLATFORM set to
gcp, snowflake, databricks or rest, or a gs://, s3:// or abfss:// location).
Python and TypeScript clients, for calling the server from code:
pip install ampup-memory        # Python 3.10+, clients/sdk/python
npm install ampup-memory        # Node 20+, clients/sdk/typescript
From source. You need rustup (the toolchain is pinned in rust-toolchain.toml), protoc, and Node.js for the
Studio. Build the Studio first, or the server serves a placeholder page instead of the UI:
npm --prefix clients/studio ci && npm --prefix clients/studio run build
cargo install --locked --path crates/memstore                          # ampup-memory
cargo install --locked --path crates/memstore-client --root ~/.local   # ampup-memory-client
Upgrading from memstore. The command was called memstore before the rename. The installer leaves memstore
as a link to ampup-memory.
The server needs a model to extract facts, compile procedures and learn advice. Without one it still stores and
searches, but get_advice isn't offered over MCP and /advice returns 503.
AMPUP_MEMORY_LLM=claude ampup-memory serve --local    # http://127.0.0.1:8080; the Studio is at /studio/
# or with a key: OPENROUTER_API_KEY=... ampup-memory serve --local
claude mcp add --transport http ampup-memory http://localhost:8080/mcp
--local needs no Docker, catalog service or sign-in, and listens only on 127.0.0.1. Anthropic, OpenAI, Gemini,
Codex, Bedrock, Vertex AI, any OpenAI-compatible endpoint and Ollama also work
(models).
Remember a note, and the memory compiles it into a procedure within about a minute. Then a session asks for advice and is rewarded at the end:
# AMPUP_MEMORY_COMPILE_SOURCES names what gets compiled into procedures; by default nothing does.
AMPUP_MEMORY_LLM=claude AMPUP_MEMORY_COMPILE_SOURCES=mcp:remember_memory: ampup-memory serve --local
curl -s localhost:8080/remember -d '{"source": "note:deploy", "body": "Deploy billing with ./deploy.sh billing. Never from a laptop on Fridays."}'
curl -s localhost:8080/query -d '{"data": [[0, {"find": "passages", "text": "deploy billing"}]]}'
curl -s localhost:8080/sessions -d '{"context": "deploy the billing service"}'               # -> session_id
curl -s localhost:8080/advice -d '{"session_id": "<id>", "question": "deploy the billing service"}'
curl -s localhost:8080/sessions/end -d '{"session_id": "<id>", "transcript": "…", "outcome": "deployed", "reward": 1}'
What /advice returned for that one note (trimmed; … marks what was cut):
## Procedure: Deploy the billing service
**Use when:** You need to deploy the billing service.
1. **check-not-on-laptop-on-friday**: Before running the deploy on a Friday, check that you are not on a laptop. Billing must never be deployed from a laptop on Fridays. …
2. **do-not-deploy-from-laptop-on-friday**: Edge case: if it is Friday and the only machine available is a laptop, do not deploy billing from it. …
3. **deploy-billing**: Deploy billing by running `./deploy.sh billing`. …
**Sources:** mcp:remember_memory:service caller:note:deploy
That procedure comes from your notes. Rewarded runs teach the memory more: what worked, and the pitfalls of what didn't. The quickstart walks through both, and the HTTP API lists every route. The same from Python:
from ampup_memory import AmpUpMemory
mem = AmpUpMemory("http://127.0.0.1:8080", None)  # a local server; from_profile() uses `ampup-memory-client join`'s sign-in
mem.remember("note:deploy", "Deploy billing with ./deploy.sh billing.")
print(mem.query({"find": "passages", "text": "deploy billing"})["results"])
run = mem.session("deploy the billing service")  # the learning loop: advice per task, rewarded at the end
print(run.advice()["advice"])  # the procedure above
run.end("deployed", reward=1)
No key and no network: local embeddings (the default) and a local model through Ollama.
ollama pull qwen2.5:3b                 # the default local model
ampup-memory embed warmup              # download the embedding model (~130 MB) while you're online
AMPUP_MEMORY_LLM=ollama AMPUP_MEMORY_CLIENT_UPDATE=off ampup-memory serve --local
AMPUP_MEMORY_LLM_MODEL picks another model, and AMPUP_MEMORY_LLM_URL another server (LM Studio, llama.cpp,
vLLM). If you start serve --local in a terminal with nothing configured, it asks once whether to use a key, Ollama,
or no model. More in the quickstart.
serve --local reads these sources with credentials already on your machine. Nothing goes through AmpUp.
Each source reads 30 days back by default (--since 2026-01-01 for more), and the server rereads it every 10
minutes. ampup-memory sources list shows what was read and any errors. sources remove stops reading and keeps
what was read. The server never saves your tokens. The background service doesn't keep keys, so run serve --local
yourself to read Linear.
Gains over the same baseline, each measured in one session beside that baseline.
* Within noise: the 95% interval includes zero.
¹ Runs that didn't run in the same session as their baseline are left out here so every number is a like-for-like pair; benchmarks reports them all.
On recall benchmarks AmpUp Memory does not beat the full conversation or Mem0. Run on Mem0's own harness with Claude Opus 5.5 answering and judging, each arm in its own session, it scores 97.1% on LoCoMo against Mem0's 97.5% and the full conversation's 97.8%, close to both, and 89.2% on a 120-question LongMemEval-S sample against 95.8% and 96.7%, clearly behind. Those benchmarks ask whether a fact can be found again. AmpUp Memory is built to learn from outcomes, which they don't measure (memory recall).
The docs are at docs.ampup.ai, and the same guides are in docs/guide.
- Quickstart and concepts: episodes, facts, sessions, advice, rewards.
- Advice: how advice is learned, judged and gated.
- MCP, HTTP API, CLI.
- Schemas and queries: typed memory, extraction, search ranking.
- Self-hosting: Iceberg REST (Polaris), BigLake, Snowflake, Databricks; GCS, S3, Azure.
- Configuration and security model.
- Benchmarks: how each benchmark was run and scored, with its results.
See CONTRIBUTING.md; contributions need the CLA. To build, you need the toolchain in Other ways to install, from source. Then:
cargo test --features dylib    # runs on a local in-memory catalog, with servers inside the test process
Apache-2.0. See LICENSE.
