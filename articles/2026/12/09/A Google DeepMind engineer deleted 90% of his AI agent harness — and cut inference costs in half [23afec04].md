---
id: "23afec04326805ea"
title: "A Google DeepMind engineer deleted 90% of his AI agent harness — and cut inference costs in half"
url: "https://thenewstack.io/bash-only-agent-harness"
link: "https://thenewstack.io/bash-only-agent-harness"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-09T18:43:12Z"
published_date: "2026-12-09"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "Google DeepMind staff engineer Philipp Schmid reduced his coding agent from 16 tools and 12,400 tokens of system instructions and tool definitions to a single Bash tool and 574 tokens, finding that much of the infrastructure he had previously built around the model was no longer necessary. \n\n In an AI Engineer CODE talk published Monday , Schmid presents the results of an experiment comparing…"
tags: ["AI Agents", "AI Engineering", "AI Infrastructure"]
orgs: ["Google"]
topics: ["models & research", "agents & coding", "business & funding", "search & media"]
content_source: "summary"
word_count: 861
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# A Google DeepMind engineer deleted 90% of his AI agent harness — and cut inference costs in half

The New Stack · Amanda Caswell · 2026-12-09

Google DeepMind staff engineer Philipp Schmid reduced his coding agent from 16 tools and 12,400 tokens of system instructions and tool definitions to a single Bash tool and 574 tokens, finding that much of the infrastructure he had previously built around the model was no longer necessary. 

 In an AI Engineer CODE talk published Monday , Schmid presents the results of an experiment comparing four agent harnesses across approximately 350 coding, knowledge work and terminal tasks using the same Gemini 4 Argon model. 

 While benchmark scores ranged from 69.4% to 74.9%, a harness equipped with Bash and a media viewer scored 72.7% and averaged $2.33 per task, compared with $4.68 for one of the configurations using dedicated filesystem tools, according to an independent cost breakdown of the talk . 

 Separate experiments with Gemini 4 Carbon and Gemini 3.5 Flash suggest that the savings available from simplifying a harness depend on the capabilities of the underlying model. 

 “Models will keep eating the harness.” 

 “Models will keep eating the harness,” Schmid says in the presentation . 

 Schmid did not immediately respond to T he New Stack ’s request for comment. 

 When the model outgrows the harness 

 Approximately every six months, Schmid builds a new coding agent harness from scratch to determine which components remain necessary as models improve. 

 In mid-2025, his coding agents relied on specialized tools and extensive system prompts to guide the model through tasks it can now handle independently. 

 One Bash tool, 574 tokens 

 Schmid’s latest experimental harness relies exclusively on Bash , giving the model direct control over its execution environment. An agent running as a CLI can invoke another instance of itself through Bash and track its progress in the filesystem without relying on specialized tools. 

 In one example, Schmid demonstrates how modifying a code repository with dedicated filesystem tools takes approximately 10 turns and consumes 10 times as many tokens as making the same changes in two turns with an inline Bash script. 

 In a separate DeepSWE coding task, Gemini 4 Carbon successfully completes the work with either configuration, but according to the published breakdown of Schmid’s results , the structured-tool harness requires 47 model calls and 4.2 million tokens, compared with 18 calls and 1.7 million tokens using Bash alone. 

 Deleting tools can raise cost 

 The Bash-only configuration records both the highest benchmark score (74.9%) and the highest average cost ($5.33 per task), while adding a media viewer reduces average token consumption from 5.3 million to 3.82 million tokens per task and raises the cache hit rate to 89%, the highest of the four configurations. 

 Schmid cautions that he ran each task only once per harness, making it difficult to determine whether the differences in benchmark scores are meaningful. 

 Stronger models need fewer tools 

 Using the Pi coding agent harness, Schmid demonstrates how Gemini 3.5 Flash and Gemini 4 Carbon respond to the same prompt when given access to Pi’s default tools and when restricted to Bash. 

 Removing dedicated tools makes relatively little difference to Gemini 3.5 Flash, which performs much the same sequence of operations through shell commands that it previously performed through individual file tools. The number of model calls, tool calls and tokens remains roughly the same. 

 Gemini 4 Carbon behaves differently. Rather than returning to the model between individual file edits, it writes a single Python script that applies multiple changes in one execution. 

 “When models get better, they roughly need less tools.” 

 “When models get better, they roughly need less tools,” Schmid says. 

 Carbon averages between 2.2 and 3.7 commands per Bash call in Schmid’s comparisons, whereas Flash averages between 1.3 and 1.8. In some demonstrations, Carbon consumes approximately one-third of the tokens it needs when working with dedicated tools. 

 In another example, Gemini 3.5 Flash reads and modifies files through successive calls, while Carbon uses ripgrep to locate the relevant sections of the codebase before executing the edits through a single Python script. 

 Token efficiency over accuracy 

 Schmid warns that improvements in model intelligence can make inefficient harnesses harder to identify through conventional accuracy benchmarks. 

 “If your harness is more complex to use, the model will work around it.” 

 “If your harness is more complex to use, the model will work around it,” Schmid says, explaining that the model requires additional turns and tokens to achieve the same results. 

 He expects token efficiency to become a greater focus of model evaluations in 2027 as developers examine how much inference a model requires to complete a task alongside its ability to complete it successfully. 

 Schmid anticipates renewed interest in Code Mode , particularly as structured output from MCP servers allows models to coordinate multiple operations within a single turn. 

 Unlike Bash, which can be difficult to inspect for security risks, Schmid suggests that a TypeScript abstraction could give developers greater oversight of the commands an agent executes. 

 He recommends reevaluating harness components with each model release and plans to repeat his experiment in six months. 

 “Delete your code before the model does,” he says. 
 The post A Google DeepMind engineer deleted 90% of his AI agent harness — and cut inference costs in half appeared first on The New Stack .
