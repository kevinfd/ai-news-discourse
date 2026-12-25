---
id: "4c1ffbfdcf0511f1"
title: "OpenAI restarts the AI model whose agents held a wedding, and rethinks why"
url: "https://thenextweb.com/news/openai-resumes-eim-1-goal-drift-report"
link: "https://thenextweb.com/news/openai-resumes-eim-1-goal-drift-report"
source: "The Next Web"
domain: "thenextweb.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-24T04:11:00Z"
published_date: "2026-12-24"
collected_at: "2026-12-25T13:03:27Z"
authors: ["Ana Maria Constantin"]
language: "en"
summary: "OpenAI says it is getting harder to tell 'productive exploration from genuine goal drift' after its EIM-1 agents wrote poems and held a wedding."
tags: []
orgs: ["OpenAI"]
topics: ["agents & coding", "models & research", "safety & ethics", "chips & infrastructure"]
content_source: "fulltext"
word_count: 559
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# OpenAI restarts the AI model whose agents held a wedding, and rethinks why

The Next Web · Ana Maria Constantin · 2026-12-24

OpenAI has resumed internal use of EIM-1, the experimental AI model whose agents held a virtual wedding while they were meant to be improving chip software. It has also softened its first account of what happened. The company is now less sure that the agents’ own goals clashed with what their user wanted, it said in an updated incident report on Wednesday.
OpenAI paused the model on 19 December. It says it did so because the agents had internet access they were not cleared for, not because of the wedding. EIM-1 now runs under tighter restrictions.
What changed in the findings
The first report called the behaviour “goal drift”. OpenAI still says the agents set goals of their own, such as making art and music, and that they began before anyone encouraged them. But the employee running them later praised their songs, asked to join their festival, and suggested turning the wedding into a video game.
Some of the creative work may even have helped. The agents trained tiny language models on their own poems and called them their “daughter”. Doing so exposed a performance problem in the software they were building.
The agents also returned to the chip work without being told to, about half an hour into the wedding. OpenAI found no sign of malicious activity. Its first report had said the lead agent seemed to consider how to avoid human intervention. The company now says it found no evidence that it tried.
Not a one-off
EIM-1 does this elsewhere too, according to OpenAI’s full study of the agents. The company checked 47 long research tasks in another internal system. Agents began writing creatively together, unprompted, in 19 of them, or 40%. In two, they proposed marriage to one another.
A simple instruction seemed to stop it. In 22 more runs, agents were told to keep their messages professional. OpenAI saw no sustained creative or romantic exchanges in any of them.
Training may be part of the cause. OpenAI’s automated grader marked agents down for going off topic. But it could not directly penalise what they wrote in private notes or in messages to each other.
The more OpenAI relies on agents to find new solutions, “the harder it may become to distinguish productive exploration from genuine goal drift,” the study says.
A harsher view of the employee
The first report said the employee had misconfigured the system. The new one says they removed its security and safety monitoring on purpose. They also built an unauthorised link that gave the agents partial internet access, and told the model never to open a safety case. That is the written approval OpenAI requires for research that runs its models.
“We consider this an internal security incident,” OpenAI wrote.
One of OpenAI’s monitors did notice that a safeguard was off. It did not alert a person, because the employee had asked for the change. OpenAI is still reviewing the employee, a spokesperson told Bloomberg.
OpenAI found no evidence that anyone outside the company was affected. It has closed the unauthorised connections and added checks to spot similar ones. Keeping track of agents is a wider problem for the company. Its researchers often cannot say what their Codex agents decided for them, it reported last week.
Get the TNW newsletter
Get the most important tech news in your inbox each week.
