---
id: "567f759369ca2012"
title: "You really shouldn't vibe code a newsletter app"
url: "https://buttondown.com/blog/vibe-coding-a-newsletter-app"
link: "https://buttondown.com/blog/vibe-coding-a-newsletter-app"
source: "Lobsters"
domain: "buttondown.com"
source_type: "community"
collector: "rss"
date: "2026-12-07T12:59:28Z"
published_date: "2026-12-07"
collected_at: "2026-12-07T13:04:59Z"
authors: ["buttondown.com via eaj"]
language: "en"
summary: "Comments"
tags: ["ai", "email"]
orgs: []
topics: ["agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 863
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# You really shouldn't vibe code a newsletter app

Lobsters · buttondown.com via eaj · 2026-12-07

A question I have received many times over the past six months is some variation of "Are you worried about people vibe coding their own solution instead of using Buttondown?"
I'm going to expand the scope of the question here, because I think a lot of discussion around vibe coding focuses more on the vibe and less on the coding. Or, more pointedly, more on the process than on the destination. It has always been possible to self-host your own newsletter software; it is now easier to build it yourself, if not maintain it.
Buttondown is not unique in this regard, but our space in the vast “emails” market is particularly exposed because the connective tissue is laid bare. For every tool like Buttondown or Mailchimp that offers subscriber list management and broadcast sending, there's an ESP like Mailgun or Postmark one step below that you could onboard to, which offers the pure infrastructural rails on which to send email programmatically.
But my answer is no, or at least no more than usual.
We do not think of ourselves as providing plumbing: taking raw content and shipping it off to end servers via SMTP, which is indeed commoditized and fairly easy to do. What is much trickier to do, especially at scale, is to make sure as many good emails as possible land where they should. This involves a huge amount of fractal effort, both on the outbound side (making sure the final email appears as expected in every client without tripping anything up) and on the inbound side (keeping your subscriber list clean).
To give a sense of what "fractal" means on the outbound side:
- Yahoo and AOL quietly strip any CSS declaration that uses a variable, which means an email that looks perfect in Gmail arrives at a Yahoo address with all of its spacing collapsed.
- Gmail is noticeably more likely to send an email to spam if it links to youtu.be rather than youtube.com, so we rewrite those links on the way out.
- Text pasted from a word processor carries an invisible "color: black" on every single span, which is fine right up until it renders on a dark background.
The inbound side is no different:
- Corporate security scanners click every link in an email before a human ever sees it, so we hide a link in each email that no person could click, and discount whatever else gets clicked alongside it.
- Bots will sign a burst of strangers addresses up to a newsletter in order to bury their inboxes. We watch for runs of subscribers who never confirm, and block accordingly.
- Bots cleverly use residential IP addresses to sign their requests so we cross-examine every new request with our firewall to see if we’ve seen erratic traffic from it even if the IP itself is “okay”.
We learned these things the way chefs do: practice, iteration, and burnt fingertips. But if a chef knows how to make a burger in 2016, they know how to make one in 2026; deliverability is not quite as static, with new best practices and regulations coming every year — and the influx and sophistication of spam doing the same.
What’s more, the spam problem is worse in 2026 than ever before. And the most effective facets of our firewall come not from pure technical acumen (or accumulation of cursed knowledge), but from the size of the dataset we've built up from managing so many newsletters. The hardest part of what we do well is invisible to an LLM whose goal is to replicate our app's functionality exactly.
There's also just no undo button when it comes to sending. As soon as you've sent an email, it's gone. You cannot run git revert or spam Command-Z, and the cost of failure for many users is exorbitant. One of the simplest checks in our send path is also one of the most useful: before any email goes out, we look for an email from the same newsletter with the same subject and body, and stop if we find one. It is one of fifteen checks that run before every send.
A rational reader could examine what I’ve said and conclude “ehh, but for my use case it’s not a big deal.” And they may very well be correct! All of the factors that I've discussed, and the tricky aspects of running your own newsletter service, have always existed. There have been many platforms, like Sendy, dedicated to making it easier and safer to do so. And just like with Sendy, I think it would be disingenuous for me to pretend that valid use cases don't exist.
Our average user finds our service more valuable than the equivalent amount of time and energy it would take for them to arrive at the same outcome themselves; we neither take it for granted nor take it as gospel. I am sure there are many people who have, instead of using Buttondown, turned to their own home-rolled solution; our job as a company is not to convince them otherwise, but to make sure the people who find us valuable continue to do so.
