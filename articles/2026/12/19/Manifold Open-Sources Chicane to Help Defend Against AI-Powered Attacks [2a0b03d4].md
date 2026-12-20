---
id: "2a0b03d4cf0d308d"
title: "Manifold Open-Sources Chicane to Help Defend Against AI-Powered Attacks"
url: "https://manifold.security/blog/chicane-open-source-web-decoy"
link: "https://manifold.security/blog/chicane-open-source-web-decoy"
source: "Manifold"
domain: "manifold.security"
source_type: "community"
collector: "hackernews"
date: "2026-12-19T17:41:33Z"
published_date: "2026-12-19"
collected_at: "2026-12-20T13:03:02Z"
authors: ["taubek"]
language: "en"
summary: "Today, we’re releasing Chicane, a free, open-source tool that helps defend websites and APIs against AI-powered attacks. Chicane slows attackers down by giving their agents convincing decoys to explore. When a decoy answers a request, your team can see what the agent tried to read or change. The request never reaches your application.\nHow AI-powered attacks work\nAn attacker can give AI agents a…"
tags: []
orgs: ["Anthropic"]
topics: ["agents & coding", "models & research", "products & launches"]
content_source: "fulltext"
word_count: 849
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50967788"
score: 83
comments: 9
community: "Hacker News"
---

# Manifold Open-Sources Chicane to Help Defend Against AI-Powered Attacks

Manifold · taubek · 2026-12-19

Today, we’re releasing Chicane, a free, open-source tool that helps defend websites and APIs against AI-powered attacks. Chicane slows attackers down by giving their agents convincing decoys to explore. When a decoy answers a request, your team can see what the agent tried to read or change. The request never reaches your application.
How AI-powered attacks work
An attacker can give AI agents a goal and let them work out how to reach it. The agents can fan out across a site, probing different parts of it at the same time. One might look for pages meant for staff while another looks for private files.
Each agent uses the site’s replies to decide what to do next. If a page shows a list of records, the agent might open one to see what’s in it. If the site says “Changes saved”, the agent may take that as proof it can edit the record.
An agent can use a rejection to plan its next move
When a visitor tries to open a page they don’t have permission to see, your server denies access. An AI agent can use that denial as a signal to keep looking.
In December, Maryland took its unemployment benefits portal offline to protect residents’ data. Governor Wes Moore declared a state of emergency in response to what he described as coordinated, AI-driven attacks. For people filing a claim, that meant losing access to the site they depended on.
Our research on ARTEX, a framework that automates attacks, looked at the clues investigators can use to work out what happened. It also raised a practical question for us. Could we see what an agent was after without giving it access to the systems or data behind a website?
Introducing Chicane
On a road or a racetrack, a chicane is a series of tight bends that forces drivers to slow down and change direction.
We built Chicane to do much the same thing for automated attacks. Our open-source tool sits in front of your website or API and checks each request against rules you set.
When a request matches a decoy rule, Chicane can show the agent a fake page with fictional records. You can see which records it opens and what it tries to change.
Chicane can also give each visitor a unique fake key. If someone uses that key later, you can trace it back to the session that first saw it.
How Chicane works
Check a change against your application logs
In shadow mode, you choose which requests Chicane answers on behalf of your app. In one lab test, an agent tried to change data five times. We compared the messages it received with the requests in the app’s logs.
Watch the illustrated replay from our isolated test. Each tick represents a confirmation from Chicane.
What happened when we switched on the decoys?
In a separate experiment, we ran Strix, an open-source penetration testing tool, against a website with known flaws. We tried two AI models. Both found a way in while Chicane only logged requests. When we switched on the decoys and repeated the tests, neither did.
With Claude Mythos 5.2, the number of requests reaching the test site fell from 4,707 to 27. With GLM 5.3, it fell from 288 to 120. Each comparison covers one pair of runs. The models had different budgets and agents can take different routes each time. See the benchmark notes for the full comparison.
What did we learn from our experiments with live traffic?
Over seven days, Chicane checked 177,019 live requests across two subdomains and recorded 701 decoy hits.
Most hits looked like routine scanning. A single scanner can visit many decoys.
You can check a rule before it affects visitors
On a busy site, we first check which legitimate clients a rule might catch. An internal monitoring tool can visit pages that customers rarely see. Run the rule in observe mode first and check what matches over a normal week.
Chicane reads rules from YAML files, so your team can review a proposed change alongside the application code. We use the same checks for each new rule.
Chicane runs as a standalone reverse proxy or with Envoy. It also supports forward authentication with proxies such as NGINX and Traefik. Check which responses your integration supports. Keep your existing access controls and continue patching the application.
How to try Chicane
Anyone can download Chicane from GitHub under the Apache 2.0 licence. The Docker Compose demo includes a test app. Keep its logs open and compare what the app receives with the confirmations you see in the demo.
We’re also testing an optional AI reviewer for sessions that are hard to judge from one request. In our experiments, it logged its assessments in the background. Those assessments had no effect on which requests got through.
If you try Chicane, tell us where the illusion breaks. A reproducible example using fictional data helps us improve the decoy for everyone.
To see how we help security teams monitor the AI agents running inside their own organisations, talk to Manifold.
