---
id: "7132043aa04ebb23"
title: "AI employees are issued dedicated email and Drive accounts. Google 'minis' start with enterprise users"
url: "https://note.com/aoki722/n/n919841fb85a7?hl=en"
link: "https://note.com/aoki722/n/n919841fb85a7?hl=en"
source: "note"
domain: "note.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-09T22:46:00Z"
published_date: "2026-12-09"
collected_at: "2026-12-10T13:05:02Z"
authors: ["にんじん"]
language: "en"
summary: "Just like a new employee, an AI is given a dedicated email address, Drive, and calendar. Moreover, at first, it cannot access anything. You share the necessary folders, forward emails, invite it to chats,"
tags: []
orgs: ["Google", "Anthropic", "OpenAI", "Microsoft", "Salesforce"]
topics: ["agents & coding", "models & research", "search & media"]
content_source: "fulltext"
word_count: 1400
paywalled: false
image: "/th?id=ONUT.UUe_FMn-ugre5_8f04x6Hg&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# AI employees are issued dedicated email and Drive accounts. Google 'minis' start with enterprise users

note · にんじん · 2026-12-09

AI employees are issued dedicated email and Drive accounts. Google 'minis' start with enterprise users
Just like a new employee, an AI is given a dedicated email address, Drive, and calendar. Moreover, at first, it cannot access anything. You share the necessary folders, forward emails, invite it to chats, and hand over work little by little.
On December 9 (local time), Google announced that it would expand its enterprise AI agent, "Gemini agents," to the world, including Japan, and began a preview rollout of "minis," which handle specific ongoing tasks. However, this is for enterprise users; individuals and educational institutions are not included in the initial rollout. The rollout is also sequential, so it is not a case of "everyone can use it starting today."
Instead of making AI an "all-purpose partner," make it a "staff member with limited authority." That is the most important point in this design.
What will change?
When you give a Gemini agent a goal rather than detailed steps, it proceeds with work across Gmail, Drive, Docs, and Sheets. It also connects with non-Google services such as Microsoft Teams, Slack, Salesforce, and Jira.
For example, if you ask it to "set up a meeting with the usual event team for next week," it will find participants from past emails and chats, check calendars, and coordinate the schedule, including people outside the company (ITmedia NEWS, December 10).
Google CEO Sundar Pichai wrote on the official blog that user interest is shifting from "I want Gemini to know" to "I want Gemini to do."
There are two types of minis
Minis are specialized agents that handle repetitive tasks, such as preparing for new employee onboarding or weekly sales reports. They can be created without programming.
- personal minis: Support an individual's work from behind the scenes within the scope of that person's Workspace account. External transmission cannot be done without the individual's explicit approval (Google Workspace official blog).
- team minis: Staff members shared by a team. They have a dedicated Workspace account, email address, Drive, calendar, and cloud-based computer. At first, they cannot access any internal company data, and they only see the scope of shared folders, forwarded emails, and chats they are invited to.
Whose approval is required for a team mini's external transmission is not specified in the official blog and reports checked this time. This remains unconfirmed.
Logitech's Chief AI Officer, Eric Polles, stated on the Google Workspace official blog, "We give each agent its own inbox and team chat seat, managing them just as we would a new hire." However, this is a comment from the adopting side featured on Google's official blog, not an independent verification showing time savings or error rates.
The true meaning of an email address
The meaning of an email address is not to give AI a personality.It is to have the AI participate directly in the work practices the company already uses: CC, forwarding, inviting, and sharing.
From here on is my own assessment, but creating a separate account is not just about convenience. It appears to be a design that separates documents that can be shown from those that cannot, limiting the scope of potential accidents. When a document is edited, the history remains under the mini's own name (Google Workspace official blog).
However, having an inbox also means having an entry point through which instructions can be sent from the outside. Will it perform incorrect tasks due to malicious emails or shared documents? The mechanism for defense and verification against this will be a point for the adopting side to watch.
Claude and OpenAI are also inside Google
If enabled by an administrator, you can use not only the various Gemini 4 models but also Anthropic's Claude Opus 5.5 and Claude Sonnet 5.5. OpenAI's models are scheduled to be included in preview starting the following week (CNET Japan reports the week of December 14).
Google claims on its official blog that it will be "the only hyperscaler to offer the three leading closed state-of-the-art models on a single enterprise AI foundation." This is Google's claim and not a comparative verification with competitors.
Even so, the composition is visible. What Google is selling is not just the most powerful model, but the workplace itself: email, documents, and calendars. Model companies become tenants, and Google, as the landlord, controls the management console and billing.
The battleground is shifting from "which model is the smartest" to "which workplace will the AI employee live in."
Conditions for use in Japan and the invisible price
In Google Workspace, it will be provided sequentially starting with new subscribers to Business Standard and Business Plus. Business Starter does not have integration with Workspace apps and is limited to standalone use on web and mobile. It will expand to existing eligible plans over the coming weeks. There are said to be 100,000 companies using Workspace in Japan, so the scope is not small (ITmedia NEWS).
For teams not using Workspace, there is also Team Standard (up to 5 people, free for 30 days) and Team Premium, which has five times the usage quota.
The problem is the calculation formula for the price.
- Separate add-on: Not required
- If the basic usage quota is exceeded: Pay-as-you-go. However, the quota amount and unit price were not disclosed in this report
- The cost of the team mini account itself: Not disclosed (VentureBeat)
- Billing conditions when using Claude or OpenAI models: Not disclosed
- The price of Team Premium and the standard amount for "5 times": Not disclosed
What companies really want to know is the monthly cost per AI employee. But at this point, that calculation formula is invisible. If you judge solely based on the reassuring factor that "no add-on is required," you might overlook the possibility of costs ballooning due to usage-based billing.
Training costs and offboarding
A team mini is empty at first. You need humans to provide documents, forward emails, send invitations, and provide feedback.
It is suited for tasks like weekly reports in the same format, routine scheduling, and aggregating fixed documents. For exception handling, external negotiations, and sending messages that carry responsibility, humans may end up acting as caretakers for the AI.
And if you "accept them like a new employee," you also need offboarding procedures. Who is responsible for the mini? If the creator leaves the company, who takes over? How do you delete the email and Drive of a mini that is no longer needed? Who is responsible for misdirected messages? Google explains that you can manage permissions, usage, and costs via the admin console, but the homework of operational management remains.
Things we still don't know
There are discrepancies in Google's own explanations regarding the rollout order. ITmedia reported that personal minis and team minis would be rolled out sequentially over the next 10 days. On the other hand, the official Google Workspace blog states that they will start with team minis, and personal minis will be rolled out gradually over the coming weeks. VentureBeat has also pointed out this discrepancy.
Independent third-party benchmarks regarding how accurately they can complete multi-app tasks that take several hours have also not yet been published (VentureBeat).
Conclusion
The era where AI employees are issued email addresses has begun with enterprise users.
What you should look at right now is not just whether the AI is smart. It is whether you are on the target plan, whether the administrator enables it, and how to manage the usage-based billing limits. Until the pricing and conditions for external transmission are announced, it would be appropriate to conduct a trial run with a single routine task rather than a full-scale implementation.
Regarding individual users, CEO Pichai has also announced that 'a new agent experience for individuals will be provided soon.' The timing has not been announced.
Sources
- Google Official Blog 'Gemini agent for business expands globally' (December 9, 2026)https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion
- Google Workspace Official Blog 'New Gemini agent integrated in Google Workspace apps' (December 9, 2026)https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace
- ITmedia NEWS 'Google launches enterprise "Gemini Agent" globally, including in Japan, along with AI employees "minis"' (December 10, 2026)https://www.itmedia.co.jp/news/article/2612/10/2000003888/
- VentureBeat 'Google launches its Gemini Agent for Workspace with support for Anthropic, OpenAI, and new "Minis" for individual employees' (December 9, 2026)https://venturebeat.com/ai/google-launches-its-gemini-agent-for-workspace-with-support-for-anthropic-openai-and-new-minis-for-individual-employees
- CNET Japan/Yahoo! News 'Google begins offering "Gemini Agent" to handle entire jobs' (December 10, 2026)https://news.yahoo.co.jp/articles/324264a7377fb9b57ee1edb560e18bb5c734419b
#AI #Google #Gemini #AIAgent #GoogleWorkspace
