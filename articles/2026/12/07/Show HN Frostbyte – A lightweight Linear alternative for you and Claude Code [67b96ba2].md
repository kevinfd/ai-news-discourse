---
id: "67b96ba23faf425d"
title: "Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code"
url: "https://getfrostbyte.dev?via=hn"
link: "https://getfrostbyte.dev?via=hn"
source: "Frostbyte"
domain: "getfrostbyte.dev"
source_type: "community"
collector: "hackernews"
date: "2026-12-07T23:38:36Z"
published_date: "2026-12-07"
collected_at: "2026-12-08T13:03:58Z"
authors: ["Skyfall106"]
language: "en"
summary: "Hi HN! I'm Thomas. I've been triyng to build and plan apps since I was 13 (I'm 22 now). I've tried using Trello, Notion, Linear and a few other tools, but none of them have really helped me turn my thoughts into something real. So, for the last 12 months I've been building Frostbyte to solve my own problem. Most of my code now is written by Claude or Codex. Last year, I kept my plan/vision in…"
tags: []
orgs: ["Anthropic", "xAI", "OpenAI"]
topics: ["agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 1548
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50802246"
score: 44
comments: 28
community: "Hacker News"
---

# Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code

Frostbyte · Skyfall106 · 2026-12-07

Quick Edit and Chat Connections
Connect Claude chat or ChatGPT by signing in, edit more of a task from its card, and get suggestions while you write a new task. Read more
                    
                        New
                        New 'In Review' Status
                        
                    
                    The project tracker for software built with agents
Keep ideas, bugs and releases in one plan that all your agents
read and update, so you always know where you're up to.
            
                All releases
            
            Filter
        
Search tasks
        
    
                                                    Vote counts not updating on portalVoting on the portal doesn't always update the count, and the task shows a different total.
                                                    
                                                
                                                    Add Grok support and setup guidanceConnect Grok over MCP like any other agent, with a setup page in the docs to follow.
                                                    
                                                
                                                    Dark mode for the public roadmapThe roadmap page follows the visitor's light or dark setting.
                                                    
LN
                                                
                                                    Support task completion preferences for agentsChoose whether your agent can mark tasks done or only move them to review.
                                                    
                                                
                                                    Add a project Activity pageOne page for everything that changed in the project, filterable by person and agent.
                                                    
                                                
                                                    Add plugin guidance preferencesLet each project choose how much guidance the plugin gives its agent.
                                                    
                                                
                                                    Let voters follow a requestFollow a request on the portal without voting, and hear back when it ships.
                                                    
MP
                                                
                                                    Tie bug reports to the version they were found inBug signals record the release that was live when they were reported.
                                                    
                                                
                                                    Add a cancelled state to tasksClose a task without marking it done.
                                                    
LN
                                                
Close a task without marking it done.
What's next?
What's next
1. FB-341 Vote counts not updating on portal · high-priority bug, 4 customers reported it
Next up is FB-341 “Vote counts not updating on portal”. It's a high-priority bug in v1.17 and 4 customers reported it. Starting it now.
Task start
FB-341 is In Progress
Edited votes.ts
Updated with 6 additions and 3 removals
Ran npm test -- votes
14 passed
Task complete
FB-341 is Done. Summary saved to the task.
Done. Votes now update the count on the portal straight away, and the task shows the same total.
The project tracker for software built with agents.
            Current Focus
            Fix portal voting and finish agent summaries before v1.17 ships.
        
Fixes portal vote counts and adds agent summaries to every task.
                    
                        13
                    
                    Total Tasks
                
                    
                        4
                    
                    Open
                
                    
                        3
                    
                    In Progress
                
                    
                        6
                    
                    Done
                
- done
- 3
- created
- 2
- updated
- 7
- 
		
Claude Code Decision: keep the Activity page's filters in the URL so a filtered view can be shared.
- 
		
Thomas Hamilton-Smith linked to task "Vote counts not updating on portal" from signal "Vote count doesn't change after I vote"
                        #332
                        Add a project Activity page
                        
                    
                        #329
                        Add plugin guidance preferences
                        
                    
                        #340
                        Show agent summaries on every task
                        
                    
                        #341
                        Vote counts not updating on portal
                        
                    
                        #349
                        Recount votes when two requests merge
                        
                    
                        #337
                        Show who's following a request on the task
                        
                    
                        #335
                        Unfollow a request from the email
                        
                    
Discord notifications and GitHub issue sync.
                    
                        4
                    
                    Total Tasks
                
                    
                        3
                    
                    Open
                
                    
                        0
                    
                    In Progress
                
                    
                        1
                    
                    Done
                
Embed the roadmap on your own site, and a reason whenever an agent skips a task.
                    
                        3
                    
                    Total Tasks
                
                    
                        0
                    
                    Done
                
A weekly digest email of what shipped and what's next.
Completed27
        feedback.getfrostbyte.dev
        
        
    
Brought 40 tasks over from Trello and every one of them landed with no area.
I'd love to drop our roadmap into the monthly investor update without screenshotting it.
In three sessions this week the agent moved past a task without leaving a note. Worth a reason field.
Our community lives in Discord, so a ping there would beat checking the changelog.
Reviewed4
Dismissed2
- Export the roadmap as an image I'd love to drop our roadmap into the monthly investor update without screenshotting it.
- Vote count doesn't change after I vote I voted on the dark mode request and the number stayed at 11. Refreshing didn't help.
- Discord message when a release ships Our community lives in Discord, so a ping there would beat checking the changelog.
- Embed the roadmap on our own site We'd rather show the roadmap inside our docs than send people to another site.
- Let me comment on a task I want to leave a note on a task about why I changed it, without opening another tool.
Coming up soon
- Vote counts not updating on portal Voting on the portal doesn't always update the count, and the task shows a different total. Bug fix
- Discord notifications Post to the Discord channel you choose when a release ships, with its changelog post. Feature
Being built now
- Let voters follow a request Follow a request on the portal without voting, and hear back when it ships. Feature
- Add a project Activity page One page for everything that changed in the project, filterable by person and agent. Feature
- Add plugin guidance preferences Let each project choose how much guidance the plugin gives its agent. Improvement
Recently released
- Connect Claude chat or ChatGPT by signing in Connect without a token: add the MCP URL as a custom connector, then sign in and approve access. Feature
- Comments on tasks Talk about a task where the work happens, with agent decisions in the same thread. Feature
- Assign a task to more than one person Avatars stack on the card, and assignee changes sync to linked GitHub issues. Feature
- Edit more of a task from its card Quick edit now covers the description, area and release. Improvement
What's new in Frostbyte.
Connect your agent in three steps, comment on tasks, and assign a task to more than one person. Read more
Products being built with Frostbyte
You could build your own tracker. Plenty of people do. Frostbyte is that tracker, already built and kept up for you, for free.
Claude Code and Codex sessions share one live plan and see what the others started.
Plan in Claude or ChatGPT, then build in Claude Code or Codex from the same tasks.
See what your agents finished, what's blocked and what's left before the release.
Ideas, bugs and requests go on the backlog the moment you have them. Plan them into a release when it's time to build.
See how tasks work
                                                    Recount votes when two requests mergeMerged requests keep every vote and count each voter once.
                                                    
                                                
                                                    Sync GitHub issues into SignalsNew GitHub issues arrive as signals, linked back to the issue.
                                                    
                                                
                                                    Weekly digest email
                                                    
                                                
Schedule work for this release, the next one or for later. See what's left before each one ships. Your agent checks the release before it builds anything new.
See how releases work
It picks up the next task, marks progress and records why it made each decision. Come back weeks later and it's all still on the task.
See how agents use Frostbyte
Works with Claude Code Codex Cursor Grok
or any MCP clientgetfrostbyte.dev/mcp
#346Let voters follow a request
Done
Requests from your portal or app become ready-to-build tasks that remember who asked and why. When they ship, your roadmap and changelog show it.
                                                    Dark mode for the public roadmapThe roadmap page follows the visitor's light or dark setting, so it's easy to read at night.
                                                    
LN
                                                
Your agent reads your code and fills in your areas, tasks and first release.
Read the setup guide
Free for one product, you and your agent.
No card needed, and paid plans
are flat, not per person.
Every release since v1.0 was planned and shipped here, and our coding agents work from the same plan we do.
27releases
466tasks
Anything else? Get in touch or read the docs.
For one repo and one agent, a file works well. Once you plan in Claude or ChatGPT away from the repo, run sessions side by side, or bring in people who aren't in the repo, Frostbyte gives all of them the same plan. Compare with a TODO.md
You can. Then it's a second app to host and fix whenever your agents or MCP change, and once user requests come in, you're logging them by hand. Frostbyte is kept up for you and collects requests from your portal and app.
Claude Code and Codex through plugins, Claude, ChatGPT and Grok through sign-in, Cursor in one click, and Antigravity, Windsurf, VS Code, Gemini CLI or any other MCP client with a token. See the setup guide
Yes. Free covers 1 project, 3 people and 250 tasks, with no card or time limit, and connecting your agent is free. Your first paid plan starts with a 7 day trial. See pricing
Keep code discussion in GitHub and plan releases here. On paid plans, tasks link to pull requests and move to Done when they merge, and your users post and vote without an account. Compare with GitHub Issues
Linear is a full product development system for teams. Frostbyte is a simpler plan built around a founder or small team and their agents, with a Feedback Portal included and flat pricing up to 10 people per project. Compare with Linear
No. You set the release and the priorities, or your agent does as it adds the work. When you ask what's next, it reads back your open work, led by the release and priorities you set.
Yes. Import from Linear, Jira, Trello, Notion or a spreadsheet, or ask your agent to copy your list in.
