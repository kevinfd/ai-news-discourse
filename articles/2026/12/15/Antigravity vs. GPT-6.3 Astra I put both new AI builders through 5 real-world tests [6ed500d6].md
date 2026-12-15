---
id: "6ed500d60c59e4aa"
title: "Antigravity vs. GPT-6.3 Astra: I put both new AI builders through 5 real-world tests"
url: "https://tomsguide.com/ai/antigravity-vs-gpt-6-3-astra-i-put-both-new-ai-builders-through-5-real-world-tests"
link: "https://tomsguide.com/ai/antigravity-vs-gpt-6-3-astra-i-put-both-new-ai-builders-through-5-real-world-tests"
source: "Tom's Guide"
domain: "tomsguide.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-15T06:00:00Z"
published_date: "2026-12-15"
collected_at: "2026-12-15T13:04:41Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "null"
tags: ["AI"]
orgs: ["OpenAI", "Google"]
topics: ["products & launches", "policy & regulation", "agents & coding"]
content_source: "fulltext"
word_count: 1487
paywalled: false
image: "https://cdn.mos.cms.futurecdn.net/fZKJ2QV9TrgnSJozoNF4yW-1920-80.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Antigravity vs. GPT-6.3 Astra: I put both new AI builders through 5 real-world tests

Tom's Guide · Amanda Caswell · 2026-12-15

