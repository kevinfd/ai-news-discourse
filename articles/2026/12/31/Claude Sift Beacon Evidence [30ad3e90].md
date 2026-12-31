---
id: "30ad3e9051d1066c"
title: "Claude Sift Beacon Evidence"
url: "https://github.com/DavidBellamy/claude-sift-beacon-evidence"
link: "https://github.com/DavidBellamy/claude-sift-beacon-evidence"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-31T08:50:46Z"
published_date: "2026-12-31"
collected_at: "2026-12-31T13:03:24Z"
authors: ["jacquesm"]
language: "en"
summary: "You signed in with another tab or window. Reload to refresh your session.\nYou signed out in another tab or window. Reload to refresh your session.\nYou switched accounts on another tab or window. Reload to refresh your session.\nDismiss alert\nRaw Claude Desktop Cache Evidence: Sift Science (s-cdn.anthropic.com)\nUnedited Chromium Simple Cache (*_0) files extracted from macOS Claude Desktop…"
tags: []
orgs: ["Anthropic"]
topics: ["health & science"]
content_source: "fulltext"
word_count: 258
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51130170"
score: 562
comments: 211
community: "Hacker News"
---

# Claude Sift Beacon Evidence

GitHub · jacquesm · 2026-12-31

You signed in with another tab or window. Reload to refresh your session.
You signed out in another tab or window. Reload to refresh your session.
You switched accounts on another tab or window. Reload to refresh your session.
Dismiss alert
Raw Claude Desktop Cache Evidence: Sift Science (s-cdn.anthropic.com)
Unedited Chromium Simple Cache (*_0) files extracted from macOS Claude Desktop (~/Library/Application Support/Claude/Cache/Cache_Data) showing third-party fraud tracker Sift Science loaded via CNAME cloaking (s-cdn.anthropic.com → b-0.hexagon-cdn.com) and receiving plaintext private chat titles alongside account UUIDs and device fingerprints.
Context: Anthropic lists Sift on its public Subprocessor List for "Fraud and abuse detection." What these raw files demonstrate is (1) first-party CNAME cloaking behind s-cdn.anthropic.com, and (2) that Sift’s default page-view beacon received plaintext private conversation titles (including a personal health query) tied directly to a Claude account UUID, chat URL, and ~75 hardware/browser fingerprint parameters. Message body text was not in this beacon.
I chose this particular beacon file among many for illustrative purposes. This beacon file does not represent the most sensitive information of mine that was sent to Sift.
Files Included
Verify These Files Locally
# 1. Verify hashes
shasum -a 256 -c SHA256SUMS.txt
# 2. Inspect outbound URL, HTTP 200 response, and Sift Science TLS cert in the raw beacon
strings 198745b96454e578_0 | grep -E 's-cdn\.anthropic\.com|HTTP/1\.1|Sift Science|hexagon-cdn'
# 3. Decompress and inspect the cached s-cdn.anthropic.com/s.js header (FingerprintJS2 + Sift)
python3 -c 'import zlib; d=open("2fc9766c30157916_0","rb").read(); print(zlib.decompressobj(16+zlib.MAX_WBITS).decompress(d[d.find(b"\x1f\x8b\x08"):]).decode()[:600])'
Check Your Own Mac (Claude Desktop)
Anyone who has used Claude Desktop on macOS can independently check their own local cache:
