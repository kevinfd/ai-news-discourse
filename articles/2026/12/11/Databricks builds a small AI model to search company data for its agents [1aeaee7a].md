---
id: "1aeaee7a51a8ab77"
title: "Databricks builds a small AI model to search company data for its agents"
url: "https://thenextweb.com/news/databricks-instructed-retriever-2-search-model-genie-agents"
link: "https://thenextweb.com/news/databricks-instructed-retriever-2-search-model-genie-agents"
source: "The Next Web"
domain: "thenextweb.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-11T10:05:00Z"
published_date: "2026-12-11"
collected_at: "2026-12-12T13:04:23Z"
authors: ["Ana Maria Constantin"]
language: "en"
summary: "Databricks’ Instructed-Retriever-2 searches tables, documents and apps like Slack for Genie agents. It says the model rivals frontier AI in its own tests."
tags: []
orgs: ["Anthropic", "OpenAI", "Google"]
topics: ["models & research", "search & media", "agents & coding"]
content_source: "fulltext"
word_count: 438
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Databricks builds a small AI model to search company data for its agents

The Next Web · Ana Maria Constantin · 2026-12-11

Databricks has released Instructed-Retriever-2, a search model that its Genie agents call to find evidence in tables, documents and apps such as Slack and Jira. In Databricks’ own tests it beats GPT-6 Luna and Claude Haiku 5.5 at about half their latency, and with a new Wide & Deep mode it posts the top overall score. The company promises lower costs but publishes no prices.
Databricks has released an AI model that searches company data for its AI agents. The company announced Instructed-Retriever-2 on Friday. It says the model already runs search in Genie Agents and Genie One, its tools for asking questions of business data in plain English.
A main agent calls the model as a search tool. It writes queries, ranks what comes back and passes on only the best evidence, so raw results do not fill up the main agent’s context. General frontier models are slow and costly at this step, Databricks says.
One model now covers three kinds of data. It finds tables and dashboards in a Databricks workspace, passages in stored documents, and messages, tickets and files in apps such as Slack, Jira and Google Drive.
“Rather than relying on a general-purpose frontier model for every search step, we have seen strong gains from training a dedicated agentic search model,” the Databricks research team wrote.
Databricks says the model beats GPT-6 Luna, Claude Sonnet 5 and Claude Haiku 5.5 on search quality at about half their latency. The tests used its own IR Search Index, which mixes public benchmarks with internal ones.
A new mode called Wide & Deep runs several searches at once and can follow up on early results. In its deepest setting, the model scored highest of any model tested, while running faster than Claude Opus 5.5 and GPT-6.2 Sol, the company says.
The lead was not universal. On document search, it trailed Google’s Gemini 4 Neon by 1.1 points, though it ran about four times faster. Each follow-up round of searching adds about four seconds.
The post’s headline promises search that is “30x cheaper”. It gives no prices, and it does not name the base model Databricks trained.
Cost is a growing worry for firms using AI. Glean’s chief executive told TNW in October that Claude is “very expensive” for most enterprise tasks.
Databricks has been adding to Genie, which reached Slack in November. The company is in talks to raise at $225B, the Wall Street Journal reported. Customers who want their own search model can train one on its AI Runtime GPU service.
Get the TNW newsletter
Get the most important tech news in your inbox each week.
