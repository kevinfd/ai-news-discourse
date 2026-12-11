---
id: "e76369c56e143c09"
title: "The 4 a.m. lesson from TensorWave’s climb past 10,000 GPUs"
url: "https://thenewstack.io/tensorwave-netbox-gpu-infrastructure"
link: "https://thenewstack.io/tensorwave-netbox-gpu-infrastructure"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-10T18:49:37Z"
published_date: "2026-12-10"
collected_at: "2026-12-11T13:04:39Z"
authors: ["Doug Sillars"]
language: "en"
summary: "In the middle of the night two years ago, TensorWave DevOps and Infrastructure manager Josh O’Brien was trying to figure out how a failed GPU pulled from its cluster had made its way back into production. He ultimately discovered that the problem came from the spreadsheet they used to track infrastructure changes –  someone had accidentally dragged the wrong row during a late-night deployment. A…"
tags: ["AI Infrastructure", "Networking", "Operations", "sponsor-netbox-labs", "Sponsored", "sponsored-post"]
orgs: []
topics: ["chips & infrastructure", "agents & coding", "models & research"]
content_source: "summary"
word_count: 919
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# The 4 a.m. lesson from TensorWave’s climb past 10,000 GPUs

The New Stack · Doug Sillars · 2026-12-10

In the middle of the night two years ago, TensorWave DevOps and Infrastructure manager Josh O’Brien was trying to figure out how a failed GPU pulled from its cluster had made its way back into production. He ultimately discovered that the problem came from the spreadsheet they used to track infrastructure changes –  someone had accidentally dragged the wrong row during a late-night deployment. A too-easy-to-make mistake in a spreadsheet. The hardware had moved, but anyone looking at the spreadsheet was working from bad information.  

 O’Brien had been brought on board to help TensorWave set up the systems and infrastructure to meet ambitious scaling goals: 3,000-10,000 GPUs in just one year.  He told that story at NetBox Evolve , the first global conference for the NetBox community, on October 13 at Kennedy Space Center in Cape Canaveral, Florida.  

 In a conversation with NetBox Labs co-founder and COO Salil Jani , O’Brien described what it took to keep up managing systems undergoing exponential growth. The company provides GPU capacity for AI training and inference, and O’Brien said it plans to significantly expand its compute capacity in 2027. 

 What broke first, and why it was always at 4 a.m. 

 “Everything. Everything at 4:00 a.m.,” O’Brien said when Jani asked what broke first. Once the hardware was on the data center floor, O’Brien and two or three colleagues could rack it, test it, and hand a cluster over to a customer in hours. Some deployments stretched into 22-hour days. Between customer moves and a steady stream of hardware returns and replacements, the team needed a way to verify that its records matched what was actually in the racks at the incredible scale and speed they’d been charged with building. 

 Why a system of record became non-negotiable 

 The team already had scripts for deploying infrastructure, but people still had to maintain the spreadsheets and move data through CSV and JSON files. Even when a script did exactly what it was supposed to, it could be working from a row someone had moved by mistake. Scaling another 10x or 100x while remaining in spreadsheets would have compounded the errors. They needed a system they could trust to check the data from start to finish, a system of record that showed not just the real-time state, but also what the intended state was and the drift in between . 

 Why NetBox, and how TensorWave cut over  

 NetBox wasn’t on TensorWave’s original list. O’Brien had previously used it in labs and proofs of concept, and he liked that carriers and other GPU cloud providers had already put it through its paces. As he put it, “a lot of the corners are rounded off.” When TensorWave brought NetBox up, one of its biggest deployments to date was due that night.  

 The team stopped using spreadsheets, spent about two hours adapting its existing scripts to the NetBox API, and ran the deployment that night. TensorWave initially ran NetBox itself, then moved to NetBox Cloud, which O’Brien said helped the team get up to speed faster. 

 The network team is also starting to use NetBox TurboBulk to load data for entire data center builds. O’Brien said those datasets can include millions of fiber paths. The team plans to keep cabling plans and port information in NetBox for its next build, and the finance team is looking at using it to track inventory. 

 NetBox and TensorWave’s customer dashboard keep different parts of the picture up to date. The dashboard tracks who owns each cluster and gives customers access to their metrics, while NetBox holds the infrastructure records: devices, cabling, ports. The team syncs data between the two. 

 AI agents in production 

 O’Brien uses AI every day, and his teams have tried agents. He’s cautious about giving them free rein in production, where a bad call could interrupt a customer’s multimillion-dollar training run. 

 He’s more interested in what an agent can do with read-only access. It could pull together the first picture of an outage or show what a proposed change would mean for a circuit, saving someone the trouble of piecing that information together across dashboards. He’d still want a person involved in deciding what to do next. 

 NetBox Labs CEO Kris Beevers agrees, “While eventually I think we’ll get to fully autonomous infrastructure, I think we’re a long way off. Networks today need clear guardrails that trigger human review. I like to think of the role of network engineers in the future as masters of intent; they set an army of agents to work, but if they’re going to deploy anything that could have a large blast radius or could cause an outage, human review is required.”  

 Lessons for teams earlier in the journey 

 O’Brien’s advice is to move infrastructure records out of spreadsheets as you scale and agree early on how you’ll identify the same asset across tools. If NetBox and the customer dashboard both have a record for a piece of hardware, giving it the same ID in both places makes those records easier to match later. 

 TensorWave joins companies like Arm, Bausch Health, JP Morgan Chase, Kaiser Permanente, and Delta Dental of Michigan in building their infrastructure operations on the NetBox Labs platform. Still tracking GPU infrastructure in spreadsheets? See how TensorWave and other AI cloud providers keep their infrastructure records accurate at scale 

 To learn more, visit NetBox Labs and follow NetBox Labs on LinkedIn . 
 The post The 4 a.m. lesson from TensorWave’s climb past 10,000 GPUs appeared first on The New Stack .
