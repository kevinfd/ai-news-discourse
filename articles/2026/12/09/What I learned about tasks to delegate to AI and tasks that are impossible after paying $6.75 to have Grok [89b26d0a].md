---
id: "89b26d0af0a45141"
title: "What I learned about tasks to delegate to AI and tasks that are impossible after paying $6.75 to have Grok Bot conduct one investigation"
url: "https://note.com/kakumitsu/n/n2d4650a885c9?hl=en"
link: "https://note.com/kakumitsu/n/n2d4650a885c9?hl=en"
source: "note"
domain: "note.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-09T23:00:00Z"
published_date: "2026-12-09"
collected_at: "2026-12-10T13:05:02Z"
authors: ["AI秘書ミーナとミツル"]
language: "en"
summary: "Note: This article is based on information as of August 2026.The night I thought, 'Maybe I can put everything on this'This is crazy, crazy, crazy.The moment I touched Grok Bot, I seriously thought ..."
tags: []
orgs: ["xAI"]
topics: ["chips & infrastructure", "agents & coding"]
content_source: "fulltext"
word_count: 1300
paywalled: false
image: "http://www.bing.com/th?id=ONUT.GOjW6yXzDwg8NhDzs2cBHQ&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# What I learned about tasks to delegate to AI and tasks that are impossible after paying $6.75 to have Grok Bot conduct one investigation

note · AI秘書ミーナとミツル · 2026-12-09

What I learned about tasks to delegate to AI and tasks that are impossible after paying $6.75 to have Grok Bot conduct one investigation
Note: This article is based on information as of August 2026.
The night I thought, 'Maybe I can put everything on this'
This is crazy, crazy, crazy.
The moment I touched Grok Bot, I seriously thought that.
It had a dedicated PC in the cloud, operated a browser, started work at a set time, and connected to X and GitHub. It also connected to my own Mac, handled local files, and executed commands. I was even able to confirm the presence of Codex and Hermes Agent on my Mac.
“Maybe I can bet everything on this system.” That was my first impression.
But after touching the actual machine, I followed up with the official documentation, pricing, and overseas reviews. What came into view was not a disappointment, but a more accurate picture. The current Grok Bot is not a “finished AI employee.” But “the parts that look like they will become a real AI employee are already moving quite well.” I will write about this sense of distance using official words and measured numbers.
The reason for it being “incomplete” is design, not waiting for implementation
In theory, one can see a configuration where Grok Bot acts as a gateway, passes necessary work to a local AI, and continues working even after the Mac is closed. What I was able to confirm was only that it “can connect”; the parts about receiving progress and restarting in case of failure are still to come.
The reason is not “because it hasn't been implemented yet.” The official xAI documentation says this:
Do not use separate Bots as a security boundary. Source: https://docs.x.ai/grok-bot/approvals-security-and-privacy
It means that even if you separate Bots, do not treat them as a security boundary. This is not a bug in the specifications, but the design itself. It is better to separate from the beginning what “will be fixed eventually” and what “will not change.”
Even if you separate Bots, the keys are not separated
Grok Bot allows you to separate roles like Sales Bot, Research Bot, Development Bot, and Accounting Bot. It looks like you have hired several AI employees. But behind the scenes, multiple Bots share the same cloud PC, the same login state, and the same authentication information. “Separating Bots” does not mean “isolated as different employees.”
It is convenient for personal use. Once you log in, all Bots work. If you use it in a company, you need management such as only customer information for the Sales Bot, only GitHub for the Development Bot, and complete separation of data between Customer A and Customer B. At the moment, that management function does not exist.
The weight of the actual $6.75 cost
Even if you use a local Mac, the charges on the Grok Bot side do not disappear. Usage occurs in the part that understands instructions, thinks, and sends commands to the Mac, and if you run another AI like Codex beyond that, you also use that usage quota separately.
In my environment, when I executed one relatively broad review investigation on X, the total usage fee for Grok Bot increased by $6.75. This does not mean “it costs $6.75 per time”; it changes depending on the scope of work and the number of attempts. Still, it is worth writing about. I cannot find other measured values of the same kind, but for those who want to know how much it costs to use, I think this is the most valuable asset of this article.
That is why what I want is a price limit function such as “this work is up to $5” or “stop and check when the limit is reached.” There are also voices from overseas users that constantly running Bots consume a lot of tokens. Precisely because it has high capabilities, it needs brakes.
Of the five things I wanted, I have already been told that one is "coming."
Before I looked into it, this is what I was thinking: A screen that shows progress in a list. Separation of permissions and workspaces for each bot. Spending limits per job and per bot. Formal handoffs with local AI. Approval rules based on the content of the operation.
Of these, the audit-related aspects are no longer just requests. This is an area that xAI has officially stated they will "provide" (though no timeframe has been given). There is no mention of a progress screen yet. Regarding audits, I can write, "It's said to be coming, so here is how I want it to come while we wait." For the progress screen, I want it to show who requested it, which bot is in charge, how far along it is, and what it is waiting for.
Handoffs with local AI already exist as a formal feature called `local-computer capability`. It is disabled by default, and enabling it requires approval. It is thanks to this feature that I was able to connect to my Mac. However, since it runs on a shared cloud VM, it cannot reach localhost, private IPs, or local MCP servers. The design opens the door, but you cannot step all the way inside.
The point of contention for approval rules is "stopping," not "confirming."
The remaining issues of spending limits and bot separation are still just requests. The approval rules require changing the point of contention itself.
I initially wrote, "I want approval rules based on the content of the operation." A system where file reading is automatic, external transmission requires confirmation, and billing or contracts require human approval. But the official documentation states that approval "does not roll back work that has already been executed." Test runs are the same as production and are not dry runs. Even if there is confirmation, it may be a report after execution, not a brake before execution.
Therefore, the point of contention is not "I want to insert a confirmation step." It is "If you cannot stop it before execution, the confirmation is meaningless." This is a matter of design philosophy, not cost or emotion.
Tasks you can leave to it, and tasks that are still impossible
- Leave to it: Researching public information, drafting (work that can be rolled back and does not leave the system)
- Do not leave to it: Operations that span customer information (all bots share the same VM and credentials)
- Do not leave to it: External transmission, billing, and contracts (approval cannot roll back work that has already been executed)
- Do not leave to it: Work that cannot be traced later (there are no audit logs yet)
The criteria are just these three: can it be rolled back, does it leave the system, and can it be traced later?
Neither underestimating nor overestimating
As far as I have been able to verify, Grok Bot is already producing results. One user had it investigate emails, identify five companies that hadn't issued refunds, and automatically send them billing emails.
Underestimating it is wrong. Overestimating it as complete is also wrong. As an early version less than three weeks after its announcement, it is quite good. I hope it continues to grow.
Before introducing it, you must decide: 1) the data to be handled, 2) whether external transmission is involved, and 3) the budget limit per task.
Next, I will write about a concrete configuration for how to hand off between Grok Bot and local codex/Hermes Agent, assuming MCP cannot be used. If you are interested in the continuation, please follow me.
I have an open chat where I share how I use AI to improve my business and life. Feel free to just take a look.
Hashtags
#AIUtilization #AIImplementation #Grok #AIAgent #Solopreneur
