---
id: "36b4c2c081e783d0"
title: "Before You Give An AI Agent More Access, Run A Stop Drill"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/18/before-you-give-an-ai-agent-more-access-run-a-stop-drill"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/18/before-you-give-an-ai-agent-more-access-run-a-stop-drill"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-18T12:15:00Z"
published_date: "2026-12-18"
collected_at: "2026-12-18T13:03:16Z"
authors: ["Anthony Spadaro, Forbes Councils Member"]
language: "en"
summary: "These new safeguards make it possible to build more power if the data supports it; they don’t set the level of control an agent should have."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Anthropic", "Microsoft"]
topics: ["agents & coding", "chips & infrastructure", "jobs & society"]
content_source: "fulltext"
word_count: 750
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6ae11121e869a1b5bb3d04fa/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Before You Give An AI Agent More Access, Run A Stop Drill

Forbes · Anthony Spadaro, Forbes Councils Member · 2026-12-18

Anthony Spadaro is the founder and CEO of Vantomic Inc., an agency building agentic AI software for nuclear power and energy operations.
When I think about putting an AI agent to work in a power plant, I ask a question that doesn’t normally come up during the demo: If it starts doing the wrong thing at 2 a.m., who can stop it, and how do they know that it actually stopped?
I make software for power plant teams, and there’s an important difference between helping an engineer gather information and changing data that others depend on. In a conference room, it’s straightforward to acknowledge that difference. But when a single agent has access to multiple systems, jobs are already sitting in the queue and the person who scheduled them is gone for the day, it’s much harder to prove who did what.
What gives me hope is that the capabilities to answer these questions are improving. During Ignite in November, Microsoft revealed updates for Agent 365, including distinct identities for agents registered on compatible platforms and the ability to export agent activity. That could help an IT organization understand the actions of each agent without mistaking them for actions of its employees.
From the model perspective, Anthropic limits agent access by blocking access to files and networks. This protection is essential because an agent might receive bad information from any source it accesses, even a file it was asked to analyze.
For a more relatable example, the Czech nuclear operator ČEZ Group publishes AI supplier agreements for select companies within the organization. These contracts require human overseers to be able to override or undo AI system outputs and interrupt them with a stop button or similar tool when needed. They also require automated logs of events. This provides a buyer with a simple test: Can the person on duty halt the system and observe what it was doing before they halted it?
My Test Before Granting Additional Access
Take a maintenance review, for example. An agent can compile prior job records, asset-specific guidance and recent condition data so that an engineer can determine whether the time interval between certain types of maintenance should be altered. That would free the engineer from spending time looking for the necessary documentation.
I would, however, still leave the decision making and updating of the master schedule in the current approval workflow. Next, conduct a drill in a sandboxed environment. Provide the agent with a set of records containing a missing report and conflicting dates and leave a preliminary recommendation in the queue. Ask the individual who would be responsible for monitoring the system, rather than the developer who created it, to stop the agent and confirm the activity.
Look for answers to three questions:
1. Was it stopped? See whether work currently in the queue can resume independently. A pause button is only helpful if people know what it is pausing.
2. Can you reassemble what happened? The next person should be able to see what records the agent looked at, what it suggested and whether anyone approved the change. They should also be able to see what wasn’t available.
3. Can you proceed without it? The engineer should still be able to get at the source records and the normal review process. You shouldn’t take the work offline by taking the agent offline.
Before calling the drill a success, have someone deliberately bring the service back online and make sure the old work doesn’t start again unexpectedly. Write down who has permission to restart.
I would also give the reviewer adequate context to object. If a recommendation relies on an out-of-date inspection or two records don’t match, put that next to the proposal. If a person clicks “approve” without seeing the supporting information, they are reviewing less than the flowchart implies.
Setting Guardrails For Agents Moving Forward
These new safeguards make it possible to start small and build more power later if the data supports it. They don’t set the level of control an agent should have in your business.
Choose one workflow, name who can stop it and run the drill with the people who will be present when things go wrong. If they can explain what happened, stop the rest of the actions and resume the work, you are much better equipped to determine what the agent should be permitted to do going forward.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
