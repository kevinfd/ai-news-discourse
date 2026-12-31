---
id: "5058d923828844a5"
title: "ByteDance patched a critical AI agent flaw six months ago. The fix never reached npm."
url: "https://thenewstack.io/bytedance-ui-tars-npm-vulnerability"
link: "https://thenewstack.io/bytedance-ui-tars-npm-vulnerability"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-30T20:16:11Z"
published_date: "2026-12-30"
collected_at: "2026-12-31T13:03:24Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "Nearly six months after ByteDance merged a security fix on GitHub , the latest versions of two MCP servers bundled with its open source AI agent UI-TARS were still serving vulnerable code on npm. \n\n The flaw carries a severity score of 10 out of 10… \n\n The flaw carries a severity score of 10 out of 10 because it allows anyone who can reach an affected server over a network to execute shell…"
tags: ["AI"]
orgs: ["ByteDance", "Anthropic", "Cursor"]
topics: ["agents & coding", "models & research"]
content_source: "summary"
word_count: 776
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# ByteDance patched a critical AI agent flaw six months ago. The fix never reached npm.

The New Stack · Amanda Caswell · 2026-12-30

Nearly six months after ByteDance merged a security fix on GitHub , the latest versions of two MCP servers bundled with its open source AI agent UI-TARS were still serving vulnerable code on npm. 

 The flaw carries a severity score of 10 out of 10… 

 The flaw carries a severity score of 10 out of 10 because it allows anyone who can reach an affected server over a network to execute shell commands or read and write files on the host all without ever getting authenticated. 

 VulnCheck disclosed the flaw in the late summer (August 27), but even since has added it to its catalog of known exploited vulnerabilities under CVE-2026-81735. Yet even by November 9, ByteDance simply archived the UI-TARS-desktop repository , which made it read-only and it never actually published the patched versions of either server to npm, according to a report published Monday by Pluto Security researchers . So it’s unclear how many of those installations exposed the servers to network traffic. 

 Further, between August 27 and December 26, the two packages racked up over 24,000 downloads on npm, including 11,481 for the command server and 12,721 for the filesystem server. Again, it’s unceratin how many of those installations exposed the servers to network traffic. 

 ByteDance did not respond to a request for comment from The New Stack by press time. 

 How localhost became accessible over the network 

 UI-TARS permits AI agents to operate a computer based on what they see on screen. Alongside its command-line agent, Agent TARS, ByteDance included several MCP servers within the same repository through which agents can access a computer’s filesystem, shell, and browser. 

 Pluto traced the vulnerability to mcp-http-server , the library the servers share to handle HTTP connections. In June 2025, a change to the library introduced :: as the default host address. The IPv6 wildcard tells the server to listen on all available network interfaces. 

 Unfortunately, anyone consulting the command server’s README, however, would have found instructions to connect their MCP client to 127.0.0.1 . Even the server’s own help text listed localhost as the default. 

 “Running commands is what this server is for. The problem is that it runs them for anyone who can connect.” 

 “Running commands is what this server is for. The problem is that it runs them for anyone who can connect,” Avishai Gonen , a researcher at Pluto Security, writes in the report. 

 As with several other MCP tools that ship without authentication by default , engineers reaching the port could call the tools directly, meaning a complete bypass of any approval mechanisms built into the agent’s client. 

 Previous attacks on Claude Code and Cursor required an attacker to trick the coding agent into acting on a malicious request. In ByteDance’s case, the attacker could dispense with the agent altogether. 

 One-line fix never shipped 

 A community contributor had already proposed a fix on May 9, which happened to be full month prior to Pluto privately alerting ByteDance of the vulnerability. The proposal included the option to require an API key for authentication. 

 On July 1, a UI-TARS maintainer merged a separate, one-line fix restoring 127.0.0.1 as the default host address. The contributor’s original pull request was still open when ByteDance archived the repository. 

 The project’s README, however, continued to direct users to npm, where neither @agent-infra/mcp-server-commands nor @agent-infra/mcp-server-filesystem had seen a release since December 15, 2025. 

 When Pluto researchers followed those instructions on Monday using the @latest tag, they got version 1.2.29 of both packages. 

 Security scanners relying on version numbers alone have no way of distinguishing the patched library from the vulnerable one. 

 ByteDance retained the same version number, 1.2.4, for the underlying mcp-http-server library after patching it in July. Security scanners relying on version numbers alone have no way of distinguishing the patched library from the vulnerable one. 

 DNS rebinding still unpatched 

 Even those who built the servers from source after ByteDance patched the code in July remain vulnerable to a second flaw, Pluto found. 

 Under certain browser and network conditions, researchers were able to use a malicious webpage to call tools on an MCP server listening only on localhost. The attack worked because the server failed to validate the Host header in incoming HTTP requests. 

 ByteDance has yet to patch the second flaw, though Pluto said the attacks reported so far involved the original authentication vulnerability. 

 Pluto recommends running the servers over standard input and output (stdio), which lets the MCP client communicate directly with the server process without opening a network port. 
 The post ByteDance patched a critical AI agent flaw six months ago. The fix never reached npm. appeared first on The New Stack .
