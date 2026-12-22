---
id: "ef150eca77a1b05c"
title: "Deploying durable Kubernetes in the AI era"
url: "https://thenewstack.io/kubernetes-cluster-maintenance-nutanix"
link: "https://thenewstack.io/kubernetes-cluster-maintenance-nutanix"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-21T20:22:23Z"
published_date: "2026-12-21"
collected_at: "2026-12-22T13:03:44Z"
authors: ["Alex Wilhelm"]
language: "en"
summary: "You’ve installed Kubernetes. Now comes everything else. On The New Stack’s podcast, we sat down with Nutanix’s Paul Zerdilas Herrera to dig into why teams struggle to maintain their Kubernetes clusters, the importance of ‘pure upstream,’ and why your containers and VMs should share infrastructure. \n\n The Kubernetes add-on trap \n\n It’s easy to get Kubernetes up and running. Over time, however,…"
tags: ["Containers", "Kubernetes", "Platform Engineering", "Podcast", "sponsor-nutanix", "sponsored-podcast", "Video"]
orgs: []
topics: ["models & research", "products & launches"]
content_source: "summary"
word_count: 443
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Deploying durable Kubernetes in the AI era

The New Stack · Alex Wilhelm · 2026-12-21

You’ve installed Kubernetes. Now comes everything else. On The New Stack’s podcast, we sat down with Nutanix’s Paul Zerdilas Herrera to dig into why teams struggle to maintain their Kubernetes clusters, the importance of ‘pure upstream,’ and why your containers and VMs should share infrastructure. 

 The Kubernetes add-on trap 

 It’s easy to get Kubernetes up and running. Over time, however, teams “start adding things on top” of their Kubernetes cluster, like tools for “monitoring, for backups, for certificates, for GitOps, for security policies,” Zerdilas Herrera says. 

 What’s the problem with a few add-ons? Teams can quickly stack dozens of open-source tools on top of Kubernetes, leading to an update nightmare. Kubernetes itself gets refreshed three times each year, making the add-on update saga a recurring affair.  

 Over time, that previously healthy Kubernetes install starts to degrade. Why do teams fall into such an obvious trap? Because it’s trivial to find new tools to append to Kubernetes, Zerdilas Herrera argues.  

 The richness of the open-source world is therefore a real driver of companies discovering that they now need to test, validate, ensure compatibility with, and maintain a heterogeneous mix of software products that may not play nicely with one another atop their Kubernetes cluster. 

 Should you go it alone? 

 Does all that mean no one should go it alone with Kubernetes and instead turn to a vendor to handle the complexity?  

 Zerdilas Herrera, after admitting he works for a company that offers Kubernetes services (Nutanix Kubernetes Platform), said the answer isn’t necessarily yes.  

 “If the platform you are building is the product,” he said, “and you have a dedicated team [with] a lot of experience,” then you might want to roll your own Kubernetes instance. Everyone else might be better served with some help. 

 How should you choose a vendor if you fall into the latter camp? Pay attention to whether or not you are signing up with a provider that is ‘pure upstream,’ or not. Sticking close to vanilla helps avoid vendor lock-in, of course, which matters in today’s high-velocity technology business. 

 VMs and Kubernetes together 

 Finally, virtual machines. The rise of agents has boosted the venerable CPU, and it’s doing the same for VMs. Zerdilas Herrera reckons that companies should run VMs and Kubernetes on the same infra. Why? So that one team can manage the hardware for both – and as teams are already running Kubernetes on top of VMs, why separate them? 

 No matter where you are in your Kubernetes journey, Zerdilas Herrera has ideas for you. Hit play, and let’s have some fun! 
 The post Deploying durable Kubernetes in the AI era appeared first on The New Stack .
