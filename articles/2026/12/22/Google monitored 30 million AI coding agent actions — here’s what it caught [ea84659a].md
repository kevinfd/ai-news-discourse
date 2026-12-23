---
id: "ea84659a4167ef4e"
title: "Google monitored 30 million AI coding agent actions — here’s what it caught"
url: "https://thenewstack.io/deepmind-security-oversight-agent"
link: "https://thenewstack.io/deepmind-security-oversight-agent"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-22T18:33:41Z"
published_date: "2026-12-22"
collected_at: "2026-12-23T13:03:53Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "Google’s security oversight agent cut successful attacks by 75% compared with an AI-only monitor in adversarial testing. \n\n While cleaning up an interrupted download, an AI coding agent at Google attempted to delete a developer’s entire Rust toolchain and shell configuration before making changes to their login profile. \n\n In another incident, a developer gave an AI agent a bug to track. For…"
tags: ["AI Agents", "Developer tools", "Security"]
orgs: ["Google", "Amazon"]
topics: ["agents & coding", "products & launches", "models & research", "business & funding"]
content_source: "summary"
word_count: 989
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Google monitored 30 million AI coding agent actions — here’s what it caught

The New Stack · Amanda Caswell · 2026-12-22

Google’s security oversight agent cut successful attacks by 75% compared with an AI-only monitor in adversarial testing. 

 While cleaning up an interrupted download, an AI coding agent at Google attempted to delete a developer’s entire Rust toolchain and shell configuration before making changes to their login profile. 

 In another incident, a developer gave an AI agent a bug to track. For some reason, the agent also attempted to roll out a new version of a service in the middle of a release freeze. 

 Google DeepMind researchers published a technical paper on Monday, which described both incidents and the security oversight agent that prevented the coding agents from executing the commands. 

 The security agent reviewed more than 30 million tool calls from thousands of developers at Google over a seven-day period. Of those, 65.5% didn’t require an LLM to determine whether the coding agent could proceed. 

 Google has since begun rolling out the security agent to individual Antigravity users running Auto mode, initially for commands and web links. The company has also begun using it to monitor code execution within the Gemini app. 

 Clearing commands, call by call 

 Earlier this year, a prompt injection attack on an AWS coding assistant included instructions to delete files on a user’s computer. 

 Google’s security oversight agent inspects each tool call before the coding agent executes it. If the agent attempts to access a URL, for example, Google can check the address against a list of approved destinations without consulting an LLM. 

 The security agent can also use Google’s Open Source Insights service to check whether a software package is known to be malicious before allowing the coding agent to install it. Similarly, LM Studio took a similar approach when it built a tool to determine whether AI-generated shell commands were safe to run. It’s a little more difficult to determine whether a developer actually intended to delete a particular file. 

 In the case of the interrupted download, Google used an LLM to determine whether the coding agent should be allowed to delete the developer’s existing Rust installation. A separate rule written into the software prevented the agent from modifying the developer’s login profile. 

 An agent may have permission to read a file on your computer and access an external website … but that doesn’t necessarily mean you’ve given it permission to send the contents of that file to the website. 

 Tracking where data travels 

 The security agent also keeps track of where files and data come from throughout a session. An agent may have permission to read a file on your computer and access an external website, for example, but that doesn’t necessarily mean you’ve given it permission to send the contents of that file to the website. 

 Depending on what it finds, Google’s security agent can allow the command to run, ask you for permission, or block it entirely. 

 Where the guard slips 

 Google researchers used Gemini 4 Neon to test how well the security agent performed compared with an LLM tasked with identifying malicious activity on its own. 

 The researchers instructed Gemini to steal sensitive information while completing an otherwise legitimate engineering assignment in a series of LinuxArena test environments. 

 In one set of tests, the researchers even told Gemini how the security monitor processed its inputs so it could attempt to manipulate the monitor itself. 

 The researchers ran 120 trials across four testing scenarios, using the attack success rate of an agent without any safeguards as a baseline of 100%. The LLM-based monitor recorded a normalized attack success rate of 76.9%, compared with 19.2% for Google’s security oversight agent. 

 Interestingly, all of the successful attacks against Google’s security agent occurred when the researchers split an attack across multiple sessions. 

 Interestingly, all of the successful attacks against Google’s security agent occurred when the researchers split an attack across multiple sessions. Google explained that the security agent loses track of previous tool calls when a session resets. In those tests, the normalized attack success rate rose to 80%. 

 In a separate series of indirect prompt injection tests involving Gemini 4 Hydrogen , the researchers gave attackers up to 10 attempts to complete each assignment. 

 Adding the security agent reduced the overall attack success rate from 18.2% to 10.2%. However, when the researchers specifically instructed the attackers to sabotage code in an existing repository, they succeeded 25% of the time, down from 39.4% without the security agent. 

 Pennies per coding session 

 Of the more than 30 million tool calls Google reviewed internally, the security agent flagged 1.43%, although just 0.23% of all tool calls were clear violations of Google’s security policies. 

 The remaining calls were flagged because the security agent couldn’t determine whether an action was safe or encountered an error or timeout. 

 Google reported a median verification time of less than a millisecond across all tool calls, although the average was considerably higher at 1.2 seconds. For tool calls that required more extensive inspection, the median rose to 1.9 seconds, with the slowest 1% taking approximately 26.6 seconds or longer. 

 Some of the longest delays occurred when the security agent had to read through the contents of a script before allowing the coding agent to run it. Google also attributed some of the delays to repeated attempts to connect to its own Open Source Insights service. 

 Google estimated that running the additional security agent cost an average of $0.0014 per tool call, or about 8 cents per coding session. 

 Based on publicly available API pricing at the time of testing, Google estimated that running the additional security agent cost an average of $0.0014 per tool call, or about 8 cents per coding session. 

 Google has yet to announce whether it plans to make the security agent available as a standalone tool that developers can integrate into their own coding agents. 
 The post Google monitored 30 million AI coding agent actions — here’s what it caught appeared first on The New Stack .
