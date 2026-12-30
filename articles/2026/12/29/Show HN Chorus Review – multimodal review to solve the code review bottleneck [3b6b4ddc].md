---
id: "3b6b4ddcb94e5e6a"
title: "Show HN: Chorus Review – multimodal review to solve the code review bottleneck"
url: "https://buildwithchorus.com/review"
link: "https://buildwithchorus.com/review"
source: "Chorus"
domain: "buildwithchorus.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-29T03:15:26Z"
published_date: "2026-12-29"
collected_at: "2026-12-30T13:03:40Z"
authors: ["arielr"]
language: "en"
summary: "Hi HN - I'm Ariel, founder at Chorus I built Chorus Review because I was frustrated by the review experience on a team of engineers using AI tools. While we were able to build fast, large PRs became nearly impossible to review. We tried stacked PRs which helped some, but still lost a lot of the initial context and reasoning around changes. We also tried spec-driven development with specs posted…"
tags: []
orgs: []
topics: ["agents & coding", "products & launches", "models & research"]
content_source: "fulltext"
word_count: 932
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51098368"
score: 74
comments: 1
community: "Hacker News"
---

# Show HN: Chorus Review – multimodal review to solve the code review bottleneck

Chorus · arielr · 2026-12-29

Chorus puts specs, architecture, live previews and verification alongside the code, so your team can review the whole change and decide what ships. Works with the agents and tools you already use.
Buyers see old vendor details for up to 15 minutes. Clear cached results as soon as a vendor changes, including results in the previous region.
7 specs, 3 other2 pull requests
Activity
PRPriya6h ago
If a vendor moves west, can buyers in the Northeast still find it?
MAMaya5h ago
I found a stale result. We need to clear the old region too.
Resolved · 2 comments
Maya marked it ready for review20h ago
Maya opened this change request1d ago
Needs review
For teams bottlenecked by code review and handovers.
One engineer can now run several coding agents at once. Each change still waits for a code review, a design check and a product sign-off, all in different tools. Chorus is a feature-level review surface that helps product, design and engineering collaborate on the same change.
Diagram: one change as a running app, a user journey, an architecture and code, with a reviewer at three of the levels.
Running app
User journey
Architecture
Code
IN
MA
JO
Review at multiple levels of abstraction
Start with the running app and go down to the code when you need to.
Diagram: a code walkthrough, a live preview, a performance profile and a UI trace each check one part of a booking, which two people then verify.
Change your dates
Garden room18 to 21 May
New total$612
Already paid−$540
Due now$72
Code walkthrough
Live preview
Performance
UI trace
VerifiedINJO
Verify agent-authored changes
See the proof behind each part of the change before you approve it.
Diagram: the work of three coding agents passes architecture, specs, performance and context checks before it is ready to merge.
ArchitectureSpecsPerformanceContext
Ready to mergeJOMA
Move fast without losing rigor
Weigh the system, the contract and the cost before you merge.
Review entire features at multiple levels of abstraction.
Start with the running app and go as deep as the question needs. You can comment on every layer.
Open the running app, box the part you mean and leave a comment. The agent replies in the thread and updates the preview.
The price screen before and after the change, split by a slider. The new one shows what is due.
Before
Garden room, 3 nights$612
Already paid−$540
Pay now
After
Garden room, 3 nights$612
Already paid−$540
Due now$72
IN
Pay $72
Before/after screenshots
Drag across the same screen on two commits to see what changed.
A diagram where the change API calls a room hold, which leads to payments and bookings. A comment sits on the hold.
Change APINew dates
Room hold10 minutes
JO
PaymentsCharge or refund
BookingsSource of truth
Architecture diagrams
See what moved in the system and question a single step.
The booking data model with three new fields, and a comment on two of them.
Booking
datesDateRangeNights the guest has now
statusStatusAdds “changing”
heldDatesDateRange?New nights on hold
heldUntilInstant?When the hold ends
JO
balanceMoneyDue or owed to guest
guestsintUnchanged
Specs
Check new fields and rules before anyone builds on them.
A walkthrough step that explains why the room is held before the charge.
2Hold the room before charging
The hold comes first, so a failed payment never leaves two guests with one room.
41async function change(b, dates) {
42 await pay(b, dates)
42 const hold = await reserve(dates)
43 await pay(b, hold)
MA
44 return confirm(b, hold)
45}
Code walkthroughs
Follow the diff in order, with the reason for each part.
Checkout times before and after the change at four loads, with a comment on the highest. Double bookings fall from 37 to 0.
Checkout p95 (ms)Baselinea37d921
JO
Double bookings370
Checkout p95 (ms)188206
Performance profiles
Compare speed before and after the change, at each load.
A canvas where picking new dates leads to a price or to a room that is taken, with comments on two of the screens.
Guest picks new dates
16171819202122
IN
Check price
New dates cost more
Due now$72
Pay $72
Room is taken
Garden room is booked18 to 21 MayJO
Dates changed
See you on 18 MayGarden room, 3 nights
Design canvases
See every screen of a flow side by side and comment on any of them.
Verify agent-authored changes.
Every change arrives with proof you can check yourself. Use the running app, follow the code with the reason for each part, compare the numbers with your baseline and replay the browser test the agent ran.
A plan of five gated actions that waits for a person. The fourth is open and shows the exact input of a feature flag rollout, with a check before and after it.
MAIN
Waiting for a person2 approvals · 5 actions ready
Merge
1
Merge booking#192github__merge_pull_request
Gated
2
Merge web#70github__merge_pull_request
Gated
3
Merge email#31github__merge_pull_request
Gated
4
Turn it on for 10% of guestsposthog__feature-flag-set-release-condition-rollout
Before: the flag is offAfter: 10% of guests have it
Gated
5
Move STAY-32 to Donelinear__save_issue
Gated
Works with your existing engineering stack.
Choose from about 200 integrations to bring issues, customer reports and metrics into review.
GitHub
GitLab
Linear
Jira
Slack
Notion
Sentry
Datadog
PostHog
Stripe
Zendesk
Grafana
Vercel
Supabase
Get started with Chorus.
The review surface is free. Start from your coding agent or from the browser. To set up the runtime, agents and governance for your team, get in touch.
Get started over MCP
Add Chorus to the coding agent you already use. You start on the review surface: your agent prepares a change request and your team reviews it there.
