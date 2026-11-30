---
id: "dbb90efd5947d55e"
title: "Subscribing to Google AI Pro with a Student Discount and Rebuilding My Development Workflow"
url: "https://note.com/twinharness/n/n5c43b6502ddf?hl=en"
link: "https://note.com/twinharness/n/n5c43b6502ddf?hl=en"
source: "note"
domain: "note.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-11-29T04:03:00Z"
published_date: "2026-11-29"
collected_at: "2026-11-30T13:04:49Z"
authors: ["Twinharness"]
language: "en"
summary: "Even when combining two AIs for solo development, an increasing workload quickly runs into usage limits. Up until now, I had been concurrently using two monthly subscriptions: Claude and ChatGPT ..."
tags: []
orgs: ["Google", "Anthropic", "OpenAI"]
topics: ["chips & infrastructure", "jobs & society", "agents & coding", "models & research"]
content_source: "fulltext"
word_count: 2525
paywalled: false
image: "http://www.bing.com/th?id=ONUT.N4Nt0UyMCvdd6mc6P8VfXg&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Subscribing to Google AI Pro with a Student Discount and Rebuilding My Development Workflow

note · Twinharness · 2026-11-29

Subscribing to Google AI Pro with a Student Discount and Rebuilding My Development Workflow
Even when combining two AIs for solo development, an increasing workload quickly runs into usage limits. Up until now, I had been concurrently using two monthly subscriptions: Claude and ChatGPT (which provides access to Codex, the AI for writing code). However, in late November 2026, Codex hit its weekly cap and became unavailable for several days, while my remaining Claude allowance was dwindling rapidly. Wanting to make progress on my work but constantly having to wait for quotas to reset was, honestly, quite painful.
That was when I subscribed to a third service: Google's paid tier, Google AI Pro. While it normally costs 2,900 yen per month (tax included), a student discount for university students was available as of November 2026, allowing me to use it for 720 yen per month. At first, my mindset was simply, "Let's just add Gemini as a third pair of eyes."
However, upon checking my account dashboard after subscribing, I found that it included not only Gemini itself, but also a cloud computing environment, massive cloud storage, and even a $10 monthly cloud credit. Passing all of this directly to the AI might sound convenient, but delegating operations that involve money or credentials raises serious concerns about unintended billing or data leaks. The most crucial decision was determining which perks to entrust to the AI, and where to draw the line using manual interventions and programmatic restrictions.
In this article, I will share candidly how I reorganized my development workflow (harness) by sorting the Google AI Pro perks into three categories, how I chose between different Gemini 4 models based on actual benchmarks across seven tasks, and the real failures I encountered while testing it during my personal browser development.
Taking Inventory of Perks: Categorizing into Automated, Manual, and Restricted
After subscribing, rather than relying solely on official announcements, I checked the elements actually enabled on my account screen one by one. As of November 2026, four elements seemed useful for development:
- Gemini (multiple Gemini 4-series models accessible via the text-based command-line tool Antigravity CLI)
- Google Colab (a service for running compute on Google's cloud; displayed on-screen as 200 compute units with a 90-day expiration)
- Google Drive (Google's online storage; confirmed on-screen as 5 TB)
- Google Cloud Benefits ($10/month developer credits; displayed as 1,583 yen upon redemption with a 1-year expiration)
NotebookLM (a Google service that allows you to feed long documents or YouTube videos and query them with source citations), which I had already been accessing via a separate dedicated account, was also integrated into the same development setup to offload reading tasks to Gemini and conserve my Claude quota.
The first decision I made here was not to let the AI automatically consume all the included perks. I organized where each perk belongs into three distinct categories.
Claude Code (the AI that writes code on my local machine) autonomously invokes Gemini 4 and NotebookLM according to predefined conditions. On the other hand, for running Google Colab and backing up to Google Drive, the preparation is handled by scripts, but I manually trigger the final action myself. For Google Cloud operations that could incur extra charges and the consumption of paid AI credits, the policy is to block them completely on the scripted program side.
Connecting Gemini 4 to Claude Code via a Dedicated Proxy Interface
Starting in June 2026, the tool for invoking Gemini from the command line under a personal Google AI Pro account transitioned from the traditional Gemini CLI to the Antigravity CLI (agy). At first, I considered simply letting Claude Code run agy directly.
However, upon investigation, direct execution posed clear risks. There was the danger of sending the entire development directory externally, and loose configurations carried the risk of automatically burning through paid AI credits. Therefore, I decided to always place a dedicated local wrapper script in between.
This gateway script does not use AI; instead, it mechanically enforces the same conditions every time. It ensures that paid AI credits are always set to off, and only copies the specified files into an empty temporary directory for reading. Before dispatching, it checks for strings that resemble confidential information such as passwords, aborting the transmission if anything is flagged. It also restricts the model to Gemini 4 or higher and ensures that expired logins, timeouts, or empty responses are never treated as successes.
Later on, in addition to simply reviewing code and offering feedback, I added an editing mode that allows it to modify the copies inside the temporary directory. In this flow, Gemini edits the copy, and Claude reads the resulting diff (the list of changed lines) before applying it to the original file. If the original file has been altered by another process immediately before applying the patch, it halts without overwriting.
While testing this edit mode, I found a loophole. In my initial setup, Gemini was able to create new files outside the working directory as well. That gave me quite a scare. So, I added a configuration restricting writable locations to within the working directory, and using the real Gemini, verified and closed it off on the actual machine by confirming three behaviors: "rewrites inside succeed," "writes to neighboring directories are blocked," and "writes navigating up one level are also blocked."
Since Gemini's edit mode cannot run external commands, Claude runs the tests after changes are applied. Additionally, I added a rule on the script side to ensure that code written by Gemini is not counted as already verified by Gemini itself.
Deciding Which Model to Use Based on Actual Benchmarks Across 7 Questions
There isn't just one Gemini 4 series model available from the Antigravity CLI. On my account, I could choose Neon and Hydrogen, which share a pooled quota, as well as Argon, which uses a smaller, dedicated weekly quota.
At first, I made argon-high my daily driver after testing just one short, bugged program and finding it to be the fastest. However, once I started using it, I realized that because Argon drains its own small weekly quota, relying on it for daily use quickly exhausts the allowance. Choosing it based on impressions from just one question was a mistake.
So, I had six patterns solve seven questions under identical conditions (three code comprehension tasks, plus four tasks covering bug localization, vulnerability detection, log aggregation, and code generation), automatically grading and comparing them with a local script. Here is a chart showing the median response time alongside how much of the weekly quota was consumed across the seven questions.
Looking at the results, all six patterns answered 7 out of 7 questions correctly. The difference lay not in capability, but in latency and how quickly they consumed the weekly quota. hydrogen-medium clocked a median of 21.7 seconds while using 0.53% of the weekly quota, and neon-high kept usage light at 0.31%, though it took 53.9 seconds. neon-xhigh took 87.1 seconds for 1.01%, whereas argon-high used 2.81% of its dedicated quota in 39.9 seconds.
Based on these numbers, I switched to a rule that automatically selects the model depending on task weight. Fast hydrogen-medium handles routine implementations, adding tests, and checking logs; lightweight neon-high covers regular reviews and design discussions; and neon-xhigh is reserved strictly for tough bottlenecks where I get stuck. I kept argon-high as a fallback for when the shared quota runs out.
Another easy-to-miss detail was that every invocation burns quota just on the preamble instructions—around 16,000 tokens (the unit for text volume). Because firing off frequent, small questions incurs a disproportionate cost, I adapted my workflow to batch requirements and reduce the total number of calls.
Integrating Perks Other Than Gemini via "Manual Triggering" and "Quota Restrictions"
For the three perks aside from Gemini, I prioritized safety over automation when integrating them.
For Google Colab (200 compute units), I did not build any external automation mechanism due to terms of service and safety considerations. A dedicated script handles everything up to preparing compute notebooks and checking the integrity of returned result files, but clicking the run button in the Colab interface is left to me. When I ran a test calculation for about a minute on a non-GPU configuration, the displayed rate was roughly 0.08 units per hour, and the remaining balance stayed at 200. I have not yet measured consumption when using a GPU.
I integrated Google Drive (5TB) as an encrypted backup destination for my development environment. However, the encryption passphrase cannot be handed over to the AI. Therefore, I only created an entry point where double-clicking a launch file on my PC runs everything from "creating a backup to encryption, verification, and saving to Drive," requiring me to enter the passphrase manually every time.
What I handled most cautiously was the $10 monthly Google Cloud perk (1,583 yen when received). Although I configured the monthly automatic redemption, official documentation noted that budget limits do not stop services immediately, meaning overages can still be billed. For that reason, I initially detached three unused legacy projects from the billing account and set up a hook (a program that intercepts commands before execution) to halt operations the moment the AI attempts an action that incurs cloud charges. Later, I created a dedicated project and implemented a safeguard using a custom local script to keep costs under 1,000 yen per month (I detailed the specifics of these billing safeguards in another article: "Terrified of Letting AI Use the Cloud: Treating Google's Limit as Insurance and Capping Costs Locally").
What Happened When Running Three AIs on Solo Browser Development
From November 25 to 28, right after rebuilding the setup, I put this three-AI system into action while developing a privacy-focused personal browser.
Initially, my plan was to "call Gemini only when Claude and Codex disagree." In practice, however, Codex's weekly quota remained persistently high, and Claude's allowance dwindled as well. Consequently, I decided to reposition Gemini 4—which had the most headroom in its quota—as the workhorse for hands-on tasks.
The role division eventually settled into Claude Code handling supervision, final decisions, and test execution; Gemini 4 handling implementation drafts, test additions, and initial reviews; and Codex managing independent reviews at key junctures. Even during automated improvements overnight while I slept for about seven hours, the workflow proceeded smoothly: Claude broke down tasks and delegated them in parallel to Gemini 4, verified the returned diffs, executed tests, and merged the changes into the main codebase. In a major architectural pivot where failing to clear video history was escalated from showing a warning to preventing the page from loading altogether, I proceeded while consulting neon throughout.
On November 28, the usage allowance on the Claude side was finally running low as well. So, I hastily put together a handoff script that allows Gemini to continue working independently until Claude's quota recovers. The diagram illustrates both the standard three-person structure and the handoff flow when the quota runs out.
With the handoff script, Gemini writes fixes within an isolated copy of the browser code, and a deterministic program automatically executes unit tests. If the tests fail, the failure details are passed to Gemini to fix it once more; if it still doesn't pass after two attempts, the process aborts without introducing anything into the main codebase.
However, the very first run failed the unit tests twice in a row and was aborted. Investigating the situation afterward, it became clear that rather than a coding error by Gemini, it was highly likely that the antivirus software installed on my PC had mistakenly flagged and deleted the component script intended for video playback.
Although the task itself wasn't completed, this failure turned out to be a blessing. That was because the safety mechanism—which prevents forced merging into the main codebase during unexpected troubles, halts after two attempts, and rolls back cleanly without leaving anything in the working copy—functioned exactly as intended in its very first real-world test.
If you build a similar workflow: tools used and methodology
The primary tools used in this setup and their roles are as follows:
- Claude Code: Overall supervision, architecture design, test execution, and applying changes to the main codebase (within the monthly plan quota)
- Codex: Independent code review for key components (within the ChatGPT monthly plan quota)
- Antigravity CLI (agy): The interface for calling Gemini 4 via text commands within the Google AI Pro quota
- NotebookLM (nlm): A tool for ingesting lengthy documents or videos to ask questions grounded in evidence
- PowerShell: The Windows mechanism running custom invocation scripts, secret checks, and the handoff script
- Google Colab & Google Drive: Candidates for heavy computation and storage destinations for encrypted backups
What I deliberately separate here is who does what. The budget ceiling, policies on "what to delegate to which tier/perk," backup passphrases, and hitting the run button in Colab are handled by me (a human). Safety controls—such as scanning for secret credentials, forcefully disabling AI credits, restricting model names, and aborting after two failures—are consistently executed under identical conditions every time by deterministic programs without using AI. Only reading and writing code or exploring alternative solutions are left to the AI.
If you are planning to restructure multiple AI plans going forward, the smoothest way to proceed is to first list all perks categorized into three buckets: "Delegate to AI," "Trigger manually," and "Prohibit/Halt," and then build a single invocation interface first. When working with multiple models, doing a test run with 5 to 7 small problems to measure latency and quota burn rates beforehand will help keep you from panicking over quota shortages later. Even if you don't build your own custom setup, simply checking your subscribed plan's dashboard once to see "what leads to automatic billing" will give you peace of mind as you start using it.
How far should you delegate subscribed perks to AI?
By adding Google AI Pro for 720 yen/month with a student discount (regularly 2,900 yen/month), I became able to offload tasks to Gemini 4 and continue development even when Claude and Codex quotas get tight. While keeping fixed costs lower than upgrading to a higher tier of a single service, I also gained a third perspective along with compute and storage perks.
Although the first run of the handoff script failed due to a false positive by the antivirus software, having implemented the two-strikes abort mechanism in advance kept the main codebase completely untouched. By delegating aspects involving money or credentials to manual controls and deterministic programmatic limits, I feel I can now delegate other tasks to AI with complete peace of mind.
Actual measurements of compute unit consumption when using GPUs in Colab and retesting the handoff script after configuring antivirus exclusion rules still remain. Once I run those and gather concrete numbers, I plan to write about it in another post.
*Prices shown are for Japan as of November 2026. Google AI Pro normally costs 2,900 yen per month (tax included), but eligible university students can receive a student discount of about 75% off, bringing it to 720 yen per month.
