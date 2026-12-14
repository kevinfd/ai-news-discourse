---
id: "acaf445507777f42"
title: "Scraping ChatGPT, Gemini and Google AI Mode in Production: 30 Days of Success Rates"
url: "https://hackernoon.com/scraping-chatgpt-gemini-and-google-ai-mode-in-production-30-days-of-success-rates"
link: "https://hackernoon.com/scraping-chatgpt-gemini-and-google-ai-mode-in-production-30-days-of-success-rates"
source: "HackerNoon"
domain: "hackernoon.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-13T16:00:00Z"
published_date: "2026-12-13"
collected_at: "2026-12-14T13:04:52Z"
authors: []
language: "en"
summary: "Compare Bright Data, Oxylabs, and cloro across ChatGPT, Gemini, and Google AI Mode using 30 days of success rates, latency, and failure data."
tags: []
orgs: ["Google", "OpenAI"]
topics: ["products & launches"]
content_source: "fulltext"
word_count: 825
paywalled: false
image: "http://www.bing.com/th?id=ONUT.9g0BqnlFcbfMchqfCTp87g&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Scraping ChatGPT, Gemini and Google AI Mode in Production: 30 Days of Success Rates

HackerNoon · 2026-12-13

TL;DR
- We sent the same prompts to ChatGPT, Gemini and Google AI Mode through three scraping providers every day in November 2026: Bright Data, Oxylabs and cloro. Each request had one attempt and no retry.
- Oxylabs and cloro returned an answer on more than 99% of requests on all three engines, and neither had a day below 97%. Oxylabs had the best Gemini rate (99.85%).
- Bright Data returned 81.8% on ChatGPT and 82.5% on AI Mode, and its worst AI Mode day was 21%. Most of its failures were timeouts.
- Disclosure: we build cloro, so its numbers are self-reported. The method is below, so you can run the same test on your own prompts.
Why teams leave the unofficial wrappers
Most teams that need ChatGPT answers in a pipeline start with an unofficial wrapper. It drives a logged-in browser session or calls the private endpoints of the web app. It works on a laptop. In production, three things break it:
- The web app changes, and the wrapper parses nothing until someone fixes it.
- The account hits a usage limit, a login expires, or a CAPTCHA appears.
- The answer you get is the logged-in answer for one account, not what a new user sees.
The OpenAI terms of use also forbid automated extraction from the service, so a wrapper on your own account puts that account at risk. The same problems apply to Gemini and to Google AI Mode, which changes its page layout often.
The usual next step is a scraping provider that runs the browsers for you. We wanted to see how those providers hold up over a month of real traffic.
How we measured
- Period: 1 to 30 November 2026 (UTC).
- Engines: ChatGPT, Gemini and Google AI Mode.
- Prompts: the same set of about 420 prompts per engine per day, sent to all three providers.
- One attempt: no client retry on any provider. A failed request counts as failed.
- Timeouts: Bright Data and Oxylabs work asynchronously, so we poll for the result. We stop after 300 seconds for Bright Data and after 600 seconds for Oxylabs. cloro is a synchronous request.
- Success: the provider returned an answer with no error. This test does not score the quality of the answer.
- Latency: our own stopwatch, from the request to the answer, on successful requests only. The same timer runs for all three providers.
- What we left out: failures that were our fault, not the provider's. For Oxylabs, 153 requests that failed with HTTP 401 or because our own plan's quota ran out. For cloro, 81 requests that failed in our own database write or webhook after cloro had answered. No Bright Data failure came from our side.
Results
Success rate
Latency of successful requests
 
ChatGPT is the slowest engine for every provider, because the engine itself writes a long answer and often runs a web search first. On Gemini, Oxylabs and cloro have about the same median, and Oxylabs has the better 95th percentile.
What fails
We put every failed request in one of three groups.
 
 
"Other" is HTTP 400 and 429 responses, network errors, parse errors and, for Bright Data on AI Mode, a disconnected browser. The cloro rows count all of its November traffic, about 72,000 requests per engine, so they are larger than the others.
Three patterns are useful when you choose a provider:
- Slow failures cost more than fast ones. Most of Bright Data's failures were requests that had no result after 5 minutes. On a queue, each one holds a worker for the full timeout. Set your own timeout and plan for the retry.
- Failures come in bursts. Bright Data's AI Mode success fell to 21% on one day and was above 95% on others. One bad day can break a daily report, so ask a provider for its worst day, not only its average.
- The top of the market is close. Between Oxylabs and cloro, the success rates differ by less than one point on every engine. At that level, latency, the worst day and the price per request decide more than the average success rate.
What to check before you choose
- Run your own prompts for at least a week. Rates change with the engine, the country and the day.
- Count a timeout as a failure, and pick the timeout your pipeline can accept.
- Look at the worst day and the 95th percentile, not only the average.
- Check what the provider charges for a failed request, and for one that times out on your side.
- Ask for an SLA if your product shows these answers to customers.
Cloro's uptime per engine is public on the cloro status page. The method above works for any provider. To set up the same test, start from the Oxylabs ChatGPT docs and Bright Data's Web Scraper API docs.
