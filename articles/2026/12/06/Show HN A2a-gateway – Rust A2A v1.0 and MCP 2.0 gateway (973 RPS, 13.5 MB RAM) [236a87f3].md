---
id: "236a87f3df7431a2"
title: "Show HN: A2a-gateway – Rust A2A v1.0 and MCP 2.0 gateway (973 RPS, 13.5 MB RAM)"
url: "https://github.com/csa7mdm/a2a-gateway"
link: "https://github.com/csa7mdm/a2a-gateway"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-06T05:17:00Z"
published_date: "2026-12-06"
collected_at: "2026-12-07T13:04:59Z"
authors: ["csa7mdm"]
language: "en"
summary: "Lean, production-grade Rust A2A (Agent2Agent v1.0) Edge Gateway engineered for low-memory VMs (such as GCP Always Free e2-micro), featuring:\n- Strict Edge Media-Type / CSRF Defense: Enforces application/json or application/*+json (including application/a2a+json) before body parsing, blocking cross-origin text/plain and form-encoded CORS simple requests with JSON-RPC -32005…"
tags: []
orgs: []
topics: ["agents & coding"]
content_source: "fulltext"
word_count: 310
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50781207"
score: 13
comments: 1
community: "Hacker News"
---

# Show HN: A2a-gateway – Rust A2A v1.0 and MCP 2.0 gateway (973 RPS, 13.5 MB RAM)

GitHub · csa7mdm · 2026-12-06

Lean, production-grade Rust A2A (Agent2Agent v1.0) Edge Gateway engineered for low-memory VMs (such as GCP Always Free e2-micro), featuring:
- Strict Edge Media-Type / CSRF Defense: Enforces application/json or application/*+json (including application/a2a+json) before body parsing, blocking cross-origin text/plain and form-encoded CORS simple requests with JSON-RPC -32005 (CONTENT_TYPE_NOT_SUPPORTED).
- Constant-Time Auth & Per-Tenant Rate Limiting: Optional Bearer token verification + lightweight token-bucket rate limiter per tenant (/{tenant}/agents/{agent_id}).
- Dynamic Agent Discovery & Aggregated Card: Discovers upstream /.well-known/agent-card.json endpoints and serves a deterministic aggregated A2A v1.0 Agent Card.
- Zero-Copy SSE Streaming Passthrough: Proxies SendStreamingMessage / text/event-stream responses chunk-by-chunk with no buffering.
- Zero-PII Mizan Telemetry: Emits structured JSONL metrics (ts_ms, tenant, agent_id, rpc_method, status, streaming, latency_ms, bytes_in, bytes_out) — never logs message bodies, prompts, headers, or IP addresses.
- Stateless MCP 2.0 (2026-07-28) Discovery Facade: Exposes registered healthy A2A skills via POST /mcp (server/discover and tools/list) with cacheScope and ttlMs.
- Optional langextract-agent Binary (--features langextract-agent): Ships a zero-LLM-cost A2A v1.0 agent powered by langextract-core for deterministic text cleaning, chunking, and snippet grounding.
Measured live on mizan-cloud-prod (e2-micro, us-central1, 300 concurrent SendMessage JSON-RPC requests at concurrency=10, full round-trip a2a-gateway -> langextract-agent -> langextract-core 0.3.0 + JSONL telemetry):
# 1. Aggregated A2A v1.0 Agent Card
curl -s https://a2a.35-209-222-203.sslip.io/.well-known/agent-card.json
# 2. Stateless MCP 2.0 (2026-07-28) Discovery
curl -s -X POST https://a2a.35-209-222-203.sslip.io/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"server/discover"}'
# 3. Live A2A v1.0 SendMessage (clean, chunk & ground snippets via langextract-core)
curl -s -X POST https://a2a.35-209-222-203.sslip.io/agents/langextract \
  -H "Content-Type: application/json" \
  -H "A2A-Version: 1.0" \
  -d '{"jsonrpc":"2.0","id":1,"method":"SendMessage","params":{"message":{"messageId":"demo-1","role":"ROLE_USER","parts":[{"text":"Rust A2A Edge Gateway runs in 5.4 MB RSS on GCP e2-micro."}]},"metadata":{"maxChars":120,"overlap":10,"snippets":["5.4 MB RSS"]}}}'# Install from crates.io
cargo install a2a-gateway
# Or build with the optional LangExtract A2A v1.0 agent
cargo install a2a-gateway --features langextract-agent
# Run with config
cp a2a-gateway.example.toml a2a-gateway.local.toml
a2a-gateway a2a-gateway.local.tomlcargo test --all-targets --all-features
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --check
