---
id: "ea0fb83cc59d7127"
title: "Anthropic wants AI agents to control physical hardware — interest was 46 times higher than expected"
url: "https://thenewstack.io/anthropic-arm-hardware-standard"
link: "https://thenewstack.io/anthropic-arm-hardware-standard"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-16T22:25:06Z"
published_date: "2026-12-16"
collected_at: "2026-12-17T13:03:29Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "Anthropic announced Wednesday that Arm is a leading co-developer of the Model Hardware Standard (MHS), extending the specification to let authorized AI agents discover and coordinate fleets of physical devices across a network without overriding device-level safety controls. \n\n Networked fleets and tiny chips \n\n Initially designed for scientific research by Anthropic and HHMI Janelia Research…"
tags: ["AI Agents", "Emerging technologies", "Hardware"]
orgs: ["Anthropic", "Amazon"]
topics: ["agents & coding", "models & research", "robotics & autonomy", "safety & ethics"]
content_source: "summary"
word_count: 529
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Anthropic wants AI agents to control physical hardware — interest was 46 times higher than expected

The New Stack · Amanda Caswell · 2026-12-16

Anthropic announced Wednesday that Arm is a leading co-developer of the Model Hardware Standard (MHS), extending the specification to let authorized AI agents discover and coordinate fleets of physical devices across a network without overriding device-level safety controls. 

 Networked fleets and tiny chips 

 Initially designed for scientific research by Anthropic and HHMI Janelia Research Campus, MHS now supports entire fleets of networked devices and low-power hardware, including temperature sensors that can communicate directly with AI agents. 

 Anthropic says it received 46 times as many requests from organizations to participate in the research preview as it originally anticipated… 

 Anthropic says it received 46 times as many requests from organizations to participate in the research preview as it originally anticipated, although the company did not disclose the baseline. 

 AI agents operate hardware 

 As Anthropic explains in its Aug. 27 research preview announcement , MHS drivers expose read and write primitives and generate reference files from natural language metadata describing device capabilities, physical characteristics, and operating limits. 

 The model-agnostic specification supports MCP , command-line interfaces, and APIs, allowing agents to generate deterministic scripts for operations that would otherwise require repeated model inference. In an early experiment, Claude automated laser alignment by writing a script based on observations of its initial adjustments. 

 Arm’s open-source Device Connect 

 Arm contributed its Apache 2.0-licensed Device Connect protocol, which supports direct device-to-device communication and can scale to thousands of networked devices through publish-subscribe messaging. Its discovery tools let agents locate equipment by capability or physical location, reducing the need to modify orchestration code as fleets expand. 

 AWS is adding native MHS support to Strands Robots, an extension of its open source Strands Agents SDK for connecting AI agents to physical devices. 

 AWS is adding native MHS support to Strands Robots, an extension of its open source Strands Agents SDK for connecting AI agents to physical devices. Universal Robots plans to incorporate agentic control into its PolyScope X software, while semiconductor manufacturers Infineon and NXP are exploring hardware and software integrations . 

 The device-level safety gap 

 Under MHS, equipment owners determine which operations an agent can request , while individual devices enforce their own safety restrictions, leaving the orchestration layer to coordinate operations across machines that share a physical workspace. 

 Running custom robot-side software, both arms operated simultaneously unless the planning agent was explicitly instructed to alternate their movements. 

 AWS illustrated this engineering challenge in a fleet orchestration demonstration that tasked two physical robotic arms with placing objects into a shared container. Running custom robot-side software, both arms operated simultaneously unless the planning agent was explicitly instructed to alternate their movements. 

 In a separate test using MHS, AWS connected a simulated robot to AWS IoT Core and verified that it rejected an unauthorized command to resume operations, and that restarting the robot required a cryptographically signed command from a human operator. 

 MHS remains in research preview ahead of a planned open source release. Neither Anthropic nor Arm disclosed the largest fleet tested under the specification or published performance benchmarks for concurrent hardware operations. 
 The post Anthropic wants AI agents to control physical hardware — interest was 46 times higher than expected appeared first on The New Stack .
