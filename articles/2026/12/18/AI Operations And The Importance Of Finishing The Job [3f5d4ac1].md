---
id: "3f5d4ac1d5bc38a8"
title: "AI Operations And The Importance Of Finishing The Job"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/18/ai-operations-and-the-importance-of-finishing-the-job"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/18/ai-operations-and-the-importance-of-finishing-the-job"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-18T12:45:00Z"
published_date: "2026-12-18"
collected_at: "2026-12-18T13:03:16Z"
authors: ["Andy Zosel, Forbes Councils Member"]
language: "en"
summary: "Someone has to give it that context, and the quality of that context shows up in nearly everything it produces."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: ["Google"]
topics: ["models & research", "agents & coding", "jobs & society", "products & launches"]
content_source: "fulltext"
word_count: 988
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/6b22bc2c46328113fc6c910a/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# AI Operations And The Importance Of Finishing The Job

Forbes · Andy Zosel, Forbes Councils Member · 2026-12-18

Andy Zosel, EVP and Chief Product & Technology Officer, Diebold Nixdorf, has led global technology and product teams for nearly 30 years.
Over the past year, nearly every technology leader I’ve met has rolled out AI tools, and most can tell you how many people use them. But when I ask how those tools have changed the business, the answers tend to be less clear.
That fits what Google’s DORA research found in 2025 (download required). About 90% of technology professionals now use AI at work, and the researchers concluded that AI tends to amplify whatever an organization already is—strengths and weaknesses included.
Our software runs on self-service devices such as ATMs and checkout systems in bank branches and stores worldwide. I’ve come to think model choice matters less each quarter, since the leading ones are close enough for most tasks. Results depend far more on the work around the model, which I’ve started calling AI operations. The durable advantage will come from building the operating system around the model.
What Sits Around The Model
A model doesn’t know anything about your systems, your customers or how your operation runs. Someone has to give it that context, and the quality of that context shows up in nearly everything it produces. One of our teams building web interfaces found its agent working only from documentation, which sometimes lacked the detail it needed. Once the agent could call the APIs and check the responses, it got the implementation right far more often.
The model also runs inside a harness, the base environment that sets an agent’s default tools, how it handles memory and what it can do on its own. Today’s coding assistants are examples. Teams then configure that setup for the task, adding instructions, skills for particular kinds of work and connections to their own tools and data. A working agent system combines the model, the harness and that configuration. Part of the configuration is deciding where a person reviews the output. Those decisions deserve the most thought, because they usually mark where a mistake would be expensive.
I’d treat all of this as engineering work, with an owner and a maintenance plan like any other core system.
Why Finishing The Job Takes So Long
For many well-defined tasks, AI can accelerate the first 80%, including the draft, diagnosis or initial recommendation. Drafting code or summarizing an incident takes minutes, and that speed is what people see in a demo. Leaders who size up AI from the demo often find their projects still stuck in pilot a year later. Software teams have always found it far easier to build a prototype than a product ready for market, and that still applies when AI writes much of the code.
The last 20% is slower. It covers unusual cases, connections to other systems, verification and how the system behaves under real operating conditions. In banking, an unusual case might be a withdrawal that’s interrupted halfway through or an ATM configured differently from the rest of the fleet. An agent that mishandles those can’t be trusted with systems that move money.
We saw this with an internal tool we built to manage AI budgets. A first version took about a day. After that, each new feature made the application more brittle. We had a more capable model review the architecture, rewrite the application and write down design guidelines for future changes, and we added skills for UX design and API handling. Only then did new features become easy to add again.
Progress here is also harder to read than it looks. Engineers often feel faster with AI, but some of the time they save writing goes back into reviewing and fixing what the tool produced. Getting through the last stretch usually means building tests from real failures, wiring the agent into the systems it touches and agreeing in advance on who signs off. Plan for that work from the first week. 
Start With The Basics
Before any of this, it’s worth asking whether the people using AI daily know how to use it well. Many don’t yet, and that’s rarely their fault. Gartner predicts (subscription required) that “By 2029, 75% of digital workers will have skipped mastering the basics of using AI as enterprises overspend on more advanced tools.” In my experience, a typical rollout gives people a license and a short training session, then moves on. The basics get skipped: giving clear instructions, supplying enough context, keeping the prompts that worked and checking the output before relying on it.
Those habits and AI operations draw on the same skills. Engineers who give a model good context and check its answers understand what an agent system needs. Teams that skipped those habits tend to struggle when they try to build one, and a more advanced agent doesn’t help much.
Where To Begin
I’d use the same 80/20 thinking to choose where to start. In most engineering and operations groups, a handful of workflows account for most of the cost of delays. Incident response, release verification and field service scheduling are common examples, and they’re worth the engineering effort first.
Build the context and configuration for one or two of them before rolling tools out more broadly. A lot of what you build, like data connections and test sets, carries over, so the second one goes faster than the first.
For measurement, I’d stick with the numbers the business already watches: engineering productivity, quality, uptime and cycle time. Prompt counts and license totals tell you about adoption. If the operating numbers are flat after two quarters, look at the workflow and the agent setup before buying more tools.
The leaders in AI operations will not be those with the most licenses or pilots. They will be the ones that turn business workflows into dependable systems with context, controls, tests and accountable owners. The last 20% is where trust and business value are built.
