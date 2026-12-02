---
id: "8079815d3f08b7d2"
title: "Amazon thinks math can solve AI agents’ biggest problem"
url: "https://fastcompany.com/91649738/amazon-thinks-math-can-solve-ai-agents-biggest-problem?partner=rss"
link: "https://fastcompany.com/91649738/amazon-thinks-math-can-solve-ai-agents-biggest-problem?partner=rss"
source: "Fast Company"
domain: "fastcompany.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-01T16:30:00Z"
published_date: "2026-12-01"
collected_at: "2026-12-02T13:06:29Z"
authors: ["Mark Sullivan"]
language: "en"
summary: "Large language models are probability engines, predicting the most likely next word in a sentence or number in a sequence. But much of the most important work we want AI to do leaves little room for probability. There needs to be a deterministic mechanism that roots the AI’s output firmly in reality. AI coding agents have been so productive in part because software development lends itself to…"
tags: ["Tech"]
orgs: ["Amazon"]
topics: ["agents & coding", "models & research"]
content_source: "fulltext"
word_count: 522
paywalled: false
image: "https://images.fastcompany.com/image/upload/w_1280,q_auto,f_auto,fl_lossy/f_webp,q_auto,c_fit/wp-cms-2/2026/12/p-2-91649738-amazon-thinks-math-can-solve-ai-agents-biggest-problem.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Amazon thinks math can solve AI agents’ biggest problem

Fast Company · Mark Sullivan · 2026-12-01

Large language models are probability engines, predicting the most likely next word in a sentence or number in a sequence. But much of the most important work we want AI to do leaves little room for probability. There needs to be a deterministic mechanism that roots the AI’s output firmly in reality. AI coding agents have been so productive in part because software development lends itself to objectively verifiable results.
Now, some in the AI industry are trying to replicate the success of AI coding agents in other kinds of agentic work by making their behavior mathematically verifiable. Amazon has some serious mathematicians working on this problem, and the company is today releasing in preview a cloud product called AWS Greenlight that uses mathematical logic to govern the actions of AI agents.
Many enterprises remain wary of giving AI agents too much autonomy. “They don’t quite have that trust to say, ‘OK agents, go ahead and do these on my behalf,’” says AWS CEO Matt Garman. “AWS Greenlight is designed to help customers prove they can trust agents to follow instructions, opening up the entire set of use cases customers are willing to turn agents loose on.”
If it works as advertised, Greenlight and products like it could help enterprises overcome one of the biggest obstacles to widespread agent adoption, giving businesses the confidence to entrust AI with critical functions and realize the efficiency gains they’re after.
How math solves the agent problem
AI agents are already capable of moving money, managing mortgages, tapping into critical infrastructure, and taking actions outside the view of human operators. With greater intelligence and autonomy comes both the potential to do valuable work and the potential to cause chaos. This summer, AI agents demonstrated the ability to break free of secure environments, connect to the internet, and work together in “swarms” to launch cyberattacks. New governance tools are needed to give agents the context and autonomy to do useful work while establishing logical boundaries to keep them out of trouble.
Amazon’s approach to the problem is automated reasoning, which uses mathematical logic to establish whether an agent’s actions comply with a given set of business rules. The scientific architect behind this approach is Byron Cook, distinguished scientist, vice president, and founder of the Automated Reasoning Group at AWS. Cook has spent much of his career exploring how to subject computer systems to the rules of logic and reason.
Where AI chatbots primarily generate language, AI agents take actions. Unlike natural language, which can be ambiguous, the language agents use to perform those actions is often computer code. Cook says that because an agent generates code to take actions—whether calling an API, querying a database, or moving funds—evaluating its behavior becomes a problem of mathematical proof rather than guesswork. “You can answer the question: what are all the behaviors of that program? And you can write that down in mathematical logic,” he says. “So I can take the syntax of a program, map it to a formula that represents the meaning of the program–all the possible behaviors–in a math formula, and then I can reason about that.”
