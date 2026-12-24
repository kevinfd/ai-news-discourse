---
id: "8825afb312e561da"
title: "No human or AI has collected our security bounty yet"
url: "https://blog.okturtles.org/2026/12/chelonia-bounty"
link: "https://blog.okturtles.org/2026/12/chelonia-bounty"
source: "blog.okturtles.org"
domain: "blog.okturtles.org"
source_type: "community"
collector: "hackernews"
date: "2026-12-23T18:20:05Z"
published_date: "2026-12-23"
collected_at: "2026-12-24T13:03:37Z"
authors: ["Riseed"]
language: "en"
summary: "It took eight years, but we were finally ready for the hackers.\nYears of slow toil, back when AI-written code was not a thing. I was at DEF CON 33 handing out fliers with our bounty and putting them up all over the conference center. We were offering to pay $10k if anyone could hack Shelter Protocol.\nAnd it’s a unique bounty; I don’t think it’s ever been done before or since.\nIn virtually all…"
tags: []
orgs: []
topics: []
content_source: "fulltext"
word_count: 514
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51026753"
score: 64
comments: 35
community: "Hacker News"
---

# No human or AI has collected our security bounty yet

blog.okturtles.org · Riseed · 2026-12-23

It took eight years, but we were finally ready for the hackers.
Years of slow toil, back when AI-written code was not a thing. I was at DEF CON 33 handing out fliers with our bounty and putting them up all over the conference center. We were offering to pay $10k if anyone could hack Shelter Protocol.
And it’s a unique bounty; I don’t think it’s ever been done before or since.
In virtually all bounties and hacking challenges, the “flag” is often the database contents. Once the hacker gets their hands on it, it’s game over.
That’s not how our bounty works though.
We give hackers the database for free. The entire database is completely exposed to the public online right now.
But as I explained in the last talk of Crypto Privacy Village, there’s a reason it’s a $10k bounty.
500 days and counting
The flag is a message in a Group Income chatroom on this server that contains the private key to a small amount of Bitcoin.
Use this key to sweep the Bitcoin, tell us how you did it (see “Rules” below), and the bounty is yours.
Rules
To win the bounty, you need to break Shelter Protocol / Chelonia (the first implementation) by reading the only chatroom on the bounty server.
Not:
Or any other third-party software that we might be relying on. (EDIT: however, we will take responsibility for existing bugs in third-party libraries we’ve chosen. So for example, if you find that tweetnacl is broken and use that to exfiltrate the key, we’ll cover it).
It doesn’t count if you compromise a third-party dependency we rely on (that might land you in jail).
Nor does it count if you hijack a developer’s machine to change the source. That wouldn’t be Chelonia that you are hacking in that case: it would be a fake version of it that you modified to hack it. Not much of a victory and also illegal.
The point is to hack Chelonia — not something else. If you manage to do it, follow the instructions given in the chatroom and the bounty is yours.
Part of the instructions is moving the Bitcoin using the private key that’s in the chatroom.
Anyone can see whether or not they’ve moved.
Man vs. Machine: AI Can’t Do It
We’ve had multiple people attempt this bounty with AI. We encourage this. Please try your latest frontier models on it (released or unreleased).
Today we continue to add features to Chelonia with AI assistance, but its core was hand-written, designed, and completed by man without any AI assistance.
Can the machines break it? We want to know. If not, we chalk that up as a win for all mankind.
You’ll be able to do this too
Get ready. We’re putting the finishing touches on Chelonia.
Soon, you will be able to create apps this secure too.
Apps that can withstand the world’s top hackers, whether man or machine.
Subscribe to our newsletter 👇 and follow our social media to be the first to know when Chelonia is released.
