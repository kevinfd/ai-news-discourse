---
id: "08163d3f824894dd"
title: "OpenAI engineer says AI helps fix dozens of bugs a week — “I’m working harder than ever”"
url: "https://thenewstack.io/brendan-gregg-performance-prompts"
link: "https://thenewstack.io/brendan-gregg-performance-prompts"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-31T18:05:29Z"
published_date: "2026-12-31"
collected_at: "2027-01-01T13:03:21Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "OpenAI performance engineer Brendan Gregg has shared the prompts he uses for AI agents to evaluate CPU profiles, rank potential optimizations by expected speedup, and execute the fixes during production before he ultimately approves. \n\n “While I can move faster with AI, so can developers, so there’s more code being shipped every week that needs performance attention.” \n\n “While I can move faster…"
tags: ["AI Agents", "AI Engineering", "Observability"]
orgs: ["OpenAI", "Perplexity"]
topics: ["agents & coding", "products & launches"]
content_source: "summary"
word_count: 826
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# OpenAI engineer says AI helps fix dozens of bugs a week — “I’m working harder than ever”

The New Stack · Amanda Caswell · 2026-12-31

OpenAI performance engineer Brendan Gregg has shared the prompts he uses for AI agents to evaluate CPU profiles, rank potential optimizations by expected speedup, and execute the fixes during production before he ultimately approves. 

 “While I can move faster with AI, so can developers, so there’s more code being shipped every week that needs performance attention.” 

 “While I can move faster with AI, so can developers, so there’s more code being shipped every week that needs performance attention,” Gregg writes in a blog post published Tuesday. “I’m working harder than ever.” 

 By his estimate, engineers can now fix dozens of performance bugs a week, though the same productivity gains enabling developers to ship more code have magnified the workload for those responsible for optimizing it. 

 Prompts that rank the fixes 

 Gregg’s first prompt asks the agent to pull an hour’s worth of CPU profiling data for a given application while also identifying ten potential optimizations. However, before the agent writes any of the code it needs to produce a numbered table that ranks its recommendations according to how much faster it expects the application to run. A separate column is required to detail the trade-offs. 

 He had to add an extra instruction after several of his colleagues started to run similar analyses to check whether anyone else was already working on a fix. That resulted in some cases showing an engineer had actually patched the offending code several hours earlier, however the change itself had not yet reached production, causing an invisible bottleneck to the CPU profile. 

 “fix 2, 3, and 7 the usual way.” 

 Numbering the entries proved useful once Gregg decides which trade-offs he’s willing to make. A follow-up prompt as simple as “fix 2, 3, and 7 the usual way” is plenty for an agent to implement the changes, or do things like run staging, canary, and statistical tests, or open pull requests if the results check out. 

 Gregg says he once spent an entire week diagnosing a performance issue and testing potential fixes. These might not have otherwise been implemented until the following quarter depending on an engineer’s backlog. 

 Inside the Performance Factory 

 And yet, to keep pace with the new regressions, Gregg’s colleagues Okay Zed and Cyrus Forbes built Performance Factory . This  internal system is one that OpenAI detailed back on November 19. It launches a Codex investigation whenever a performance alert fires. According to the company, the system tracked more than 1,700 investigations in just over three months and pinned down root causes in over 600 cases. 

 The team encoded its diagnostic methodology in a reusable Codex skill called perf-forensics, which teaches agents on when and how to query the company’s observability tools. Each Codex session runs inside OpenAI’s network with access to source repositories, distributed traces, logs, CPU profiles, and memory snapshots. 

 …in a manual review of 100 proposed root causes, OpenAI graded 70% as accurate. 

 Interestingly, earlier versions showed the system had a tendency to settle on the first plausible explanation for a slowdown, and in a manual review of 100 proposed root causes, OpenAI graded 70% as accurate. The remainder required further investigation or failed to establish causality. 

 A second agent disagrees 

 A separate Codex session introduced by OpenAI was tasked with disproving the original diagnosis. In one investigation into failing image requests, the reviewing agent found that the requests kept failing even after the file-location service blamed in the original diagnosis had recovered. For that reason, the company says it now has an additional agent review proposed patches after finding that some fixes were unnecessarily complicated or introduced bugs of their own. 

 As with OpenAI’s other efforts to automate code review , engineers still have the final say over which changes to merge. Once a patch reaches production, another agent checks whether performance has improved and reopens the investigation if it hasn’t. 

 Perplexity has taken a similar approach . The company recently put persistent coding agents to work on its own web app and cutting the time it takes to switch between sessions by more than a third. 

 Grading the AI graders 

 OpenAI routinely tests Codex against production incidents its engineers have already resolved because upgrading a model or tweaking an agent’s instructions can improve its ability to diagnose some performance issues at the expense of others. 

 After stripping the original alert of any details that might give away the answer, engineers compare Codex’s findings with their own, and separately then assess how useful its summary would have been in the investigation. 

 Gregg has been running his own tests to see how many of several hundred performance engineering problems different AI analyzers can solve. Developing a reliable way to grade them has proven considerably harder than he anticipated, though he stopped short of sharing how the individual systems fared. 

 The post OpenAI engineer says AI helps fix dozens of bugs a week — “I’m working harder than ever” appeared first on The New Stack .
