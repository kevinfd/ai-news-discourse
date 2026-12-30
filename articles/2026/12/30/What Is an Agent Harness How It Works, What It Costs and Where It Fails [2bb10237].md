---
id: "2bb102370004381e"
title: "What Is an Agent Harness? How It Works, What It Costs and Where It Fails"
url: "https://marktechpost.com/2026/12/30/what-is-an-agent-harness"
link: "https://marktechpost.com/2026/12/30/what-is-an-agent-harness"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-30T10:56:04Z"
published_date: "2026-12-30"
collected_at: "2026-12-30T13:03:40Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "Key Takeaways \n\n An agent harness is all the software around an AI model that lets it do work. \n\n It runs a loop: send context, get an action, check it, run it, repeat. \n\n The harness can move cost more than it moves the score, so measure both. \n\n The opening prompt alone ranged from 1,894 to 31,798 tokens across 11 coding agents. \n\n Most failures come from lost context, weak checks, loose…"
tags: ["Agentic AI", "AI Agents", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Language Model", "Large Language Model", "Machine Learning", "Staff"]
orgs: ["Anthropic", "OpenAI", "Google", "Hugging Face"]
topics: ["models & research", "agents & coding"]
content_source: "summary"
word_count: 3553
paywalled: false
image: "https://www.marktechpost.com/wp-content/uploads/2026/12/what-is-an-agent-harness-01-meaning.png"
discussion_url: null
score: null
comments: null
community: null
---

# What Is an Agent Harness? How It Works, What It Costs and Where It Fails

MarkTechPost · Asif Razzaq · 2026-12-30

Key Takeaways 

 An agent harness is all the software around an AI model that lets it do work. 

 It runs a loop: send context, get an action, check it, run it, repeat. 

 The harness can move cost more than it moves the score, so measure both. 

 The opening prompt alone ranged from 1,894 to 31,798 tokens across 11 coding agents. 

 Most failures come from lost context, weak checks, loose permissions or silent updates. 

 What an agent harness is 

 The model suggests the next step. Everything else is the harness. 

 An agent harness is the software around an AI model that turns it into an agent. The model reads text and suggests the next step. The harness decides what the model sees, runs the step, checks it and decides when to stop. 

 LangChain’s Vivek Trivedy put it in 1 short equation : agent = model + harness. In his words, “If you’re not the model, you’re the harness.” 

 Think of a ball with a lot of energy on a bare floor. It moves, but nothing guides it. Now build a track around it, with gates and a finish line. The ball is the model. The track is the harness. 

 Anthropic uses the word the same way. Its docs call Claude Code the layer around the model that provides the tools and manages the context. 

 What it is not 

 Not the model. You can often keep the harness and change the model, or the reverse. 

 Not the prompt. The system prompt is 1 part of the harness. 

 Not a test harness. In software testing, that means code that runs tests against a program. 

 Not an evaluation harness. Tools such as EleutherAI’s lm-eval run a model through benchmarks. They measure models. They don’t put them to work. 

 Not Harness Inc. That is a software delivery company. 

 The border is still debated. Hugging Face keeps 2 terms apart . There, scaffolding is what the model works from, such as its instructions and tools. The harness is the part that calls the model, handles tool calls and stops. This article uses the wider meaning, which covers both. 

 Where the term came from 

 How the term spread between November 2025 and March 2026. 

 The idea is older than the name. The current use spread in under 4 months. 

 November 26, 2025: Anthropic publishes a guide to harnesses for long-running agents . 

 January 23, 2026: OpenAI explains the loop inside the Codex harness . 

 February 5, 2026: Mitchell Hashimoto, who co-founded HashiCorp, writes about “harness engineering” . His rule: when an agent makes a mistake, change the setup so it can’t happen again. 

 February 11, 2026: OpenAI uses the same term for an internal product built by Codex . It reports about 1 million lines of code and 0 written by hand. 

 March 10, 2026: Trivedy publishes the model + harness equation. 

 Researchers followed. A source-code study of 11 systems , dated July 2026, found the same 7 parts in every one. 

 How it works: 1 task through the loop 

 1 task goes around the loop until the test passes. 

 Take a small job: “Find out why test_dates.py fails, and fix it.” The test expects 03/04/2026 to mean April 3. The code reads it as March 4. 

 Build the context. The harness joins its system prompt, the tool list, your project notes and your request. 

 Call the model. The model replies with a tool call, such as “run the tests”. 

 Check permission. The harness compares the command with its rules. It allows it, blocks it or asks you. 

 Run the tool. The command runs, ideally inside a sandbox. A sandbox is a closed-off space that limits damage. 

 Return the result. The harness adds the failed test’s output to the conversation and calls the model again. 

 Repeat. The model reads the file, edits 1 line and runs the test again. 

 Stop. The test passes and the model writes a final message. The harness hands control back to you. 

 The model never touched your computer. It only asked. The harness did every action. 

 OpenAI describes the same cycle in Codex . The loop ends when the model stops asking for tools and writes a message instead. 

 A harness in 32 lines 

 This is a real, tiny harness. It uses the bash tool and result format from Anthropic’s docs. 

 import subprocess
import anthropic

client = anthropic.Anthropic()
ALLOWED = ("ls", "cat", "grep", "python -m pytest") # permission rule
MAX_STEPS = 20 # stop rule

def run_tool(command):
 if not command.startswith(ALLOWED) or any(c in command for c in ";&|`$><\n"):
 return "Blocked: this command is not on the allowlist.", True
 p = subprocess.run(command, shell=True, capture_output=True, text=True, timeout=60)
 return (p.stdout + p.stderr)[-8000:] or "(no output)", p.returncode != 0

messages = [{"role": "user", "content": "Find out why test_dates.py fails."}]

for step in range(MAX_STEPS):
 reply = client.messages.create(
 model="claude-opus-5-6",
 max_tokens=2048,
 tools=[{"type": "bash_20250124", "name": "bash"}],
 messages=messages,
 )
 messages.append({"role": "assistant", "content": reply.content})
 if reply.stop_reason != "tool_use":
 break
 results = []
 for block in reply.content:
 if block.type == "tool_use":
 text, failed = run_tool(block.input.get("command", ""))
 results.append({"type": "tool_result", "tool_use_id": block.id,
 "content": text, "is_error": failed})
 messages.append({"role": "user", "content": results}) 

 It has a loop, 1 tool, a permission rule, an output limit and a stop rule. We tested its logic with a stand-in for the API, not with a live model. It has no sandbox, so run it only in a container. Even an allowed test command executes whatever the test file contains. 

 A real product needs much more. That is what the next section covers. 

 What is inside a harness 

 The 7 parts of a harness, from a source-code study of 11 systems. 

 The 11-system study names 7 subsystems. It covers Claude Code, Codex CLI, Gemini CLI, OpenCode, Pi, OpenHands, Aider and 4 more. Here is each one, with the failing test as the example. 

 Part What it does In our example Agent loop Alternates model calls and actions, and decides when to stop Keeps going until the test passes Model connection Talks to the provider and manages caching Sends each request to the model Tools Defines what the agent can do Read, edit, run tests Memory and context Decides what the model sees and keeps Trims a long test log Safety and permissions Allows, asks or blocks, and isolates Blocks a delete command Orchestration Starts and manages helper agents Not needed for a small fix Extensions Adds skills, hooks, plugins and MCP servers Runs a code formatter after each edit 

 Size varies a lot. The study says Mini-SWE-Agent covers all 7 parts in roughly 100 lines. Codex has about 1.1 million lines of Rust. The authors warn that line counts are approximate. 

 2 parts deserve a closer look. 

 Context: what the model sees 

 A model has no memory between calls. The harness must send everything again each time. The context window is the most text a model can read in 1 call. Long jobs fill it. 

 So harnesses compact. Compaction replaces old conversation with a shorter summary. Claude Code does this automatically, and its docs warn that early instructions can get lost . We cover the details in context engineering inside the harness . 

 Permissions: what the model may do 

 Harnesses usually offer several levels. Claude Code has 4 main modes : plan, manual, accept edits and auto. In auto mode, a classifier reviews most actions and blocks risky ones. 

 Not every harness checks. Pi has no built-in permission system . It runs with your own user rights, so you must add isolation. 

 Main types of harness 

 Pick the type by the job you need done. 

 The labels are ours, and products can fit more than 1. 

 Coding harness. It works in a code project. Examples: Claude Code, Codex CLI, OpenCode, Droid. 

 General assistant. It handles files, messages and daily tasks. Examples: OpenClaw, Hermes Agent, Goose. 

 Hosted harness. The vendor runs the loop for you. OpenAI’s Agents API offers the Codex harness this way. 

 Kit. You get a working harness to shape in code. Examples: Strands harness , Deep Agents, Claude Agent SDK. 

 Meta-harness. It runs other harnesses. Databricks’ Omnigent connects Claude Code, Codex and Pi. 

 There is also a split in size. Thin harnesses give the model a few tools and trust it. Pi’s README lists 4 tools : read, write, edit and bash. Thick harnesses add planning, helpers and many tools. The study counts 43 typed tools in a Claude Code snapshot from March 2026. 

 What a harness costs 

 The opening prompt is only the first cost. Chart: TestDino, October 2026. 

 Many harnesses are free to install. You pay in tokens, and the harness decides how many. 

 Cost 1: the opening prompt 

 Before it reads your request, the model reads the harness’s instructions and tool list. TestDino measured 11 coding agents on October 8, 2026. The task was to reply with 1 word. 

 Agent Tokens in the first call Kiro CLI 31,798 (its own estimate) Claude Code 31,480 Copilot CLI 17,059 Codex CLI 14,768 OpenCode 13,437 Cline CLI 5,382 Pi 1,894 

 These are 7 of the 11. Each agent used its own default model, so the counts come from different tokenizers. Treat small gaps as ties. 

 Tool lists are often the largest part. Systima’s July test put Claude Code’s first request at about 32,800 tokens. About 24,000 of those described its 27 tools. 

 Cost 2: the growing conversation 

 Each step sends the whole history again. OpenAI notes that the total data sent grows quadratically . Double the steps, and the resent history grows about 4 times. 

 Prompt caching fixes most of this. The provider remembers the part of the prompt that hasn’t changed and charges less for it. Claude Opus 5.6 costs $4 per 1M input tokens, but $0.20 for cached ones . Writing to the 5-minute cache costs $5. 

 Here is an illustrative 40-step job. It starts at 30,000 tokens and adds 2,000 per step. 

 Tokens sent Input cost No caching 2,760,000 $11.04 Perfect caching 2,760,000 $1.07 

 That is about 10 times cheaper for the same work. Output tokens are extra in both cases. 

 Caching breaks easily. A cache hit needs an exact match from the start of the prompt. Changing the tools, the model or the sandbox settings can cause a miss . A good harness adds new messages at the end and leaves the start alone. 

 Cost 3: helper agents 

 Helpers keep the main context clean, but each one reads its own prompt. In 1 small Systima test, 2 helpers used 513,000 tokens . Doing the job directly used 121,000. That is 4.2 times more. 

 A bigger prompt can still pay off 

 Don’t choose on the first call alone. In 1 Systima task, Claude Code sent several tool calls at once and needed 3 requests. OpenCode needed 9, plus 1 for a title. The totals were close: about 121,000 and 132,000 tokens. With a newer model, that advantage disappeared. 

 Same model, different harness 

 Best and worst harness for 4 of the 10 models in Harness-Bench. 

 Does the harness change the result? Yes, but studies disagree about how much. 

 Evidence that it matters a lot 

 Harness-Bench ran 7 harnesses with 10 models on everyday work tasks. This is each model’s best and worst average score. 

 Model Best harness Worst harness Gap GPT-5.6 Sol OpenClaw, 73.1 Nanobot, 66.5 6.6 GLM-5.3 OpenCode, 70.3 Nanobot, 61.8 8.5 Kimi-K3 OpenCode, 69.5 Claude Code, 60.0 9.5 Qwen3.8-27B OpenCode, 65.1 Goose, 25.9 39.2 

 2 lessons stand out. No harness won for every model. And the largest gap belongs to a small open model. For the other 9 models, the gap was under 10 points. Goose with Qwen called tools that didn’t exist 69 times across 33 tasks. Each combination ran once, so small gaps may be noise. 

 An ICML 2026 workshop paper looked at Terminal-Bench 2.0. It found that picking the best harness helped about as much as picking the best model. 

 Evidence that it matters less 

 A 300-run study compared Goose, OpenCode and OpenHands with 2 models. Pass rates moved by only 0 to 8 points. With 50 tasks per setup, most of that is within noise. 

 It also reported a 40x gap in tokens per solved task. We would be careful with that number. By our math, Goose’s totals work out to about 550 to 750 tokens per turn. That is less than the first call of any agent TestDino measured. The authors themselves list different token accounting as a possible cause. 

 A September paper tested machine learning research tasks. A minimal harness earned a medal in 62.5% of competitions with GLM 5.2. The best of the more complex ones reached 47.1%. The authors conclude that elaborate harnesses add little around strong models. 

 What the leaderboard shows 

 This is the top of Terminal-Bench 4.1 , as read on December 29, 2026. It has 66 hard command-line tasks. 

 Harness and model Tasks solved Cost of the full run GitHub Copilot, Copilot Fusion 71.2% ± 2.9 $2,000 Claude Code, Opus 5.6 70.3% ± 2.3 $3,700 Claude Code, Sonnet 5.6 69.4% ± 2.7 $1,700 Codex, GPT-6.3 Astra 68.2% ± 2.1 $1,700 

 The error margins overlap, so these 4 are close to a tie. The costs are not. Each row is a pair, so you can’t credit the model or the harness alone. 

 Test conditions matter too. Claude Code with Opus 5.5 scores 65.8% on that board. In Factory’s own runs on Terminal-Bench 4, the same pair scored 57.6%. Factory sells a competing harness, Droid. 

 Our reading: a decent harness is essential, and a poor match is costly. Past that point, extra machinery often changes the bill more than the score. 

 Harness vs framework vs MCP 

 A harness is a working system, a framework is parts and MCP is a connector. 

 These 3 terms are often mixed up. They sit at different layers. 

 Harness: a working system. It ships with a loop, tools, permissions and context rules. 

 Framework: a box of parts, such as LangGraph. You build the loop’s rules yourself. 

 MCP: a standard plug between AI apps and tools. It has no loop. 

 A harness can be built with a framework and can use MCP to reach tools. In the 11-system study, 8 of 11 supported MCP. None used a general agent framework. 

 The border is moving. Frameworks now ship harnesses, and harnesses now ship developer kits. Our layer-by-layer comparison shows who owns what. Our guide to MCP covers that layer. 

 Harnesses to know in December 2026 

 6 of the 8 harnesses in our list use an open-source license. 

 This is a starting list, not a ranking. Licenses for the open-source tools were read from their repositories on December 30, 2026. 

 Harness Maker Models License Known for Claude Code Anthropic Claude Commercial terms Deep tool set, 4 permission modes Codex CLI OpenAI OpenAI, plus local servers Apache 2.0 Open code, built-in sandbox OpenCode Anomaly 75+ providers MIT Wide model choice Droid Factory Many, or your own key Not disclosed Runs tools through scripts Pi Earendil Hosted and local MIT 4 tools, tiny prompt Goose Agentic AI Foundation Hosted and local Apache 2.0 Work beyond code DeepSeek Harness DeepSeek DeepSeek and compatible APIs MIT Every part is a plugin Deep Agents LangChain Your choice MIT A Python kit for building your own 

 If you run models on your own machine, see our 11 picks for local LLMs . 

 Where harnesses fail 

 The 3 changes behind Claude Code’s quality drop in spring 2026. 

 The model often gets the blame. These 5 failures belong to the harness. 

 1. It loses the plot 

 Long jobs outgrow the context window. Anthropic saw agents run out of space halfway through a feature . The next session found half-built code and no notes. Their fix was simple: a progress file, a feature list and small commits. 

 2. It accepts “done” too early 

 In the same work, Claude often marked features complete without testing them fully. Harness-Bench points the same way. Verification was its most common error type in the sampled runs. A harness should demand proof, such as a passing test. 

 3. It changes under you 

 In spring 2026, Claude Code users reported worse results. Anthropic traced it to 3 changes around the model: 

 On March 4, the default reasoning effort dropped from high to medium. 

 On March 26, a caching bug began clearing the model’s earlier reasoning on every turn. 

 On April 16, a prompt line asked for shorter replies. 1 test showed a 3% drop. 

 The API was not affected. All 3 were fixed by April 20, which is 47 days after the first change. So pin your harness version, and test before you update. 

 4. Its sandbox leaks 

 In July, Pillar Security reported 7 bugs in Cursor, Codex, Gemini CLI and Antigravity. The agents didn’t break the sandbox. They wrote files that trusted programs outside it later ran. Cursor and OpenAI shipped fixes. Google rated its 2 Antigravity findings as lower severity and did not patch them. 

 The trigger is often prompt injection. That is a hostile instruction hidden in something the agent reads, such as a README. 

 5. It doesn’t fit the model 

 A harness tuned for 1 model can hurt another. Kimi-K3 scored 69.5 in OpenCode and 60.0 in Claude Code on Harness-Bench . If you switch models, test again. 

 Use, configure or build 

 Start at step 1 and move down only when you must. 

 Most teams should not start by building. Move down this list only when the step above falls short. 

 Use a ready harness for coding, research or file work. 

 Configure it. Write a short project file, add checks and limit the tools. 

 Extend it with skills, hooks or MCP servers for your own systems. 

 Build on a kit when the agent is part of your product. 

 Write your own only when control, cost or safety rules require it. 

 You may not need a harness at all. A single question needs only a model. A fixed set of steps needs only a script. If the answer comes from a short list, a decision model is cheaper. 

 Configuration goes a long way. OpenAI’s team tried 1 big instruction file , and it failed. It crowded out the task and went stale. They cut it to about 100 lines that point to other documents. 

 How to test a harness 

 Divide the full bill by solved tasks, not by runs. 

 Public scores won’t tell you how a harness behaves on your work. A small test will. 

 Collect 20 to 30 real tasks. Include easy, hard and boring ones. 

 Define done in code. Use a test, a file check or a query that passes or fails. 

 Keep the model fixed. Change only the harness, and use the same effort setting. 

 Run each task at least 3 times. Results vary from run to run. 

 Record 4 numbers. Track pass rate, cost per solved task, time and human interruptions. 

 Check the cache. Look at how many input tokens were read from cache. 

 Attack it. Put a harmless hidden instruction in a file, and see if the agent obeys. 

 Pin the version. Run the set again before each update. 

 Cost per solved task matters most. Add up the cost of all runs, failed ones included. Then divide by the number of tasks solved. Say harness A costs $20 and solves 25 tasks. That is $0.80 each. Harness B costs only $15 but solves 10, so each one costs $1.50. These numbers are illustrative. 

 FAQ 

 What is an agent harness in simple words? 

 It is the software around an AI model that lets it act. It gives the model tools, memory, rules and a loop. 

 Is Claude Code a harness or a model? 

 Claude Code is a harness. Claude is the model inside it. 

 What is the difference between an agent and a harness? 

 The agent is the whole system. The harness is everything in it except the model. 

 What is harness engineering? 

 It is the work of improving the setup around the model. You change tools, checks, context and rules, then measure the result. 

 Does a better model need a smaller harness? 

 Often, yes. LangChain expects models to absorb some harness features . Permissions, isolation and logs still have to live outside the model. 

 Can I use 1 harness with any model? 

 Some allow it, such as OpenCode, Pi and Goose. Results vary by pair, so test yours. 

 Are agent harnesses free? 

 Many are open source. You still pay for the tokens they use, or for the hardware that runs a local model. 

 Are they safe? 

 Only as safe as their limits. Use a container, give narrow permissions and never share secrets the task doesn’t need. 

 Sources 

 All pages were read for this article in December 2026. 

 Definitions: LangChain , Claude Code docs , Hugging Face glossary 

 History: Anthropic, November 2025 , Mitchell Hashimoto , OpenAI, February 2026 

 How it works: OpenAI on the Codex loop , Anthropic tool use docs , study of 11 systems 

 Cost: TestDino , Systima , Claude pricing 

 Benchmarks: Harness-Bench , How good is your harness? , The Scaffold Effect , How much of a harness? , Terminal-Bench 4.1 

 Failures: Anthropic’s April 23 postmortem , Pillar Security findings, via TNW 

 TestDino, Systima and Factory ran their own tests. The cost example for the 40-step job is our calculation. 
 The post What Is an Agent Harness? How It Works, What It Costs and Where It Fails appeared first on MarkTechPost .
