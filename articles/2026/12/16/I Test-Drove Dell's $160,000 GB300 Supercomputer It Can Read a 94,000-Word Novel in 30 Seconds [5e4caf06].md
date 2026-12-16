---
id: "5e4caf06782ba757"
title: "I Test-Drove Dell's $160,000 GB300 Supercomputer: It Can Read a 94,000-Word Novel in 30 Seconds"
url: "https://pcmag.com/articles/nvidia-gb300-supercomputer-hands-on-tests-dell-pro-precision"
link: "https://pcmag.com/articles/nvidia-gb300-supercomputer-hands-on-tests-dell-pro-precision"
source: "PCMag"
domain: "pcmag.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-16T13:00:00Z"
published_date: "2026-12-16"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Charles Jefferies"]
language: "en"
summary: "Built for AI developers, the Nvidia GB300-powered Pro Precision Desktop shows just how far local AI processing can go, and where consumer PCs may follow."
tags: []
orgs: ["Nvidia", "Anthropic"]
topics: ["models & research", "chips & infrastructure", "business & funding", "agents & coding"]
content_source: "fulltext"
word_count: 1634
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# I Test-Drove Dell's $160,000 GB300 Supercomputer: It Can Read a 94,000-Word Novel in 30 Seconds

PCMag · Charles Jefferies · 2026-12-16

