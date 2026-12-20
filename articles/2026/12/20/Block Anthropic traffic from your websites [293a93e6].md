---
id: "293a93e68933a7aa"
title: "Block Anthropic traffic from your websites"
url: "https://github.com/LEXUGE/robotic"
link: "https://github.com/LEXUGE/robotic"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-20T12:37:23Z"
published_date: "2026-12-20"
collected_at: "2026-12-20T13:03:02Z"
authors: ["ashbreaker"]
language: "en"
summary: "Block known Anthropic source networks (registered ASNs and published crawler/service addresses) with nftables or Cloudflare.\nReview anthropic.nft, then load it:\nsudo nft --check --file anthropic.nft\nsudo nft --file anthropic.nft\nThis replaces only inet block_anthropic, leaving other tables intact. It\nfilters all host-input ports/protocols, including replies from blocked addresses,\nbut not…"
tags: []
orgs: ["Anthropic"]
topics: ["products & launches"]
content_source: "fulltext"
word_count: 226
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50976255"
score: 76
comments: 21
community: "Hacker News"
---

# Block Anthropic traffic from your websites

GitHub · ashbreaker · 2026-12-20

Block known Anthropic source networks (registered ASNs and published crawler/service addresses) with nftables or Cloudflare.
Review anthropic.nft, then load it:
sudo nft --check --file anthropic.nft
sudo nft --file anthropic.nft
This replaces only inet block_anthropic, leaving other tables intact. It
filters all host-input ports/protocols, including replies from blocked addresses,
but not forwarded traffic. Keep a rollback path.
For persistence, copy the file to /etc/nftables.d/anthropic.nft and add this to
your existing nftables configuration after any reset commands:
include "/etc/nftables.d/anthropic.nft"
To uninstall, remove the include and run:
sudo nft delete table inet block_anthropic
Create a WAF custom rule, paste rule-inline.txt into the Expression Editor, choose Block, and deploy. It covers all proxied hostnames in the zone unless you add a hostname condition.
Alternatively, use a reusable IP list:
- Create an account-level custom IP list named anthropic_sources.
- Import sources.csv, without a header.
- Create a WAF custom rule using rule.txt, with action Block.
CSV imports add/update entries; remove withdrawn addresses explicitly when refreshing. List quotas depend on your plan. If the inline rule exceeds Cloudflare's size limit, use the list-backed rule.
Local updates require Python 3.10+ and curl:
python3 data/update.py
Refreshes data/anthropic.json and both exports; applies no
firewall changes. Source URLs and timestamps are recorded in the JSON. Review
the diff before deploying. Use --render to regenerate from local data or
--check to check export consistency without fetching.
