---
id: "978e83ee3de19acf"
title: "CloudBolt wants to show which Kubernetes pods run up the GPU bill"
url: "https://thenewstack.io/cloudbolt-gpu-cost-kubernetes"
link: "https://thenewstack.io/cloudbolt-gpu-cost-kubernetes"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-11-28T20:51:19Z"
published_date: "2026-11-28"
collected_at: "2026-11-29T13:03:47Z"
authors: ["Chris J. Preimesberger"]
language: "en"
summary: "A cloud bill can tell you what you spent on GPUs. It’s less helpful when finance asks which workload drove the increase, or when an engineer wants to know whether the cluster can handle another job without adding a node. A GPU can look spoken for at the device level while some of the capacity allocated to a workload goes unused.  \n\n Those are different problems to solve, even if they show up on…"
tags: ["AI", "AI Infrastructure", "FinOps", "Kubecon Cloudnativecon NA 2026", "Kubernetes", "Podcast", "Video"]
orgs: []
topics: ["chips & infrastructure", "agents & coding", "policy & regulation", "jobs & society"]
content_source: "summary"
word_count: 623
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# CloudBolt wants to show which Kubernetes pods run up the GPU bill

The New Stack · Chris J. Preimesberger · 2026-11-28

A cloud bill can tell you what you spent on GPUs. It’s less helpful when finance asks which workload drove the increase, or when an engineer wants to know whether the cluster can handle another job without adding a node. A GPU can look spoken for at the device level while some of the capacity allocated to a workload goes unused.  

 Those are different problems to solve, even if they show up on the same line item. 

 At the KubeCon + CloudNativeCon conference in Salt Lake City, The New Stack’s Matt Burns talked with CloudBolt CEO Alexander Thomson and COO Yasmin Rajabi about why growing AI infrastructure costs are getting more attention from executives and boards. 

 A question that once stayed with the infrastructure team now comes with a deadline and, quite possibly, a calendar invite from the CFO. “We have to be more efficient with what we’re spending,” Thomson told TNS. 

 Follow the cost to the pod 

 CloudBolt used KubeCon to announce GPU optimization for Kubernetes . Rajabi said the product collects pod-level usage metrics and maps them to cloud cost data at minute-level granularity. That lets platform engineers see which workloads are increasing spending, where GPU capacity goes unused, and how much power the GPUs draw. It also recommends changes, such as moving a workload to a different node type. 

 “We map that back to the cloud cost so that you have per-pod accurate GPU cost,” Rajabi said. 

 That detail changes the conversation with an application team. Instead of asking everyone to use fewer GPUs, an engineer can point to a workload and ask whether its current placement makes sense. If some jobs can run on another node type, that may free up scarce capacity for jobs that need it. 

 Our interview also covers CloudBolt’s work to trace network and storage charges to individual containers, which can help explain why the bill keeps rising even when the GPU line looks steady. 

 A cheaper cluster still has to survive Monday morning 

 Rajabi says recommendations start appearing within a few minutes of deploying CloudBolt’s agent. Teams can preview changes before enabling automation. That matters because the same cluster can have workloads sitting on spare capacity and others already under strain. Rajabi describes a capability that detects CPU pressure so a team can give a workload more resources before it runs into trouble. 

 “When the agent does something wrong, do you have the failsafes, the automatic rollbacks, the pieces in place to govern that?” 

 The stakes go up when an agent can act on those recommendations. Thomson told TNS he’d let an agent book a hotel, since he could rebook if things went sideways. A production outage offers considerably less flexibility. Rajabi framed the engineering question around what happens after a bad decision. 

 “When the agent does something wrong, do you have the failsafes, the automatic rollbacks, the pieces in place to govern that?” Rajabi said. 

 The two discuss how policies can constrain recommendations and how an audit trail can help teams see what happened as they delegate more work. The same question applies in the other direction. If an agent can provision infrastructure, who sets its budget? CloudBolt sees that as part of a broader effort to govern what agents can do, which credentials they can use, and how they can communicate. 

 Watch the full interview on The New Stack’s YouTube channel for Rajabi’s walkthrough of what platform engineers see after installing the tool, Thomson’s take on when customers start seeing a return on AI spending, and their discussion of how to reclaim capacity while keeping enough headroom for the next rush. 
 The post CloudBolt wants to show which Kubernetes pods run up the GPU bill appeared first on The New Stack .
