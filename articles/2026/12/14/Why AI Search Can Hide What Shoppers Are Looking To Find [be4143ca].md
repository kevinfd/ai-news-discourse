---
id: "be4143cae91692bd"
title: "Why AI Search Can Hide What Shoppers Are Looking To Find"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/14/why-ai-search-can-hide-what-shoppers-are-looking-to-find"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/14/why-ai-search-can-hide-what-shoppers-are-looking-to-find"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-14T12:30:00Z"
published_date: "2026-12-14"
collected_at: "2026-12-14T13:04:52Z"
authors: ["Srijith Ravikumar, Forbes Councils Member"]
language: "en"
summary: "For online retailers, testing your search is how you learn whether shoppers can find what they are seeking.​​"
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Amazon"]
topics: ["search & media", "models & research"]
content_source: "fulltext"
word_count: 969
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/67c785d5a7f095fc653d9829/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# Why AI Search Can Hide What Shoppers Are Looking To Find

Forbes · Srijith Ravikumar, Forbes Councils Member · 2026-12-14

Srijith Ravikumar is a Principal Engineer at Amazon building AI search and recommendation systems. Published at ACM CIKM and IP&M.
Imagine a shopper typing “dinosaur” into a home-goods store’s search box in December. They might want wall art for a child’s room, bedding, a rug or a lamp.
An AI-powered search system can read that and decide the shopper means a toy. If it passes that guess along as a hard filter, which is a rule that removes everything outside the guessed category before ranking starts, the dinosaur rugs and lamps are gone. The shopper sees a tidy page of results but has no way to know the rest existed.
For their search functions, some retailers use a language model to turn a short query into structured filters, a step called “query planning.” In a simple design, “turquoise pillows” becomes a product type of “pillow” and a color of “turquoise.” Instacart, for example, has described one such system in production.
I’ve spent more than a decade building search and recommendation systems, and this year I measured how often language models add a category the shopper never typed in a peer-reviewed study published in Information Processing and Management.
Theme queries, or queries like “dinosaur” that name a theme and no product, made up about one in eight of the queries in two public query sets I measured. To conduct the study, I gave nine language models theme queries over a public home-goods catalog released by Wayfair, then measured how many products carrying the theme a guessed category, used as a hard filter, would push out of the top 100 results. Under a prompt that told the models to be cautious, it was about half on average.
Four findings from my study can help search teams avoid filtering out what customers are looking for:
Where the guess lands decides the damage.
With a hard filter, a wrong guess becomes missing products. When the guess is one of several search paths, with the results merged before ranking, the other paths still return what it left out. Shown as a filter the shopper can remove, it becomes reversible.
In my experience, whoever builds the first version usually decides how it’s built, and their choice can stay in place for years after anyone last looked at it.
To find out how your search tool is working, map every place a model’s guess can remove products. Have engineers follow one theme query from the search box to the results page and mark each step where model output narrows the candidates.
Expect this to take longer than it sounds like it would. When several teams built the stack, nobody may own the whole path, and a filter can sit inside a service its owners think of as a ranking feature.
Prompt wording, not model size, drove the guessing.
In my research, model size didn’t predict which models guessed. Prompt wording moved the strongest models from almost never guessing to guessing on about half or more of theme queries, and one added line pulled the rate back down.
If a sentence in a prompt can change what shoppers see, a prompt edit deserves the same review and testing a code change gets.
To see if this is happening, test theme queries on your own catalog. Pull theme words from your product names, such as characters, holidays and styles, and then run them through the planner under the prompt you ship.
Count how often a category comes back. No relevance labels are needed. The hard part is agreeing on what counts as a theme. “Sectional” implies a sofa, while “Halloween” implies a theme, but the team will argue about the cases in between. Write those decisions down so the next test uses the same rules.
Common quality checks can miss the error.
A popular way to check an AI output asks whether it is supported by the retrieved results. Once a filter has run, every remaining product is a toy, so “toy” looks supported.
In my study, a widely used open-source check passed more than half of the wrong guesses. A dashboard built on that kind of check can look healthy while products disappear, and a zero-result rate stays flat because the page is full.
So, ask what your quality check compares against. A check that compares the plan with what the shopper typed can catch a category nobody has asked for. One that compares it with the results it produced can’t.
You may face some resistance because a results-based check is easier to build and its scores can look better.
Every fix trades one error for another.
A prompt line telling the model to skip the category for theme queries helped, though less on real queries than on my test words.
On messy real queries, some frontier models began dropping categories shoppers had typed. Filtering on category only when the query names a known product noun recovered about three-quarters of the lost products.
You can see how this is affecting your search capabilities by rerunning the test on every prompt change, and counting both sides: theme queries that still get a category as well as product queries that lose the one the shopper typed. A fix that improves one number can worsen the other. If people outside engineering can edit the prompt, the test has to run wherever that edit happens.
Conclusion
With this study, I didn’t measure revenue. The likely costs are a shopper who decides you don’t sell what they wanted, and a third-party seller whose product may be dropped before it can compete.
The shopper who typed “dinosaur” can’t buy a rug they never saw. Testing your search is how you find out whether they’ll see it.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