Antigravity vs. GPT-6.3 Astra: I put both new AI builders through 5 real-world tests
Two builders, five prompts and one very surprising verdict
You no longer need to know how to code to build your own app, create a website or even design a video game. Google's Antigravity and OpenAI's GPT-6.3 Astra are the newest models that come with a promise of turning a plain-English request into working software.
And while I saw some very impressive launch-day demos, I was much more interested in what happens when you give these tools the kind of highly specific projects you might actually want to tackle on any given day of the week without any coding experience.
That's why I gave Antigravity and GPT-6.3 Astra the same five prompts to see how well each could handle everything from building a polished app in a single attempt to debugging a game, cleaning up messy financial data, optimizing a website for mobile and adding new features without breaking existing ones. All of these prompts are an example of vibe coding and anyone can do it.
Beyond how impressive the finished product looked, I wanted to know whether each AI followed my instructions, took the time to test its own work and accurately reported what it had accomplished. Here's how each round went.
1. Interactive app build
Prompt: Build a complete, self-contained interactive personal budget and subscription tracker web app in a single HTML/JS file. Include recurring bill alerts, a visual spending breakdown chart, dark mode, and sample data pre-loaded so I can test it immediately—no external API keys or build steps required.
GPT-6.3 covered every core feature you asked for, including a budget progress bar, an interactive spending chart, recurring bill alerts, dark mode, sample data and autosave, in a file that runs offline with no setup.
Antigravity went further than the brief, adding bill alerts with Mark Paid, Undo and Snooze, three chart views, a transactions ledger, JSON and CSV export, and sample data dated relative to today, and it confirmed all of this in a live browser with zero console errors.
Winner: Antigravity wins, because it is richer and was verified in a real browser. GPT-6.3 admitted it couldn't complete visual testing and the budgeting numbers were generic. Although I prefer the visual aspects of what GPT-6.3 designed, Antigravity created a superior app.
2. Self-correction & verification
Prompt: Create a playable browser-based arcade puzzle game with keyboard and mouse controls, sound effects using the Web Audio API, a high-score tracker, and 3 escalating levels. Launch it in a local browser, test the controls and collision physics, and fix any glitches where objects clip through walls or scores fail to update.
GPT-6.3 delivered a playable sliding-orb puzzle with three levels, sound effects, particles, saved high scores and move bonuses, and it tested it in Chromium: all levels were completed, all 756 collision checks passed, and the 2,700 maximum score persisted after a reload.
Antigravity built a deeper ricochet game, Prism Breach, with switches, gates, armored cores and a moving barrier, and it tested and fixed real bugs: a restart score-farming exploit, corner clipping (0 violations over 14,400 simulated frames) and 720p overflow.
Winner: Antigravity wins because its game is richer and its live testing found and fixed real bugs. GPT-6.3's testing mostly confirmed that that things worked.
Sign up to the Tom's AI Guide weekly newsletter summing up all the biggest AI news you need to know. Plus, analysis from our AI editors and tips on how to use the latest AI tools!
3. Handling real-world data
Prompt: Take this messy folder of CSV bank exports, markdown notes, and text receipts [attach sample folder]. Find every duplicate charge, subscription price hike, and uncategorized expense, generate a clean summary report in Markdown, and build a searchable local HTML dashboard to explore the numbers.
GPT-6.3 gave a clear, user-friendly plan covering six anomaly types with confidence ratings and source references, a report, a full dashboard feature list, and a concrete file deliverables table.
Antigravity showed deeper engineering rigor, handling real-world messiness such as CSV encodings and sign conventions, overlapping exports, receipt matching tolerances, refund-aware duplicate scoring, and an ordered categorization cascade.
Winner: Antigravity wins on technical depth and realism. GPT-6.3 wins on breadth and presentation: it covers more detection types (forgotten subscriptions, missing refunds, unexpected spending) and includes audit.py and the CSV outputs.
4. Mobile-friendly website
Prompt: Create a basic recipe/portfolio webpage so it looks like a modern magazine layout. Make sure it works cleanly on both desktop and phone screens without overlapping text or horizontal scrolling, verify both screen sizes in a real browser, and fix any visual issues you find.
GPT-6.3 delivered a magazine-style recipe site with editorial typography, food photography, a featured recipe and four interactive recipe views, and it checked the layout in Chrome at four widths (1,440, 768, 390 and 320px) with no overlapping text or horizontal scrolling.
Antigravity built a fuller magazine experience with four generated photos, category filtering, a yield scaler, checkable ingredients, bookmarks, a print stylesheet and a recipe modal, and it fixed real mobile bugs (modal button wrapping, nav wrapping and scaler unit handling) at 375px and desktop.
Winner: Antigravity wins, because it offers more interactive features and a publicly viewable source. GPT-6.3 wins on responsive coverage, since it tested four widths including 320px, and its site is private and sign-in only, so I couldn't judge the design directly.
5. Feature upgrade and reliability under constraints
Prompt: Add an 'Export to PDF' and 'Undo Last Action' feature to this existing site without changing the current layout, color scheme, or local-storage format. Verify that existing saved tasks still load properly after the update.
GPT-6.3 added PDF export and undo to every recipe, and it tested in Chrome that all four recipes produced PDFs, downloads worked, and checked steps survived a reload and could be undone.
Antigravity built a dependency-free PDF generator and a 30-step undo stack with a Ctrl/Cmd+Z shortcut. It left the existing atelier_table_saved_v1 storage format unchanged and verified PDF structure, storage compatibility and phone and desktop layouts.
Winner: Antigravity wins because it kept to the "unchanged" constraint more faithfully and covered more actions with undo (saves, checklist items, yield scaling and filters). GPT-6.3 added a new session-storage system, which sits awkwardly with its claim that the local-storage format was unchanged.
Overall verdict: Antigravity wins
Antigravity won all five rounds. It built richer projects, and it tested them in a real browser. Its testing also caught real bugs, including a score-farming exploit, corner clipping and mobile layout glitches. It was also the more careful model when I asked it not to break anything. It left the existing storage format alone and extended undo to more actions.
GPT-6.3 Astra was not far behind in every round. It followed the brief closely, and it often presented its work more clearly. It also covered more ground in places. It tested the recipe site at four screen widths, including 320px, and its data-cleanup plan covered more kinds of suspicious spending. It was weaker where I asked for proof. It admitted it couldn't finish visual testing on the budget app, and its testing in the game round mostly confirmed that things worked. In the final round it added a session-storage system, which sat awkwardly with its claim that the local-storage format was unchanged.
For a more thorough builder, Antigravity seems like the best choice. GPT-6.3 Astra is still a very strong alternative and gets the job down. Both are new, and a few rounds with the same prompts don't settle which model is better overall. They do show how each one behaves and performs under real world constraints. Despite the results of this faceoff, I still plan to use both interchangeably to avoid overusing tokens with any given model. 
Let me know your thoughts on these models in the comments.
Follow Tom's Guide on Google News and add us as a preferred source to get our up-to-date news, analysis, and reviews in your feeds.
More from Tom's Guide
Amanda Caswell is the AI Editor at Tom's Guide and one of today’s leading voices in AI and technology. 
A celebrated contributor to various news outlets, her sharp insights and relatable storytelling have earned her a loyal readership. Amanda’s work has been recognized with prestigious honors, including outstanding contribution to media.
Known for her ability to bring clarity to even the most complex topics, Amanda seamlessly blends innovation and creativity, inspiring readers to embrace the power of AI and emerging technologies.
As a certified prompt engineer, she continues to push the boundaries of how humans and AI can work together.
Beyond her journalism career, Amanda is a long-distance runner and mom of three. She lives in New Jersey.
Next Badge:
More Comments/Likes Until Your Next Badge
You must confirm your public display name before commenting
Please logout and then login again, you will then be prompted to enter your display name.
