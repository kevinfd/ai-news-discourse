---
id: "441118e55e906177"
title: "SubQSavant: 4M Context Window LLM"
url: "https://subq.ai"
link: "https://subq.ai"
source: "Subquadratic"
domain: "subq.ai"
source_type: "community"
collector: "hackernews"
date: "2026-12-02T16:21:27Z"
published_date: "2026-12-02"
collected_at: "2026-12-03T13:06:55Z"
authors: ["sunbum"]
language: "en"
summary: "“We deployed Savant to improve the speed and cost for rapid design iteration within their agentic design canvas.”\nTom Krcha, Founder & CEO, Pen.dev\nBuilt for reasoning across large repositories, long-agent histories, or hundreds of documents at 20x lower cost than Sonnet.\nBuilt by researchers and engineers from\n# pip install openai\nfrom openai import OpenAI\nimport os\nclient = OpenAI(\n   …"
tags: []
orgs: ["OpenAI"]
topics: ["models & research", "agents & coding", "chips & infrastructure"]
content_source: "fulltext"
word_count: 326
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50731233"
score: 57
comments: 15
community: "Hacker News"
---

# SubQSavant: 4M Context Window LLM

Subquadratic · sunbum · 2026-12-02

“We deployed Savant to improve the speed and cost for rapid design iteration within their agentic design canvas.”
Tom Krcha, Founder & CEO, Pen.dev
Built for reasoning across large repositories, long-agent histories, or hundreds of documents at 20x lower cost than Sonnet.
Built by researchers and engineers from
# pip install openai
from openai import OpenAI
import os
client = OpenAI(
    base_url="https://api.subq.ai/v1",
    api_key=os.environ["SUBQ_API_KEY"],
)
response = client.responses.create(
    model="subq-savant-1.4",
    input=entire_repo + "\n\nWhere is auth handled?",
)
print(response.output_text)
      Use cases
      Data-heavy workloads become possible.
Savant takes on the human-driven, context-dependent parts of the workflow, including long-horizon memory, planning and code review.
Agents keep their full history of decisions, tool calls and results, so they can revisit the original information instead of summarizing or evicting it.
Analyze years of financial filings, legal archives or thousands of papers together, connecting evidence across documents and grounding every conclusion in the source.
      Pricing
      Your new workhorse model.
$0.10Input tokens, per 1M
$0.50Output tokens, per 1M
$0.01Cached input tokens, per 1M
        Benchmarks
        A new leader across the Pareto frontiers.
Today's transformer-based LLMs waste compute by processing every possible relationship between tokens, but only a small fraction of these relationships matter. This is called quadratic scaling.
SubQ is built differently. Using a proprietary algorithm called Subquadratic Sparse Attention (SSA), it isolates the tokens and relationships that matter, ensuring compute is used efficiently.
Read the Research →
      Enterprise
      Need higher limits, ZDR or a private deployment? Contact sales.
        Company
        Company news.
Always available.
Reason across millions of tokens in one prompt: entire repos, whole artifacts, and long-running agent state, with context to spare.
        Tokens
        0
        4M
      
- 
          
          1M
- 
          
          ~1.6M
- 
          
          ~2.9M
- 
          
          ~3.2M
- 
          
          4M
~ Approximate token counts.
Subquadratic is a frontier AI research company that believes the architecture layer is the highest-leverage surface in AI. While other major labs focus on incremental improvements to Transformer models, we're pushing foundational change at the architecture level to build models and products that scale efficiently.
