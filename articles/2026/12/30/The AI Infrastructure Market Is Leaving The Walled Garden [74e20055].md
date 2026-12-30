---
id: "74e2005566c53e5f"
title: "The AI Infrastructure Market Is Leaving The Walled Garden"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/30/the-ai-infrastructure-market-is-leaving-the-walled-garden"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/30/the-ai-infrastructure-market-is-leaving-the-walled-garden"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-30T12:00:00Z"
published_date: "2026-12-30"
collected_at: "2026-12-30T13:03:40Z"
authors: ["Ido Susan, Forbes Councils Member"]
language: "en"
summary: "The primary driver behind companies moving to open infrastructure is that the math has changed. Inference has become the main AI workload."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["AMD", "Microsoft", "Nvidia", "OpenAI", "Meta", "Intel"]
topics: ["chips & infrastructure", "models & research", "safety & ethics", "business & funding"]
content_source: "fulltext"
word_count: 831
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b33db9556dfaf0192c7f7eb/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# The AI Infrastructure Market Is Leaving The Walled Garden

Forbes · Ido Susan, Forbes Councils Member · 2026-12-30

Ido Susan, CEO and Co-founder, DriveNets.
Token economics, maturing open standards and new attention to supplier risk are pushing AI factory builders toward multi-vendor infrastructure.
For most of the AI boom, building infrastructure meant buying one vendor’s integrated stack, from chips to interconnect and software, and accepting its terms. It worked because nothing else did. I believe that era is ending, and not for ideological reasons. It’s ending because of economics.
November’s NVIDIA crisis brought supplier concentration risk into sharper focus. It highlighted how heavily some companies’ AI infrastructure plans depend on a single chip supplier. Speaking at Microsoft Ignite, Judson Althoff, CEO of Microsoft’s commercial business, said customers had already been asking for more options before the crisis and that the news “certainly had people affirm that that is a good idea.” I expect the episode to push more companies building AI factories to consider multiple silicon providers and to open their infrastructure.
But the primary driver behind companies moving to open infrastructure is that the math has changed. Inference has become the main AI workload. AMD CEO Lisa Su said that roughly 60% of global AI compute capacity will be used for inference this year. Gartner forecast that in AI-optimized cloud infrastructure, spending on inference ($23.3 billion) will surpass training ($19 billion) in 2026.
Where training can be thought of as a project; inference is a utility bill that arrives with every request. With that cost structure, the metric that matters most is cost per token. A closed system leaves you as a price-taker on every component: the accelerator, the network, the software and the roadmap.
Until recently, the trade-off was real. A single-vendor stack delivered integrated performance that a multi-vendor environment couldn’t match, so lock-in was the price of speed. But open infrastructure has caught up, and that premise is now being tested.
At its Advancing AI event in July, AMD introduced Helios, a rack-scale system built on open interconnects: UALink over Ethernet for scale-up and the open Ultra Ethernet standard for scale-out. AMD says that, in its own testing, Helios delivers an average of 10% to 15% more performance at fixed rack power and up to 30% more tokens per dollar than the competition.
OpenAI has said it planned to deploy Helios at massive scale starting toward the end of 2026 and accelerating in 2027. A growing number of buyers are no longer asking whether open can compete, but how fast they can adopt it.
NVIDIA remains the dominant incumbent, and its integrated systems are formidable. The point isn’t that one model replaces the other. For the first time, buyers have a real choice, and choice changes the economics. As recent events showed, it also changes the risk profile.
How The Network Makes The Ecosystem Real
An ecosystem is only as open as the fabric that connects it. If accelerators from different vendors can’t be tied together at scale with predictable performance, “open” is just a slide in a presentation. That’s why networking is the enabler here, not an afterthought. A GPU waiting on the network is the most expensive idle asset in the data center.
The industry is moving accordingly. The Ultra Ethernet Consortium⎯founded by AMD, Arista, Broadcom, Cisco, Eviden, HPE, Intel, Meta and Microsoft⎯published its 1.0 specification in June 2025 with interoperability across NICs, switches, optics and cables as an explicit goal.
And Dell’Oro Group reports that Ethernet switch sales in AI backend networks more than doubled in the first quarter of 2026, accounting for about two-thirds of data center switch sales in AI clusters, even as InfiniBand rebounded on NVIDIA’s Blackwell Ultra ramp.
I’ve seen this movie in telecom. When networks separated hardware from software and embraced open, disaggregated architectures, innovation moved at software speed, and costs followed. AI infrastructure is heading down the same path, only faster.
For leaders, the practical test is simple. Ask every vendor for cost per token on your own workloads, not peak specifications. Ask which components are interchangeable and what it would take to swap them. And ask whether the network is engineered as part of the architecture or ordered last. The answers will show how much of your future pricing power you have already given away.
Where We’re Headed
In my recent piece on heterogeneous AI infrastructure, I argued that the best cluster will match each workload to the best silicon. Open ecosystems are how you buy that cluster without being locked in.
My prediction: Within a few years, multi-vendor, standards-based AI infrastructure will be the default for any organization that measures itself by cost per token. Integrated single-vendor systems won’t disappear, but they’ll have to win on merit rather than on the absence of alternatives.
AI’s first act was won by whoever could deliver the most compute. The second will be won by whoever delivers the most tokens per dollar, and increasingly, no single vendor will do that alone.
Forbes Technology Council is an invitation-only community for world-class CIOs, CTOs and technology executives. Do I qualify?
