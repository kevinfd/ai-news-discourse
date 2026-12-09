---
id: "31f4ffaf2bed2a17"
title: "Google triples Gemini Decisions API rate limits"
url: "https://thenewstack.io/gemini-decisions-limit-triples"
link: "https://thenewstack.io/gemini-decisions-limit-triples"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-08T15:38:52Z"
published_date: "2026-12-08"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Ritoban Mukherjee"]
language: "en"
summary: "After an X user complained late Friday that Tier 1 throttling on Google AI Studio had stretched his 52-second eval suite to 15 minutes, Google tripled the rate limits for its Gemini Decisions API.  \n\n On Saturday, Logan Kilpatrick , who works on Google AI Studio and the Gemini API, posted on X that he had asked his team to “triple all the rate limits.” Now Google’s rate limits page lists higher…"
tags: ["AI Models", "API Management", "Software Development"]
orgs: ["Google"]
topics: ["business & funding", "agents & coding", "products & launches"]
content_source: "summary"
word_count: 796
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Google triples Gemini Decisions API rate limits

The New Stack · Ritoban Mukherjee · 2026-12-08

After an X user complained late Friday that Tier 1 throttling on Google AI Studio had stretched his 52-second eval suite to 15 minutes, Google tripled the rate limits for its Gemini Decisions API.  

 On Saturday, Logan Kilpatrick , who works on Google AI Studio and the Gemini API, posted on X that he had asked his team to “triple all the rate limits.” Now Google’s rate limits page lists higher limits across all paid tiers for Gemini Decision 1, though this doesn’t extend to other models like Gemini Neon and Carbon , or to Antigravity .  

 Developer complains about API limits 

 Here’s how we arrived at this rapid response to a developer complaint: Nesters Kovalkovs , a fractional CRO and ecommerce developer who builds custom Shopify solutions, posted late Friday that he gets Gemini API credits through his Google AI Ultra subscription but couldn’t use them in AI Studio without making a deposit. He made a $5 deposit, which put him on Google AI Studio’s Tier 1, which throttled both his requests and token usage.  

 Ah, yes, fucking Gemini Decisions API. So I get credits for Gemini API with my AI Ultra subscription. Oh, but I can't use them in AI Studio unless I deposit at least $5. Fine. But, wait, I only get access to Tier 1, which means heavy rate limit throttling. The same eval suite… https://t.co/AbdxwD0LbS — Nesters Kovalkovs (@nestersk) December 6, 2026 

 Kovalkovs said his eval suite, which took 52 seconds to complete on TypeSafe’s rival decision-making model Jev, took 15 minutes on the Gemini Decisions API because of the throttling. He added that to qualify for Tier 2, he would need to deposit $250 and wait three days for Google’s approval. Kilpatrick replied in the thread that Google already has instant tier upgrades with no wait time, and that Decisions API limits for Tier 1 “should be very high.”  

 It’s worth noting here that Google’s official rate limits page claims that only $100 in payments, plus three days from the first successful payment, is required for Tier 2, although the rest of the issues still apply.  

 This issue was already apparent when Google launched the Decisions API on November 11. AI Studio’s usage tiers are tied to cumulative spending, and at $0.10/million input tokens, the $100 needed for Tier 2 buys roughly a billion decision tokens. This means that developers and teams paying only for the Decisions API could stay confined to Tier 1 for a really long time. Google allows Tier 1 users to file exception requests for a rate limit increase, but one developer reported on Google’s developer forum that a request had gone 10 days without a decision .  

 Google has already been working on a solution. Kilpatrick announced on Friday that Google had rolled out instant quota tier upgrades in the Gemini API and said his team was “sprinting” to offer rate limit increases to eligible users in fewer than 10 minutes. 

 Google triples rate limits for Decision 1 

 “I asked the team to triple all the rate limits,” Kilpatrick said in response to Kovalkovs’ post on Saturday, adding that updated limits “will be live tomorrow morning PST.” On Monday, The New Stack verified the limit extension on a sample Google AI Studio project. The updated API limits for the Decisions API are as follows:  

 Usage tier Requests per minute Tokens per minute Requests per day Free 200 (unchanged) 50,000 (unchanged) 10,000 (unchanged) Tier 1 4,500 (was 1,500) 3 million (was 1 million) 150,000 (was 50,000) Tier 2 15,000 (was 5,000) 12 million (was 4 million) Unlimited Tier 3 90,000 (was 15,000) 60 million (was 10 million) Unlimited 

 Tier 1 and Tier 2 rate limits have both tripled for Decision 1, whereas Tier 3 limits are now 6x the previous number. Free tier limits remain unchanged, however.  

 It seems only the Decisions API is affected for now, as rate limits remained unchanged for all other Google AI models as of writing, including Gemini 4 Neon, Carbon, Argon, and Hydrogen. The Antigravity agent’s API quota also remains the same as before.  

 A couple of caveats to note. Tier 1 users still have a $10 spending limit for every 10-minute window, though a developer maxing out the Decisions API’s 3 million tokens per minute rate limit would only spend $3 in that time. Limits also apply per project rather than per API key—that part remains unchanged.  

 While AI Studio’s updated API rate limits page shows the increased Decision 1 limits, Gemini API’s official release notes do not reference them. The New Stack has reached out to Google’s press team for confirmation and comment, but the company did not respond by publication time. 
 The post Google triples Gemini Decisions API rate limits appeared first on The New Stack .
