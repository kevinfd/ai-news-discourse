---
id: "21dcee1dfb11407e"
title: "Meta's AI bot hit us 7,660 times in 6 days. Facebook tells such bots: keep out"
url: "https://newscompass.live/metas-ai-bot-came-to-us-7660-times-in-six-days-facebook-tells-such-bots-to-keep-out"
link: "https://newscompass.live/metas-ai-bot-came-to-us-7660-times-in-six-days-facebook-tells-such-bots-to-keep-out"
source: "NewsCompass"
domain: "newscompass.live"
source_type: "community"
collector: "hackernews"
date: "2026-12-25T15:44:32Z"
published_date: "2026-12-25"
collected_at: "2026-12-26T13:03:04Z"
authors: ["Brotikset"]
language: "en"
summary: "Between 20 and 25 December, a program called meta-externalagent asked the NewsCompass server for something 7,660 times. It went through 3,885 different addresses on our site. Meta says this crawler collects web pages for uses “such as training foundation AI models”.\nFacebook belongs to Meta too. Its own file of instructions for such programs begins with a warning: collecting data on Facebook…"
tags: []
orgs: ["Meta", "OpenAI", "Amazon", "ByteDance", "Google", "Anthropic", "Perplexity", "xAI"]
topics: ["models & research", "search & media", "robotics & autonomy"]
content_source: "fulltext"
word_count: 1395
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51050613"
score: 13
comments: 0
community: "Hacker News"
---

# Meta's AI bot hit us 7,660 times in 6 days. Facebook tells such bots: keep out

NewsCompass · Brotikset · 2026-12-25

