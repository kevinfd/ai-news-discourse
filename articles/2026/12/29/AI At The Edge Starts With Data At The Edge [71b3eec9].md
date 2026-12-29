---
id: "71b3eec9d0bf4820"
title: "AI At The Edge Starts With Data At The Edge"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/29/ai-at-the-edge-starts-with-data-at-the-edge"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/29/ai-at-the-edge-starts-with-data-at-the-edge"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-29T11:15:00Z"
published_date: "2026-12-29"
collected_at: "2026-12-29T13:03:43Z"
authors: ["Gopi Duddi, Forbes Councils Member"]
language: "en"
summary: "Data must stay writable at every tier, which means active-active all the way to the edge."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: []
topics: ["agents & coding", "chips & infrastructure", "policy & regulation", "models & research"]
content_source: "fulltext"
word_count: 966
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6920a005e556e2ca0e6bb505/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# AI At The Edge Starts With Data At The Edge

Forbes · Gopi Duddi, Forbes Councils Member · 2026-12-29

Gopi Duddi is Chief Technology Officer at Couchbase, where he leads engineering for the company’s operational data platform for AI.
Some of the most demanding AI deployments are moving to point-of-sale terminals, flight decks and ships that spend days in open water. Operators there once asked whether a model could run on the device. Now they ask what the agent knows, and what it may change, when the cloud connection disappears.
Our customers answered that question before agents arrived. Cruise lines replicate shipboard data centers to shore when a link appears, and retailers keep stores selling and syncing peer to peer if someone cuts the cable. One international airline’s offline-first preflight app keeps crews working through unreliable connectivity.
Those deployments convinced me that edge AI is a data synchronization problem first and an inference problem second. Data must stay writable at every tier, which means active-active all the way to the edge. CIOs should fund edge programs in that order.
Edge spending is organized around silicon.
Most edge AI investment buys processing capacity, and forecasts rarely break out synchronization, local databases or conflict resolution. A neural processor comes with a benchmark a team can buy, measure and report, while data continuity has no number on a spec sheet. Early edge AI ran as pilots on connected networks, where fresh data was safe to assume. Production agents work in stockrooms, hangars and ship corridors where the network is slow, shared or gone for hours.
Local inference moves the compute and leaves the state behind.
Picture a mobile order at a major coffee chain. The handoff from app to point-of-sale terminal usually runs through the cloud, so when the store’s uplink fails, the barista never sees a paid order placed 20 feet away. Add an agent that suggests substitutions, applies rewards or flags payment problems. It still answers instantly, but it cannot know that a promotion ended, the reward was redeemed elsewhere or a card was flagged since the last sync. It is available, fast and wrong.
Device inference settles where computation happens. Whether the agent reasons over the right facts depends on data, from crew assignments and maintenance notes before departure to a guest preference changed an hour ago on another deck. Agent memory sharpens the problem, because an agent whose profiles and learned facts sit in a distant service loses them when the link drops, and anything it learns offline has nowhere durable to go.
Agents turn stale data into execution risk.
A classifier with an outdated answer creates a quality problem, while an agent acts by updating an order, approving a transaction or reassigning a job against a system of record. Acting on stale context leaves someone to find and unwind the result, which turns data freshness into execution risk.
Active-active has to reach the edge.
Agents also write, and an order, a reward redemption or a maintenance sign-off has to be recorded where it happens. Most architectures treat the edge as a read replica or cache that forwards writes to a central system. When the link drops, the edge rejects the write, queues it in untested application code or lets the agent act on a copy it cannot update.
Active-active means every site, from cloud region and store server to device, accepts writes and replicates them both ways, so no site is the single primary and no failover is needed. Two active cloud regions cover a regional outage. A ship at sea or a store whose router died needs the write path open on the last device in the chain.
At the coffee counter, the order lands in a local database on the phone, the register holds a copy and the two sync over the store network or Bluetooth. The barista sees it, the agent uses the last synced reward balance and the cloud catches up when the uplink returns.
Two sites can now change one record, such as a single reward redeemed at two registers. The platform needs defined merge rules and an auditable history, so outcomes are predictable and every agent action can be reconciled.
What do production edge architectures have in common?
Deployments that hold up in the field accept writes at every tier and replicate both ways. Devices sync directly, over Bluetooth when Wi-Fi fails, and sessions survive switches between cellular, Wi-Fi and local links.
Reconnection is the hardest moment, when devices that wrote locally, sometimes to the same records, must merge. Built-in conflict resolution is the price of open writes everywhere, and it belongs in the platform so no application team rebuilds it. Governance travels the same path, because policy that holds only when an agent reaches headquarters lapses for hours at a time.
Fund edge AI as a data program.
A model producing tokens offline tells a CIO little. I would ask any vendor or internal team to run the system through lost connectivity, a device restart, deliberately stale data and reconnection, with writes continuing at the edge. Each step should show what the agent did and how it reconciled. Offline duration, write availability, memory behavior at reconnect and on-device policy predict field performance better than inference speed.
Every separate system beneath an agent, whether operational store, vector index, cache or memory service, adds a data copy, a bill and a seam where policy can slip. Across thousands of sites, converging those functions on each device keeps the edge small enough to operate and secure.
I expect edge AI procurement to start looking like disaster recovery planning. Within two years, RFPs for edge agents will specify offline duration, write availability at every tier, sync recovery time and on-device policy enforcement, much as data center contracts specify availability today. The question for every CIO’s roadmap is what their agents can safely know and do when the link is gone.
