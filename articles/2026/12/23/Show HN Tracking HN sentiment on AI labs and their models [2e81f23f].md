---
id: "2e81f23ff368235b"
title: "Show HN: Tracking HN sentiment on AI labs and their models"
url: "https://adriankrebs.ch/hn-lab-sentiment"
link: "https://adriankrebs.ch/hn-lab-sentiment"
source: "adriankrebs.ch"
domain: "adriankrebs.ch"
source_type: "community"
collector: "hackernews"
date: "2026-12-23T17:46:50Z"
published_date: "2026-12-23"
collected_at: "2026-12-24T13:03:37Z"
authors: ["hubraumhugo"]
language: "en"
summary: "Hacker News sentiment towards AI labs\nI wanted to quantify the recent sentiment shift on Anthropic and built a simple classifier for tracking sentiment by lab and model.\nAbout the data\n- I used Kadoa (my own startup) to extract, classify, and aggregate the HN data. Under the hood it uses Jev for the classification. Jev agreed with my own labels on 92% of about 100 comments.\n- Lab scores are…"
tags: []
orgs: ["Anthropic", "Google", "Meta"]
topics: ["models & research", "products & launches"]
content_source: "fulltext"
word_count: 350
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51026332"
score: 457
comments: 212
community: "Hacker News"
---

# Show HN: Tracking HN sentiment on AI labs and their models

adriankrebs.ch · hubraumhugo · 2026-12-23

Hacker News sentiment towards AI labs
I wanted to quantify the recent sentiment shift on Anthropic and built a simple classifier for tracking sentiment by lab and model.
About the data
- I used Kadoa (my own startup) to extract, classify, and aggregate the HN data. Under the hood it uses Jev for the classification. Jev agreed with my own labels on 92% of about 100 comments.
- Lab scores are about the company, e.g. how it behaves, what it charges, who runs it. Model scores are about how positively people talk about the model. People can love Claude and be angry at Anthropic, so we can’t really compare the two.
- Lab scores use a random sample of up to 1,500 comments a month per lab (400 before 2025), or 700 a week in the weekly view. Most mentions are neutral, and they count too. Months or weeks with fewer than 200 comments are averaged with earlier ones.
- New accounts barely affect the scores. Over the last 12 weeks, about 4% of the comments came from accounts under two weeks old. Counting only accounts older than a year changes a lab’s weekly score by less than 3 points. Leaving out the five biggest threads each week usually changes it by about 2 points, but by up to 10 for Google.
- “Google” and “Meta” alone don’t count as mentions, because people bring them up for all kinds of reasons. The comment has to name something like Gemini or Llama, or mention Meta together with AI.
- Model scores cover the first 45 days after release. Models with fewer than 60 ratings don’t get a score yet, because it could easily be off by 20 points.
- The after-launch chart shows each lab’s latest models that have been out for at least a month. It uses up to 400 comments per model for every 15 days, and longer stretches when a model gets few ratings.
- Discussion volume is mentions per 1,000 stories and comments.
- In the lab charts, a dashed line end marks the current, unfinished month.
