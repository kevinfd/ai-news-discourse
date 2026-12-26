---
id: "9148e31342dd00b5"
title: "How Google builds a data center supply chain AI platform with ADK and MCP"
url: "https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp"
link: "https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp"
source: "developers.googleblog.com"
domain: "developers.googleblog.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-25T17:35:19Z"
published_date: "2026-12-25"
collected_at: "2026-12-26T13:03:04Z"
authors: ["saikatsg"]
language: "en"
summary: "DEC. 22, 2026\nData centers depend on thousands of long-lead electrical and mechanical assets like chillers, generators, and transformers moving across ERP purchase orders, supplier commit portals, master agreements, engineering Bills of Materials (BOMs), and shifting construction schedules. Unlike commodity IT hardware, heavy infrastructure has 9-to-12+ month manufacturing lead times, so one…"
tags: []
orgs: ["Google"]
topics: ["agents & coding", "models & research", "chips & infrastructure", "safety & ethics"]
content_source: "fulltext"
word_count: 1107
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51051727"
score: 74
comments: 6
community: "Hacker News"
---

# How Google builds a data center supply chain AI platform with ADK and MCP

developers.googleblog.com · saikatsg · 2026-12-25

DEC. 22, 2026
Data centers depend on thousands of long-lead electrical and mechanical assets like chillers, generators, and transformers moving across ERP purchase orders, supplier commit portals, master agreements, engineering Bills of Materials (BOMs), and shifting construction schedules. Unlike commodity IT hardware, heavy infrastructure has 9-to-12+ month manufacturing lead times, so one missing equipment batch can delay server hall readiness.
Planning and tracking these assets spans 100+ data sources across more than a dozen operational, planning, and commercial systems, creating two parallel bottlenecks:
- For operations teams: Answering cross-system questions like "Do we have enough chillers ordered and committed for our upcoming campus readiness date?" requires reconciling disconnected systems where small sync gaps easily slip through.
- For engineering builders: Standing up custom dashboards, alerts, or workflow tools means hunting down authoritative tables across countless data sources, requesting disparate access, and manually teaching coding agents how to map complex schemas and unwritten business rules into application code.
To solve both bottlenecks, we built an internal supply chain AI platform on Google Cloud using Agent Development Kit (ADK), Gemini 4 Hydrogen, BigQuery, Spanner, agent search in Gemini, and Model Context Protocol (MCP). Within weeks of launch, the platform caught an unflagged, multi-unit chiller shortfall ahead of a major campus build and gave engineers a governed Remote MCP layer to ship internal tools significantly faster than traditional cycles.
As shown above, one governed layer serves both operations chat sessions and IDE coding agents. Every request passes through the same entry-boundary two-tier IAM guardrail before the ADK orchestrator resolves schemas, concepts, or tools.
Dumping dozens of wide ERP, planning, and BOM schemas into a monolithic prompt leads to hallucinated joins, missed mandatory filters (such as purchasing org codes or latest-snapshot flags), and brittle generated code. Instead, every workflow starts with a concept-first semantic router. Business concepts (multi-channel supplier deliveries, need-by date reconciliation, BOM should-cost modeling) live as versioned semantic contracts encoding authoritative tables, mandatory WHERE filters, snapshot pinning, and source precedence.
from google.adk.agents import LlmAgent
from google.adk.tools import ToolContext
def resolve_business_concept(question: str) -> dict:
    """Maps a business question to governed tables, mandatory filters, and SQL rules."""
    return semantic_catalog.match_concepts(question)
def execute_validated_sql(sql: str, tool_context: ToolContext) -> dict:
    """Validates SQL via sqlglot AST, enforces server-side IAM tier, and runs on Spanner/BQ."""
    # Populated at the entry-boundary SSO gate, never selectable by the model
    user_tier = tool_context.state["user_tier"]
    safe_sql = ast_translator.qualify_and_guard(sql, tier=user_tier)
    return warehouse_client.query(safe_sql)
