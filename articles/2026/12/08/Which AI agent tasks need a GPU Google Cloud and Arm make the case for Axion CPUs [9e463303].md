---
id: "9e46330342238841"
title: "Which AI agent tasks need a GPU? Google Cloud and Arm make the case for Axion CPUs"
url: "https://thenewstack.io/google-axion-cpu-agents"
link: "https://thenewstack.io/google-axion-cpu-agents"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-08T16:14:48Z"
published_date: "2026-12-08"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Chris J. Preimesberger"]
language: "en"
summary: "An AI agent can spend a surprising amount of time waiting for someone to click “Approve.” When it gets the go-ahead, it may call a model, query a service, check the result, and decide what to do next. That single request sets off several kinds of computing work. The question for developers is which parts need specialized hardware and which can run efficiently on a CPU. \n\n At the recent KubeCon +…"
tags: ["AI Agents", "AI Infrastructure", "FinOps", "Kubecon Cloudnativecon NA 2026", "Podcast", "sponsor-google", "Sponsored", "sponsored-podcast", "Video"]
orgs: ["Google"]
topics: ["agents & coding", "chips & infrastructure", "models & research", "policy & regulation"]
content_source: "summary"
word_count: 588
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Which AI agent tasks need a GPU? Google Cloud and Arm make the case for Axion CPUs

The New Stack · Chris J. Preimesberger · 2026-12-08

An AI agent can spend a surprising amount of time waiting for someone to click “Approve.” When it gets the go-ahead, it may call a model, query a service, check the result, and decide what to do next. That single request sets off several kinds of computing work. The question for developers is which parts need specialized hardware and which can run efficiently on a CPU. 

 At the recent KubeCon + CloudNativeCon conference in Salt Lake City, The New Stack’s Matt Burns talked with Bobby Allen of Google Cloud and Rani Chowdary Mandepudi of Arm about that choice. Allen compared it to staffing a restaurant: You can ask the executive chef to wash the dishes, but you may have questions when the bill arrives. 

 “Everything may not go to the GPUs or the TPUs; for example, the hardware accelerators that are specialized,” Allen told TNS. 

 Mandepudi zeroed in on the work between model calls. An agent has to track what it’s doing, manage calls to tools, and coordinate the results. Those steps give developers a reason to look at the CPU side of the infrastructure budget. Google’s Arm-based Axion processors , built on Arm Neoverse cores, are one option for that work. 

 Start with a service you can measure 

 Mandepudi suggests starting with a small, CPU-bound service – such as a stateless API – that can be tested independently. Run it on x86 and on a Google Axion VM, using a C4A or N4A instance as a candidate. Compare latency, throughput, and response time under representative load. Then look at what each run costs to deliver that level of performance. A cheaper VM loses some of its appeal if a team needs more of them to handle the same traffic. 

 “It’s just a stateless API,” Mandepudi said. 

 For teams already on Google Kubernetes Engine (GKE) , Allen points to custom compute classes as a way to specify preferred compute options. That lets platform teams try suitable workloads on Axion and expand the rollout if the results hold up. Allen recommends a canary or A/B test, and Mandepudi emphasizes picking a service that the team can move back quickly if the results fall short. 

 “You do A/B testing or canary testing or something like that,” Allen said. 

 Count the time an agent spends waiting 

 Processor choice covers one part of the bill. Mandepudi also talks about tracing a workflow to find repeated tool calls or validation steps that add cost. If the trace shows an agent running the same check repeatedly, the team has a workflow problem it can investigate alongside its choice of VM. 

 Allen points to Agent Substrate for a different kind of inefficiency. Its suspend-and-resume approach enables an agent to pause while it waits for a person and lets other work use the hardware in the meantime. It’s a practical example of how the runtime and the processor can affect the cost of the same application in different ways. A team can use the trace to ask better questions about both, including how much time goes to useful work and how much goes to waiting. 

 Watch the full interview on The New Stack’s YouTube channel for Allen and Mandepudi’s discussion of what makes a good first Axion workload, how open source projects give developers something concrete to test, and where infrastructure savings might free up budget for the next experiment. 
 The post Which AI agent tasks need a GPU? Google Cloud and Arm make the case for Axion CPUs appeared first on The New Stack .
