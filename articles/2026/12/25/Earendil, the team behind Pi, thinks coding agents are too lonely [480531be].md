---
id: "480531be33c7dda3"
title: "Earendil, the team behind Pi, thinks coding agents are too lonely"
url: "https://thenewstack.io/pi-roam-agent-multiplayer"
link: "https://thenewstack.io/pi-roam-agent-multiplayer"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-25T16:16:42Z"
published_date: "2026-12-25"
collected_at: "2026-12-26T13:03:04Z"
authors: ["Ritoban Mukherjee"]
language: "en"
summary: "AI coding agents like Claude Code, Cursor, GitHub Copilot, and Codex are designed for individual developers working from a single app or terminal.  \n\n Over time, they have added collaboration features like async handoffs, version control, and shared projects — but these platforms aren’t really designed for teams of people working together on the same codebase. \n\n Earendil, the company behind the…"
tags: ["AI Agents", "Developer tools"]
orgs: ["Anthropic", "Microsoft", "Cursor"]
topics: ["agents & coding", "models & research", "products & launches"]
content_source: "summary"
word_count: 893
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Earendil, the team behind Pi, thinks coding agents are too lonely

The New Stack · Ritoban Mukherjee · 2026-12-25

AI coding agents like Claude Code, Cursor, GitHub Copilot, and Codex are designed for individual developers working from a single app or terminal.  

 Over time, they have added collaboration features like async handoffs, version control, and shared projects — but these platforms aren’t really designed for teams of people working together on the same codebase. 

 Earendil, the company behind the open-source AI coding harness Pi, says that developers need to “think outside the single player coding agent box.” 

 Earendil, the company behind the open-source AI coding harness Pi, says that developers need to “think outside the single player coding agent box.” On Monday, Dec. 21, it announced a new tool called Pi Roam, a multiplayer coding agent that lets developers collaborate on projects and files in real time. Pi already has about 129,000 stars on GitHub and parent company Earendil just wrapped up a seed funding round of $25M .  

 Pi Roam moves coding agents out of the terminal 

 Pi Roam attempts to be not just a coding agent but an agentic operating system for teams of developers, Earendil said in the announcement.  

 Almost every component, including the coding app itself, is a separate plugin. You can also instruct Pi Roam’s coding agents to code new plugins for you on demand, such as a Kanban board for coordinating work between all your Roam session participants.  

 Bringing a colleague into your Pi Roam sessions is as easy as sharing an invite link. All work gets synchronized to everyone’s screen in real time. 

 Bringing a colleague into your Pi Roam sessions is as easy as sharing an invite link. All work gets synchronized to everyone’s screen in real time. As for permissions, Roam lets you pick from four designations when inviting new collaborators to a session: Viewer, Participant, Editor, and Admin. Earendil also clarified that these designations can apply to an entire project or individual files and documents.  

 That said, the creators cautioned that Roam is not a full replacement for Pi CLI as it does not come with a good terminal interface at the moment. Earendil plans to add a terminal interface somewhere down the line, however.  

 Pi Roam is currently in public alpha with a Mac app, an experimental Windows build, and a web app that can be accessed from Linux. Armin Ronacher, one of the co-founders of Earendil, told an interviewer that the company has already deployed the tool internally, using it for things like triaging reported issues and co-developing features with team members. 

 Image credit: Earendil 

 User roles don’t restrict what agents do in a shell 

 “If the goal is to collaborate with other people, I don’t see any point in access control that can be sidestepped by asking agent to use shell tool,” a user pointed out on Hacker News .  

 “If the goal is to collaborate with other people, I don’t see any point in access control that can be sidestepped by asking agent to use shell tool.” 

 Mario Zechner, co-creator of Pi and one of the founders of Earendil, confirmed that Roam ships without sandboxing for now unlike the regular Pi harness. While user roles can restrict what agents are able to do inside Roam, that does not stop them from executing shell commands to bypass those restrictions.  

 Zechner acknowledged the issue and said that Earendil plans to add sandboxing to Roam soon through its open-source micro-VM project, Gondolin. For now, Zechner has published a quick-fix Gondolin plugin that lets users run a Roam session’s agents inside a Linux micro-VM. That way, agents can only see the folders and hosts that they’re given access to.  

 You can enable remote access with Pi Radius 

 Pi Roam operates under an open-source license and runs locally on your hardware.  

 If you plan to use Roam with an open-weight model on your local hardware, you can pick an inference server like Ollama or vLLM to expose a compatible API endpoint. You can also insert your own API keys for frontier models into Roam’s model picker, in which case model costs will be determined by that frontier lab’s usage pricing.  

 Apart from this, you’ll also need to set up your own proxy or reverse tunnel so Roam can be accessed from other devices, to enable sharing. Then you can create a shareable invite link to let other developers join an active session.  

 For those who want to skip all this hassle, Pi offers a separate service called Radius with individual memberships running $15 to $195 per month. It lets you enable secure remote access to your Roam sessions and includes free credit for access to a bunch of paid AI models.  

 Radius’ remote access feature is free for Roam users throughout the latter’s public alpha period, though there’s no official word on pricing once it’s out of alpha. Of course, you don’t actually need to use Radius to collaborate on Roam sessions. You can enable remote access through your own private tunnel and swap between models with your own API keys.  

 If you want to try Pi Roam over the holidays, I’d suggest running it on a spare machine or a dedicated VM without production credentials. Until sandboxing is up and running, don’t invite collaborators to your project unless you trust them implicitly. 
 The post Earendil, the team behind Pi, thinks coding agents are too lonely appeared first on The New Stack .
