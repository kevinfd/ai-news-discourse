---
id: "aa1aa5ee54922696"
title: "Enterprise AI needs to learn how to wait"
url: "https://fastcompany.com/91657886/enterprise-ai-needs-to-learn-how-to-wait?partner=rss"
link: "https://fastcompany.com/91657886/enterprise-ai-needs-to-learn-how-to-wait?partner=rss"
source: "Fast Company"
domain: "fastcompany.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-21T09:00:00Z"
published_date: "2026-12-21"
collected_at: "2026-12-21T13:04:54Z"
authors: ["Enrique Dans"]
language: "en"
summary: "Imagine this situation: On a Friday afternoon, an AI agent asks a carrier to pick up a pallet of industrial components bound for Lyon, and the carrier replies that it will confirm the pickup on Monday. However, over the weekend, the customer asks for the parts to go to Lille instead, and someone goes ahead and updates the order. Then, on Monday morning, the carrier confirms the truck to Lyon. \n\n…"
tags: ["Tech"]
orgs: []
topics: ["agents & coding", "jobs & society", "models & research"]
content_source: "fulltext"
word_count: 446
paywalled: false
image: "https://images.fastcompany.com/image/upload/w_1280,q_auto,f_auto,fl_lossy/f_webp,q_auto,c_fit/wp-cms-2/2026/12/p-91657886-AI-needs-to-learn-how-to-wait.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Enterprise AI needs to learn how to wait

Fast Company · Enrique Dans · 2026-12-21

Imagine this situation: On a Friday afternoon, an AI agent asks a carrier to pick up a pallet of industrial components bound for Lyon, and the carrier replies that it will confirm the pickup on Monday. However, over the weekend, the customer asks for the parts to go to Lille instead, and someone goes ahead and updates the order. Then, on Monday morning, the carrier confirms the truck to Lyon.
My impression is that this is a better test of enterprise AI than what most demos can prove. In a demo, the carrier would have replied immediately, which is, in most cases, highly unrealistic. We call this a case of time and state drift.
What do you think is going to happen next? Well, if you happen to have experience in logistics, I guess you would ask when the order changed, whether the booking can still be modified, and how much time there is before the truck leaves. A perfectly valid confirmation can set the wrong shipment in motion.
Waiting is part of the job
Learning how to wait is important: we teach kids in pre-school to recognize it as a fact of life, so they don’t get frustrated. In corporate environments, a surprisingly large number of operations involve starting something, and then waiting for someone else. You can probably recount a lot of these cases in your daily life within a company: suppliers that need to confirm dates, customers that have to accept new terms, colleagues that have to come from vacation… No matter how fast your software works, your colleague will still come back on Tuesday.
These are facts of corporate life, and developers have been dealing with them for ages. In 1987, two authors wrote “Sagas,” a paper that proposed decomposing lengthy database transactions into smaller steps, with some actions to compensate for the steps that had already happened if the work at some point fell through. Modern workflow engines can, for instance, save a job’s progress and resume it when a required reply arrives or a timer expires. An AI system may also need to decide whether the plan still makes sense and should continue when the work resumes again.
How would I handle this? I’d design the workflow to go to sleep after sending the booking request. Then, the system keeps the order number, the version of the order the request was based on, and the reference the carrier needs to properly identify it. And when the carrier replies, an order changes or a previously set deadline takes place, it can awaken the workflow and bring it back to life. The model comes in whenever there’s something to interpret or decide.
