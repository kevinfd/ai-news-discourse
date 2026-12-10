---
id: "736436eb650e0f14"
title: "The same AI model used nearly 3x more tokens — and the model wasn’t the reason"
url: "https://thenewstack.io/minimax-harness-token-benchmark"
link: "https://thenewstack.io/minimax-harness-token-benchmark"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-09T19:42:00Z"
published_date: "2026-12-09"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "MiniMax found that the same AI model consumed nearly three times as many tokens depending on which agent harness it ran inside, with comparatively little variation in benchmark performance. \n\n …the company evaluated eight agent harnesses using the same M4 model checkpoint across 230 tasks ranging from software engineering to deep retrieval. \n\n In a technical report announced Wednesday , the…"
tags: ["AI Agents", "AI Engineering", "Developer tools"]
orgs: ["Anthropic", "OpenAI"]
topics: ["models & research", "agents & coding", "business & funding", "search & media"]
content_source: "summary"
word_count: 682
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# The same AI model used nearly 3x more tokens — and the model wasn’t the reason

The New Stack · Amanda Caswell · 2026-12-09

MiniMax found that the same AI model consumed nearly three times as many tokens depending on which agent harness it ran inside, with comparatively little variation in benchmark performance. 

 …the company evaluated eight agent harnesses using the same M4 model checkpoint across 230 tasks ranging from software engineering to deep retrieval. 

 In a technical report announced Wednesday , the company evaluated eight agent harnesses using the same M4 model checkpoint across 230 tasks ranging from software engineering to deep retrieval. 

 Harness drives the token bill 

 With each harness running under its default configuration, Claude Code recorded the highest aggregate score at 58.18%, consuming an average of 48.23 million raw tokens per task. 

 MiniMax Code scored 57.59% using 20.68 million tokens, a 57.1% reduction in consumption with no statistically significant difference in benchmark performance, according to the company. 

 In separate testing published Wednesday , Sulat’s JP Caparas found that token consumption varied considerably between runs of the same model on the same task, even without changing the harness. 

 Browser context, cut down 

 In one browser automation experiment, MiniMax cut token consumption from 15.9 million to 1.43 million and model requests from 132 to 26 by batching browser actions and condensing page snapshots to one line per actionable element. 

 MiniMax reports that its browser optimizations saved 40% of tokens across 210 WebArena Verified tasks, where the benchmark score rose from 81.0 to 82.9. The company saw even greater savings on OSWorld 2.1, using 51% fewer tokens to achieve a score of 69.2, up from 62.8. 

 Tool search on demand 

 When an MCP catalog exceeds 64 tools, MiniMax uses BM25 to search for relevant tools and loads their schemas as needed, which preserves the cached prompt prefix. 

 With programmatic tool calling enabled by default in MiniMax Code , an agent investigating a repository can run several file searches in a single JavaScript program inside a QuickJS WebAssembly sandbox. The agent filters the search results locally before sending them back to the model. 

 Same task, swinging token counts 

 Caparas ran M4 through MiniMax Code, Claude Code, and opencode, with each harness consuming the fewest tokens on one of three tasks. 

 Claude Code used a median of 111,000 tokens when fixing five seeded bugs, compared with 159,000 for MiniMax Code, and 260,000 for opencode. On the repository investigation, opencode consumed just 38,000 tokens, compared with 120,000 for Claude Code and 160,000 for MiniMax Code. MiniMax Code consumed the fewest tokens when building a browser-based focus timer. 

 “…my results neither confirm nor contradict its number.” 

 “My tasks were too small to exercise Tool Search, programmatic tool calls or the coordinator, which is where MiniMax says its savings come from,” Caparas tells The New Stack . “So my results neither confirm nor contradict its number.” 

 Caparas recommends running the same task several times before drawing conclusions about a harness’s efficiency. “The same harness on the same bug fix ranged from 93K to 173K tokens in my runs, so one run proves little,” Caparas tells The New Stack . 

 When benchmarking harnesses, Caparas recommends using tests to verify that agents have completed the assigned work and calculating inference costs based on token type. 

 “opencode’s 32,000 token output limit was used up by M4’s thinking before it wrote a file, so a default can decide a run.” 

 “opencode’s 32,000 token output limit was used up by M4’s thinking before it wrote a file, so a default can decide a run,” Caparas tells The New Stack . 

 Caparas is an ambassador for OpenAI, Firecrawl and Devin, a relationship he discloses in his Sulat article. 

 The cost advantage narrows against Codex 

 The open source pi harness consumed the fewest tokens of the eight at 17.35 million per task, scoring 54.19%, while OpenAI’s Codex scored 56.90% using 21.31 million tokens. 

 MiniMax Code consumed 3% fewer tokens than Codex, but after accounting for prompt caching , its estimated cost advantage shrinks to just 0.4%, compared with 55.1% against Claude Code. 
 The post The same AI model used nearly 3x more tokens — and the model wasn’t the reason appeared first on The New Stack .