supply_chain_agent = LlmAgent(
    name="supply_chain_orchestrator",
    model="gemini-4-hydrogen",
    instruction=(
        "Always call resolve_business_concept first to obtain governed tables "
        "and mandatory WHERE filters before generating SQL. Never estimate math "
        "in prose when a deterministic tool is available."
    ),
    tools=[resolve_business_concept, execute_validated_sql],
)
        Python
    
        Copied
        
    
When an operator or coding agent asks for supplier deliveries across direct and integrator channels, the semantic contract enforces a 4-channel UNION ALL with server-side COUNT(DISTINCT site) rather than letting the model query a single table or deduplicate site lists in prose.
Enterprise supply chain truth spans both structured ledgers and unstructured contracts, so ADK orchestrates two complementary paths:
- Structured Transactional Path: Every generated GoogleSQL query passes through a sqlglot AST translator and validator before hitting Spanner or BigQuery, enforcing strict column qualification, snapshot pinning, and automatic retry-with-repair on syntax or schema edge cases.
- Parallel Map-Reduce Document Path: For broad contract audits (such as scanning executed agreements for payment milestones or liability terms), ADK narrows candidates via agent search in Gemini, then fans out parallel workers over Cloud Storage to extract structured JSON fields (trigger event, tranche percentage, net days, verbatim clause) while deterministic Python aggregates and validates the results.
We exposed the exact same ADK semantic router, schema catalog, and guarded SQL tools over a hosted Remote MCP server and agent plugin behind corporate SSO and two-tier IAM:
One governed boundary serves two audiences at once. Operations teams get an interactive assistant and Control Tower that audits live data without autonomously overwriting plans. Meanwhile, engineers and analysts building custom dashboards, alerts, or pipelines inside AI-assisted IDEs connect directly to the Remote MCP server: their coding agents automatically discover authoritative tables, inspect exact column grain and business guardrails, and test queries under the developer's IAM tier, turning weeks of manual schema discovery into minutes.
In its first weeks of production rollout, the platform proved its value as an automated cross-system auditor. After early site allocations on a bulk chiller order, an upstream planning sync silently dropped direct-to-site rows from a forward-looking view, double-counting dozens of already-delivered units as available buffers for an upcoming campus. Using the ADK agent, a Supply Chain Manager and Supply Planner reconciled ERP purchase orders, live supplier receipts, delivery issue tickets, and planning records in a single pass. The agent immediately flagged the unprojected shortfall and itemized every direct-shipped unit for human verification, allowing leadership to amend the purchase order and reallocate buffer units months ahead of campus readiness.
Exposing that exact same ADK semantic catalog over Remote MCP also accelerated internal tooling development. Teams can move from an operational idea to working dashboards, automated alerts, and custom workflows significantly faster than traditional engineering cycles, inheriting governed schemas and security controls by default.
The same self-service foundation transformed commercial cost modeling for data center equipment. Instead of manually flattening multi-level engineering Bills of Materials and reconciling vendor lump-sum quotes against contract price lists, category business teams built a live BOM-centric pricing engine on the governed data layer. Analysts select any top-level assembly to pull authoritative BOM quantities, apply contracted Schedules of Rates automatically, and flag missing BOM lines before PO release. On that same layer, teams also built regional agentic dashboards reconciling purchase orders, supply plans, and approvals under human confirmation, cutting manual review time while holding vendors to transparent, line-level pricing.
- Treat Semantic Contracts as First-Class Code: Encode domain rules, snapshot pinning, and table precedence in a versioned catalog rather than hoping an LLM infers them from raw schemas.
- Build the Semantic Layer Once, Serve Both Operators and Coding Agents: Exposing ADK tools and tiered IAM policies over Remote MCP turns a chat assistant into an organization-wide developer velocity engine inside AI-assisted IDEs.
- Use LLMs for Unstructured Extraction, Never for Exact Math: Let Gemini and ADK parse contracts and notes into structured schemas, then hand sums, variance checks, and ownership routing to deterministic Python and SQL.
- Design for Auditability from Day One: In supply chain and finance, an answer without provenance is unusable. Always surface the source table, snapshot date, and exact document clause alongside every insight.
To build production multi-agent systems with deterministic control and governed enterprise grounding, explore the Agent Development Kit (ADK) documentation and the ADK Python GitHub repository, along with BigQuery meets Google ADK & MCP.
