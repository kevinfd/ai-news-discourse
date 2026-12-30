---
id: "3d0f037173cc0be2"
title: "Shadow AI Is Shadow IT Without The Receipt"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/30/shadow-ai-is-shadow-it-without-the-receipt"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/30/shadow-ai-is-shadow-it-without-the-receipt"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-30T11:15:00Z"
published_date: "2026-12-30"
collected_at: "2026-12-30T13:03:40Z"
authors: ["Justin Foster, CommunityVoice"]
language: "en"
summary: "Shadow AI is the same problem a decade later, with one important difference: Expense reports no longer work to trace usage."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Anthropic", "OpenAI", "Microsoft", "Amazon"]
topics: ["chips & infrastructure", "agents & coding", "models & research", "policy & regulation"]
content_source: "fulltext"
word_count: 844
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b33c2bd1959e36449a1e704/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Shadow AI Is Shadow IT Without The Receipt

Forbes · Justin Foster, CommunityVoice · 2026-12-30

Justin Foster is CTO at DNSFilter, a DNS security company.
In the early days of cloud, I spent a lot of time with organizations that had just discovered that part of their company was running on Amazon Web Services without anyone’s approval. Well-intentioned staff found they could bypass lengthy IT and procurement processes by adding their credit card and spinning up a project in the cloud. 
Clearly, this was not sustainable, secure or properly governed, so intense efforts began to pull together these shadow IT accounts. There were two ways to find these accounts. The first was surprisingly easy: an expense report. Cloud usage was a significant enough expense that reports were typically filed to refund the employee, or charges were made on a traceable company credit card.
The second was the network. Security teams that pulled their firewall and proxy logs found far more than finance ever did. By 2015, Skyhigh Networks’ log analysis put the average enterprise at more than 1,000 cloud services. In one study of government agencies, it even quotes that IT knew about 61 of the 721 services employees were using.
Shadow AI is the same problem a decade later, with one important difference: Expense reports no longer work to trace usage.
The Receipt Never Reaches Finance
Employees don’t expense their AI assistant. Many use a free tier. Those who pay $20 a month for ChatGPT or Claude often put it on a personal card because they use the same account to plan a vacation, help a child with homework and draft a board update.
It feels personal, so it never becomes a corporate expense, and finance never sees it. Personal, paid AI assistants have become so mainstream that even my wife uses multiple to have Claude compete with ChatGPT on the best cookie recipe (talk about a bake-off)!
The workplace data shows the same trend. Verizon’s “2026 Data Breach Investigations Report” found that 45% of employees regularly use AI on corporate devices, up from 15% a year earlier, and that 67% of users reach AI services through non-corporate accounts. 
The personal account is what should worry a CISO. The company never agreed to its data terms, can’t produce an audit trail and can’t shut the account off when the employee leaves. You don’t want to stifle innovation, but you do need to own the intellectual property your people create with these tools and keep your data out of model training.
A Return To The Network For Governance
With the expense report gone, the network is the signal that remains, and DNS is the most useful place to read it. Before a browser opens a chatbot, before a coding assistant calls a model API and before a desktop agent reaches a server, the device has to resolve a domain name. It doesn’t matter who paid for the subscription or whether anyone paid at all.
For instance, an organization may approve Microsoft 365 Copilot but not approve any corporate use of Anthropic or OpenAI. The network becomes a perfect point for detection and enforcement.
When You Have To Go Deeper Than The Network
While the network is a great control point for limiting use to sanctioned AI, two areas need greater depth.
One is the roaming user, whether they are working from home, traveling or getting some work done from the local coffee shop. 
The other is when approved and personal accounts overlap. For instance, if an organization allows Anthropic, then the ideal scenario is to sanction the corporate account while controlling access to a private subscription. This prevents crossing wires where data may be fed into the personal AI for corporate matters.
For both scenarios, you need a control closer to the user. That can be an endpoint agent, a managed browser extension or identity controls.
Applying The Lessons From Shadow IT
The organizations that handled shadow IT well used network data to learn what employees needed, then made the safe option easier to use than the unsafe one. The same approach works for AI.
• Inventory before policy. Turn on network logging and spend two weeks building a list of the AI services in use, by team. Expect it to be longer than you think ... much longer.
• Offer a sanctioned tool before you block. Netskope’s “Cloud and Threat Report: 2026” shows the share of generative AI users on personal apps fell from 78% to 47% in a year, while use of company-managed accounts rose. People move when you offer them a viable alternative.
• Block by risk, not by brand. Allow what you’ve approved, block unvetted and newly registered AI domains and explain each block with a link to the alternative.
• Add identity controls for approved tools, so a personal account can’t operate on the same domain as the corporate one.
• Review monthly. The AI market changes faster than an annual policy cycle.
Ten years ago, finance caught the first shadow IT and the network caught the rest. This time, finance won’t see a receipt; instead, the network is the first place to look.
