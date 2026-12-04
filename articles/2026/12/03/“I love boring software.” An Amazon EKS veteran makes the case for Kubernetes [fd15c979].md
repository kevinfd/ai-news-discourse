---
id: "fd15c979c3122144"
title: "“I love boring software.” An Amazon EKS veteran makes the case for Kubernetes"
url: "https://thenewstack.io/eks-kubernetes-ai-agents"
link: "https://thenewstack.io/eks-kubernetes-ai-agents"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-03T17:54:51Z"
published_date: "2026-12-03"
collected_at: "2026-12-04T13:04:28Z"
authors: ["Chris J. Preimesberger"]
language: "en"
summary: "Jesse Butler has been to about 10 KubeCons, by his count. He still likes seeing how many hands go up when someone asks who’s there for the first time. The current crop of newcomers is helping work out how to run AI agents on Kubernetes.  \n\n Butler , the principal product manager for Amazon Elastic Kubernetes Service (EKS) at AWS, has a preference for the infrastructure those agents will depend…"
tags: ["AI", "AI Agents", "Kubecon Cloudnativecon NA 2026", "Kubernetes", "Platform Engineering", "Podcast", "sponsor-amazon-web-services-aws", "Sponsored", "Video"]
orgs: ["Amazon"]
topics: ["agents & coding", "chips & infrastructure", "models & research"]
content_source: "summary"
word_count: 617
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# “I love boring software.” An Amazon EKS veteran makes the case for Kubernetes

The New Stack · Chris J. Preimesberger · 2026-12-03

Jesse Butler has been to about 10 KubeCons, by his count. He still likes seeing how many hands go up when someone asks who’s there for the first time. The current crop of newcomers is helping work out how to run AI agents on Kubernetes.  

 Butler , the principal product manager for Amazon Elastic Kubernetes Service (EKS) at AWS, has a preference for the infrastructure those agents will depend upon. “Boring is good. I love boring. I love boring software,” Butler says. 

 “Boring is good. I love boring. I love boring software.” 

 In a conversation with The New Stack’s Frederic Lardinois at the recent KubeCon + CloudNativeCon in Salt Lake City, Butler explained how Kubernetes can be predictable enough to run production workloads and flexible enough to accommodate new ones. 

 For developers using EKS, that combination means a managed platform that can draw on the same open tools and interfaces they encounter elsewhere in the Kubernetes ecosystem. 

 A stable base with room to change 

 Butler has seen the community tackle storage, then service meshes, and now the demands of running agents. Kubernetes gives teams a common place to start. Its extension mechanisms let them add capabilities as they need them. A platform team can build a standard deployment path for its developers and still choose the tools that fit its environment.  

 Butler points to Flux and Argo CD as projects that can benefit from shared standards, even when teams make different choices about GitOps tooling. 

 That flexibility has a practical limit when a workload needs resources outside its current cluster. Where’s the available GPU? Which cluster can run the job near data that has to stay in a particular jurisdiction? Butler sees capacity discovery and placement across clusters as problems providers could tackle together. He looks for emerging standards that solve a concrete problem, have several implementers behind them, and take their requirements from the people who will use them. 

 Give agents rules the platform can check 

 Lardinois asks what changes when agents help operate the platform itself. Butler says AWS started with experiments away from the customer-facing product, reviewing both the code and the constraints under which it ran. AI helps the team write code faster, he says, and a person still reviews it before it reaches production. 

 “We look at agents the same way that we look at automation,” Butler tells TNS . 

 For operational work, that means defining the context in which an agent can act and turning security rules into conditions the system can verify. An agent asked to provision a cluster has decisions to make about capacity, cost, and configuration. The platform team still owns the rules about which choices are acceptable. A cluster that comes up quickly can be an expensive kind of success if it uses the priciest machines on offer. 

 Reliability takes maintainers, too 

 Open source projects are part of what makes a managed Kubernetes platform extensible, and someone has to test them across environments. Butler notes that AWS and other providers contribute cloud credits so maintainers can run tests that might otherwise be beyond their budgets. He also describes a growing challenge from the maintainer summit.  

 As AI makes contributions easier to produce, projects need ways to help newcomers contribute and keep review queues manageable. “Open source is people, right?” Butler says. 

 Watch the full interview on The New Stack’s YouTube channel for Butler’s take on how AWS brings upstream work into EKS, what Agent Substrate and Agent Sandbox suggest about where the community is headed, and why finding the right GPU may require cross-cloud cooperation. 
 The post “I love boring software.” An Amazon EKS veteran makes the case for Kubernetes appeared first on The New Stack .