Between 20 and 25 December, a program called meta-externalagent asked the NewsCompass server for something 7,660 times. It went through 3,885 different addresses on our site. Meta says this crawler collects web pages for uses “such as training foundation AI models”.
Facebook belongs to Meta too. Its own file of instructions for such programs begins with a warning: collecting data on Facebook “through automated means is prohibited unless you have express written permission”. Below that comes a list of AI crawlers that are told to stay away. Meta’s own is on it.
We read the same file on the sites of other companies that gather the web for artificial intelligence. Amazon, TikTok, Microsoft’s LinkedIn and X all ask AI bots to keep out of their pages. Amazon and ByteDance, the company that created TikTok, run such bots themselves, and both turned up in our logs.
The sign on the door
The file is called robots.txt. Nearly every large website has one, and anyone can read it by typing the name after the address, as in facebook.com/robots.txt. It tells automated visitors which pages they may open. It is a sign and not a lock. The internet standard that describes it says the rules “are not a form of access authorization”.
On 25 December we downloaded the files of 41 websites run by AI companies and large platforms. We looked for crawlers that are barred from the whole site. Then we fetched the 15 most important files again from a second computer on another network. All 15 were identical. In 18 of the 41 files, at least one well-known AI crawler is mentioned by name.
What Meta writes on its own sites
Meta’s guide for website owners explains that meta-externalagent crawls the web “for use cases such as training foundation AI models or improving products by indexing content directly”.
On Facebook, that bot is barred from everything except the pages for business customers. So are the crawlers of OpenAI, Anthropic, Amazon, Perplexity, ByteDance and xAI. Instagram and Threads go further: any bot that is not on their list of exceptions gets a single rule, which closes the whole site.
Four Meta services, Facebook, Instagram, Threads and WhatsApp, also carry a new line addressed to __usage_ai-training. That is not the name of a bot. Google describes it as a shared signal for training preferences and plans to support it in early 2027. On all four sites the answer is the same: no.
None of this is a reaction to the latest quarrels about AI. An archived copy of Facebook’s file from December 2024 already shut out the training crawlers of OpenAI, Anthropic, Google and Amazon. What has grown since is the list: back then it had 10 names under a complete ban, now it has 32.
Meta has no need to send a crawler to Facebook, because it already holds the data. In 2025 it announced that it would train its AI on public posts and comments by adults in the EU. The sign on the door keeps out the others.
Amazon: from four names to 99
Amazon’s crawler is called Amazonbot. What it collects “may be used to train Amazon AI models”, the company says.
Amazon.com itself now bars 99 bots by name from the entire shop, among them those of OpenAI, Google, Meta, Anthropic and Perplexity. An archived copy from 15 December 2024 names four. A copy from 20 December 2025 has 46. The British and German shops carry the same list. Many of the new names are not crawlers that collect text for training. They are assistants that open a page because a person asked them to, such as ChatGPT-User, Claude-User and Perplexity-User.
Two other Amazon sites, both built on reviews by their users, have rules of their own. IMDb closes everything to any bot it does not list, and the notice at the top forbids scraping “using automated means” without written permission. Goodreads bars OpenAI’s GPTBot and CCBot, the crawler of the Common Crawl archive. Modern Retail wrote about Amazon’s growing list in August 2025.
TikTok, LinkedIn and X
- TikTok bars 25 crawlers. One of them is Bytespider, which belongs to ByteDance, the owner of the search and news app Toutiao.
- LinkedIn, owned by Microsoft, bars 33, most of them AI crawlers. Microsoft’s news portal MSN bars 65. The file on microsoft.com itself names no AI bot at all.
- X closes the whole site to every crawler it does not mention by name, and says no to AI training. The website of xAI, which makes the Grok chatbot and like X belongs to Elon Musk’s group, asks for the opposite. Its file contains the words “ai-train=yes”.
A pattern runs through most of these files. Where a company presents itself, AI bots are welcome. Where it holds what users have written, filmed or reviewed, they usually are not.
The AI labs are milder, but not open
OpenAI’s company website lets everyone in. ChatGPT’s does not: Common Crawl, Perplexity, ByteDance’s bot and Google’s AI training are barred by name. Anthropic’s company website has no bans either, while claude.ai is closed to three OpenAI bots and to Google’s AI training. Grok lets six rival bots see its marketing pages and nothing else.
ChatGPT’s file also contains a small slip. The line meant for Perplexity-User is written with a special non-breaking hyphen in place of the ordinary one, so a program that compares the names letter by letter will not recognise itself. Perplexity’s own instructions print the name with the same odd character in one place, so perhaps it was simply copied from there.
Google is the exception among the giants. YouTube’s file does not name a single AI crawler. Google.com does list dozens of them, but keeps them out of the search results and not out of the whole site.
What the bots did on our site
Our logs go back to 19 December. These were the busiest AI crawlers in them:
- meta-externalagent (Meta): 7,660 requests
- GPTBot (OpenAI): 7,635 requests
- ClaudeBot (Anthropic): 5,672 requests
Meta’s bot received a page 6,305 times. The rest were mostly redirects and addresses that do not exist. Its busiest day was 22 December, with 3,264 requests, more than two a minute around the clock. Together the three bots downloaded about 280 megabytes. That is little for a server today, but it is paid for by the site and not by the companies that take the pages.
A bot can lie about its name, so we checked where the requests came from. All of Meta’s came from a network registered to Meta. All of OpenAI’s came from addresses on the list OpenAI publishes. Anthropic’s came from a block registered to Anthropic. Amazonbot came 13 times and Bytespider 63 times.
In the same days, 12 page views arrived with Facebook given as the previous page. Ten of those visitors identified themselves as bots. The other two came from the networks of Meta and of Amazon’s cloud. We could not find one person among them.
That needs context. NewsCompass is small and new, and hardly anyone shares our links on Facebook. Browsers and apps can also leave out where a visitor came from. A large newspaper would see other numbers.
And the bots broke no rule of ours. Our own robots.txt bars no AI crawler. They were allowed in, and they came.
If you run a website
Two lines in robots.txt are enough to tell Meta’s training crawler to stay away:
User-agent: meta-externalagent
Disallow: /
The names for the others are GPTBot, ClaudeBot, Amazonbot, CCBot, Bytespider and Google-Extended. The last one only covers Google’s AI and leaves your place in the search results alone, Google says.
There is a limit to it. Meta’s guide says that a second bot, Meta-ExternalFetcher, “may bypass robots.txt rules”, because it opens pages when a user asks for them.
People without a website have less to work with. Meta lets users in the EU object to the use of their public posts for AI training. A line in robots.txt is something only the owner of the site can write, and on Facebook the owner is Meta.
We did not ask the companies for comment before publishing on Christmas Day. All the files quoted here are public. They can change at any time, and this article describes them as they were on 25 December 2026.
