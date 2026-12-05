---
id: "dfd9cc77fdcd04f2"
title: "How To Tell When Self-Improving AI Agents Are Worth The Cost"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/04/how-to-tell-when-self-improving-ai-agents-are-worth-the-cost"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/04/how-to-tell-when-self-improving-ai-agents-are-worth-the-cost"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-04T07:01:00Z"
published_date: "2026-12-04"
collected_at: "2026-12-05T13:03:50Z"
authors: ["Joseph Ours"]
language: "en"
summary: "As recursive self-improvement brings AI agents closer to improving themselves, leaders need to understand the costs, limitations and business case."
tags: []
orgs: ["Anthropic"]
topics: ["agents & coding"]
content_source: "fulltext"
word_count: 989
paywalled: false
image: "http://www.bing.com/th?id=ONUT.8D-J-NjVNM1TtzkGfNrE1Q&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# How To Tell When Self-Improving AI Agents Are Worth The Cost

Forbes · Joseph Ours · 2026-12-04

Joseph Ours leads the AI Strategy Practice at Centric Consulting.
My AI solutions team recently spent $190 teaching an AI agent to save nine cents per query. That might sound like a bad trade, but whether it pays off depends on how often the agent runs.
At those savings, it would take about 2,100 queries to break even. This could take years for an agent that only runs a few times a week, but it might just take a day or two for one that runs thousands of times a day.
That kind of agent-driven tuning is a small, practical example of recursive self-improvement (RSI), which is an agent’s ability to improve itself, the harness that runs it or the model it calls. It’s also an idea moving quickly from theory to near-term possibility. Anthropic co-founder Jack Clark now expects full RSI to become possible in 2027, a year earlier than he previously forecast, which puts it close enough that executives need to understand what it means for their organizations.
Smaller-scale RSI techniques are already within reach of the average enterprise, but they cost more than most leaders expect, and much of what will be sold under the RSI label is still people adjusting agents by hand.
What A Practical RSI Experiment Looks Like
The $190 funded an RSI harness that my team built using our own agent framework and connected to a single agent. We defined the objective: reduce the cost of a specific operation without sacrificing accuracy. We also built the test used to evaluate potential changes. From there, the agent independently selected which changes to try, ran each experiment and evaluated the results.
Across nine runs, not every change met our criteria. Some reduced costs but also lowered accuracy, while others increased costs without improving accuracy.
The best-performing change reduced the agent’s cost by 29%, saving nine cents per query. Because that improvement carries over to future runs, the savings continue to accumulate each time the agent performs the operation.
What RSI Can Realistically Deliver Today
Our experiment sits at “Level 2” of the five levels of RSI autonomy researchers have proposed. At that level, humans own the objective and acceptance criteria while the agent decides what to try. At Level 3, the agent starts deciding what it needs to work on next, taking over more of the goal setting from humans.
Plenty of systems are already working at Levels 1 and 2, while only bounded prototypes are working at Level 5, where systems change how they improve themselves. Given where the evidence stands, I believe the business value over the next two years will come from Levels 2 and 3, with some companies reaching parts of Level 4 by mining their production runs.
How To Run Your First RSI Experiment
Even at Level 2, RSI makes AI more expensive before it makes it cheaper. Every experiment burns compute, and a team may run them all only to learn that an agent can’t improve from where it is today. This is why a first attempt works best with a tight scope and a fixed budget. Five steps can keep it that way:
1. Pick a high-volume agent. This might be one that processes mortgage applications or insurance claims. The gains compound with every run, so a repetitive workflow that runs thousands of times a day is a far better candidate than a one-off assistant.
2. Set one goal and a quality floor. The goal might be cost, accuracy or speed, but choose one and define the level of quality a change can’t fall below.
3. Build a sealed test set. Hold back questions with known answers that the agent never sees, and use each set only once. An agent that has seen the answers can learn to pass the test without getting better at the work.
4. Cap the budget and the number of runs. Decide up front what the experiment can spend and when it stops, whether it finds an improvement or not.
5. Do the payback math before the first run. Multiply the expected savings per run by the agent’s volume and compare that to what the experiment will cost.
Because there’s no guaranteed deliverable at the end, RSI doesn’t fit neatly into a software development budget or a process improvement program. It needs to be funded and judged like a controlled experiment, with results scored for statistical precision and accuracy.
Four Questions To Ask Any RSI Vendor
Over the next six to nine months, expect RSI to become the next big buzzword. Vendors have already started selling “self-improving” agents, often to teams that haven’t run an experiment of their own.
In many cases, these products mine production data so people can adjust the agent by hand, with a human approving each change. That can be useful, as long as you know what you’re buying. Before you sign, ask any vendor four questions:
1. Who sets the goal?
2. Who builds the test, and is it sealed from the agent?
3. Who scores the results?
4. Does a winning change carry into the next run?
The answers help show where a product sits on the levels above. People setting the goal and building the test is normal at Level 2. If people are also scoring the results, the product is a managed tuning service and should be priced as one. And if a change that worked in testing doesn’t persist across future runs, the agent won’t get any better over time, no matter how it’s marketed.
Teams that can run these tests themselves can verify a vendor’s claims rather than accept its definition of “better.” That leaves most leadership teams with a practical question: Which of your agents runs often enough for nine cents to matter, and could your team prove that a change made it better?
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