The Dell Pro Precision Desktop with GB300 is a super-high-powered AI computer that's far from the typical hardware PCMag usually covers. It’s the equivalent of an automotive magazine getting the keys to a Formula 1 car: thrilling, for sure, but not something you’ll ever park in your garage.
Priced close to a budget-shattering $160,000 and featuring Nvidia's GB300 "superchip," it's designed to run AI models so large that they'd normally require a data center, not a desktop. So when Dell offered me the chance to remotely access this six-figure desktop and run a series of intense tests on it, I couldn't say "yes" fast enough.
The results? Undeniably impressive...and food for thought. The GB300's price severely limits its appeal: It's only for professional, well-funded AI developers, data scientists, and other organizations and personnel in need of big iron to crunch away at complex local AI models. But the machine may also be a glimpse of what's coming down the road for consumer-end AI PCs.
The Engine Bay: What Powers the GB300?
With the GB300, Nvidia pairs a 72-core "Grace" CPU and a "Blackwell Ultra" (B300) GPU over a specialized high-speed connection called NVLink. The company states that the chipset offers up to 20 times the performance of a GB10 (the chip that powers Nvidia's DGX Spark mini-AI-desktop platform) and provides a massive 748GB of memory, nearly three times the RAM in my connected GB10 cluster. Nvidia itself sells the super-system as a desktop tower called the DGX Station, but also makes the hardware available to partners like Dell, which here incorporated it into one of its Pro Precision workstation towers.
Memory is the spec that matters most for AI development, and it shaped everything about my testing. After all, the more memory a computer has, the larger the AI model you can run. Of the GB300's 748GB pool, about one-third is ultra-fast HBM3e memory on the GPU, while the remainder is standard LPDDR5X memory on the CPU. The latter is roughly 18 times slower than the former, but the entire amount can be used at once.
My test unit also had a modest Nvidia RTX Pro 2000 graphics card for video output. The 1,600-watt power supply has headroom for the flagship RTX Pro 6000 Blackwell GPU, a card that would add another 96GB of fast HBM3e memory, should you go that route.
On the chassis front, the Dell Pro Precision Desktop with GB300 uses a modified version of the Alienware Area-51 gaming desktop case, but it's a visual sleeper: There's no side window or LED lighting, and little on the outside to suggest it's anything special.
However, the inside view shows this is no ordinary computer. Dell's extensive liquid-cooling solution employs multiple copper plates and radiators. And, despite its many fans, the system is barely audible. (I saw this machine in person earlier this year, and can attest to the quiet.) So, the system was ready for my large AI model.
Dell Pro Precision Desktop with GB300
Who's Riding Shotgun? Setting Up a Giant AI Model
The GB300’s vast resources gave me the freedom to pick almost any model. Nvidia's spec page states that even a model with one trillion parameters can work on the machine. ("Parameters" are the knobs and dials that AI uses to understand your input. More of them generally means a more capable model, all else being equal.)
My passenger for the high-powered test drive was Nvidia's Nemotron 3 Ultra, a 550-billion-parameter model. It's so big that, even with some compression, it wouldn't fit entirely within the GB300's fast HBM3e memory.
But I discovered a solution. I followed a GitHub cookbook to configure the Nemotron 3 Ultra for the GB300 by moving approximately 150GB of the model from the HBM3e GPU memory into the slower CPU memory. The setup was refreshingly uneventful. A single command line loaded the model with vLLM inside a Docker container, a process I became familiar with while testing GB10 systems. Everything the model needed was isolated in its container, an ideal strategy for running multiple models on the same system without software-dependency conflicts.
Off the Line: Reading 'Pride and Prejudice' in 30 Seconds
With the model loaded, it was time for the moment of truth: What can a machine as beastly as the GB300 do? I started with a simple test to see how long the system would take to read Pride and Prejudice, a 94,000-word novel available for free online, before it could begin chatting about it. Every AI chat starts with that initial pause while the model reads and understands your input, and that pause is what I measured.
The GB300 read the 94,000 words in about half a minute, a job that would take an average person many, many hours. I tried this multiple times, and the results were consistent from run to run, as you'd expect from world-class hardware. In the chart above, you can see how many tokens were required to read Pride and Prejudice, as well as how many were consumed by reading just smaller parts.
Next, I tested how many people could use the Nemotron 3 Ultra model at one time to discuss the book. That wasn't part of my original plan, since a 550-billion-parameter model isn't ideal for multiple users. Still, I was curious just to see if the GB300 could handle it. In fact, I couldn't think of another desktop that could even attempt it.
To that end, I simulated 32 users chatting with Nemotron 3 Ultra simultaneously, each asking different, realistic questions. (I had Claude create a Python-based script that concurrently queried the model and measured its performance.) The system slowed as more users were added, but it remained usable for much longer than I expected.
With one user, the GB300 handled inputs at about eight times human reading speed, requiring more than 40 tokens per second per person. With eight users, it dropped to about twice the reading speed and consumed 10.5 tokens per second per person. At 32 users, the model was barely above reading speed, and I called that the limit. The slowdown can be explained by the Nemotron 3 Ultra not fully fitting in the GB300's HBM3e RAM, so the system increasingly shuttled data between the fast and slower memory.
The most impressive takeaway from this test wasn't the GB300's speed, but its stability. The system never crashed or failed a request, even with 32 users hammering it, holding steady through a 10-minute stress run.
Street Driving: Putting the GB300 to Some Real-World Tasks
Track performance is impressive, but a car must work on real roads, too. To that end, I put the GB300 and Nemotron 3 Ultra to work on tasks that are more relatable to everyday life.
First, I asked the Nemotron model to code a complete webpage-based Snake game. As facets of the game, I wanted arrow-key steering, a score counter, game speed that increases as your snake eats, and a modern look on a dark background. Two and a half minutes later, Nemotron served a fully functioning game that worked in my browser on the first try. The model even did things I didn't ask for, including saving the high score and adding particle effects.
Next, I tried something you wouldn't want to put into an online chatbot: personal finances. I created a fictional household packet with W-2s, a 1099, a mortgage statement, and several bills and insurance statements. I planted mistakes in several documents to see if the model would catch them: a hospital bill that didn't match an insurance statement, a duplicate pharmacy charge, and bank deposits that exceeded the amounts reported on the 1099.
One minute later, the model found all the mistakes I planted and went further, even suggesting that the standard deduction would beat itemizing by a wide margin. The model isn't a tax professional or even a dedicated tax app, but its reasoning is impressive. Best of all, all the data I provided stayed on the machine, never touching the internet.
Final Lap: The Nvidia GB300 Takes the Podium
Almost no one reading this will ever buy or use an Nvidia GB300 system, and that's fine. No one buys an F1 car to get groceries. The purpose of this hardware is to show what's possible with maximum engineering effort.
The Dell Pro Precision Desktop with GB300 delivered and then some: reading a 94,000-word novel in 30 seconds, keeping 32 users chatting with a 550-billion-parameter model without failures, and everything else I threw at it, including creating a playable game and reviewing tax forms. Running a model as large as the one I chose is almost unheard of for a desk-side computer. And I only scratched the surface of its capabilities.
Ultimately, the GB300 is for developers, researchers, and professionals such as lawyers and financial advisors whose data must stay local, as well as for anyone crunching vast numbers of tokens. For the rest of us, this machine is a preview of the future. Race car technology trickles down to the cars we drive, and running highly complex models won't always require a machine this powerful. But for now, the GB300 is the ultimate desktop AI speedster, and I’m glad I got to take the wheel.
About Our Expert
Computers are my lifelong obsession. I wrote my first laptop review in 2005 for NotebookReview.com, continued with a consistent PC-reviewing gig at Computer Shopper in 2014, and moved to PCMag in 2018. Here, I test and review the latest high-performance laptops and desktops, and sometimes a key core PC component or two. I also review enterprise computing solutions for StorageReview.
I work full-time as a technical analyst for a business software and services company. My hobbies are digital photography, fitness, two-stroke engines, and reading. I’m a graduate of the Rochester Institute of Technology.
