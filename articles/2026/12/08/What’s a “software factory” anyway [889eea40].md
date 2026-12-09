---
id: "889eea4075189bb2"
title: "What’s a “software factory” anyway?"
url: "https://newsletter.pragmaticengineer.com/p/what-is-a-software-factory"
link: "https://newsletter.pragmaticengineer.com/p/what-is-a-software-factory"
source: "The Pragmatic Engineer"
domain: "newsletter.pragmaticengineer.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-08T16:59:28Z"
published_date: "2026-12-08"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Gergely Orosz"]
language: "en"
summary: "Before we start: The Pragmatic Summit is back for the second year! Save the date: Wednesday, 10 February 2027, in San Francisco , at Convene 100 Stockton. This year’s lineup is already shaping up to be epic with the first few speakers confirmed – and in the coming weeks we’ll announce more standout speakers to share hands-on modern engineering practices. As with last year’s event, they will be…"
tags: []
orgs: ["OpenAI", "xAI"]
topics: ["agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 3046
paywalled: false
image: "https://substackcdn.com/image/fetch/$s_!YHu3!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3c708120-3305-4f7b-975a-65aa6077c578_2048x1262.png"
discussion_url: null
score: null
comments: null
community: null
---

# What’s a “software factory” anyway?

The Pragmatic Engineer · Gergely Orosz · 2026-12-08

Before we start: The Pragmatic Summit is back for the second year! Save the date: Wednesday, 10 February 2027, in San Francisco, at Convene 100 Stockton. This year’s lineup is already shaping up to be epic with the first few speakers confirmed – and in the coming weeks we’ll announce more standout speakers to share hands-on modern engineering practices. As with last year’s event, they will be familiar if you read this newsletter and listen to the podcast. Those attending can also meet me, The Pragmatic Engineer team, and several of the speakers. Apply here to attend; I hope to see many of you there!
If you’re interested in finding out more, please check out last year’s event and talks.
If I nominated a software engineering phrase of the year, in 2026 it would have to be “software factory”. It’s a term I’d hardly ever heard until this year, but since the summer it has seemingly been getting everywhere. I used it in Inside OpenAI’s agentic software factory, and also discussed it on the Pragmatic Engineer podcast with Dex Horthy, Addy Osmani, and most recently Harjot Gill.
But what is a software factory, what does a pragmatic software factory look like, and crucially, do teams and companies even need one? Today, I tackle these topics – and also reach out to ask for your input.
Today we cover:
- Software factories, 1960s–2020. The idea of building a “reliable machine” to produce software in predictable, cost-effective ways has been tried many times. The world’s first “Software Factory” was built and abandoned in 1976. By the 2020s, modern CI/CD and testing systems were pretty close to the “software factory” goals of the 1970s.
- Early 2026: Ralph loops and loop engineering. AI agents became competent coders early this year and the focus was on long-running loops and “loop engineering,” which was a short-lived term.
- Everywhere at once: software factories since mid-2026. Since the middle of the year, companies like OpenAI, Ramp, Stripe, Uber, and many others have built and shared details of their own “software factories” – all of which have added agentic systems in various parts of the software development lifecycle.
- Vendors start selling software factories. Vendors like Factory and Warp are selling opinionated, configurable “software factories.” Teams adopting them need to do a bunch of customization before they’re good to go. Version control and CI/CD are also part of any “software factory”, so source control and CI/CD vendors will surely start offering “software factory” components, like Entire does with Trails.
- What if there is no “software factory?” Lauren Tan, the most prolific contributor to Grok Bot, explains how her team got to 10,000 PRs per month: it was with engineering rigor, static analysis, verification, and formal methods. She says the “software factory” phrase should be retired.
- Should you build a software factory? A good way to get automation to do stuff like generating bugfixes is by adding “dark loops,” instead of building a “dark factory.”
- Ignore the “factory” & focus on good engineering? The “software factory” fell out of fashion in the 1970s when focus shifted onto good engineering practices. Something similar could happen again today.
1. Software factories, 1960s–2020
As a phrase, “software factory” is not so novel: it’s existed for decades although was never so high profile as right now.
First-ever “software factory” mention: 1968
The earliest known mention of “software factory” dates from 1968 and the computer scientist Bob Bemer, who wrote the paper “The economics of software production” in which he coined the term (emphasis mine):
“[A] software factory should be a programming environment residing upon and controlled by a computer. Program construction, checkout and usage should be done entirely within this environment, and by using the tools contained in the environment. …
A factory … has measures and controls for productivity and quality. Financial records are kept for costing and scheduling. Thus, management is able to estimate from previous data.”
Bremer suggested his employer, General Electric, develop a software factory to reduce the variability of human programmers. He recommended building standardized tools and controls; for example, collecting data about efficiency and using historical data to estimate costs and scheduling details. Basically, Bemer advocated for better tools for both programmers and managers, and a more standardized way to develop software. General Electric exited the computer business in 1970, so Bemer’s vision never came to pass there.
A “software factory” producing modules
A few months after Bemer’s mention of “software factories,” Douglas McIlroy, a programmer and Unix pioneer, gave a talk at the NATO Software Engineering Conference in October ‘68, titled “Mass-Produced Software Components”. He took inspiration from the construction industry to suggest dividing software programs into modules, then offering the modules as final products. He suggested having a “factory” produce modules, which were building blocks to be used to build programs. McIlroy suggested that companies producing modules could sell them to customers who picked and chose the modules they wanted. The reception to McIlroy’s idea was mixed and encountered pushback:
- Reusability concerns: it looked tricky to create program modules that would be easy to reuse across different mainframe computers without constraining programmers. Remember, this was 1968, long before microprocessors were a thing!
- Lack of abstraction layers: in 1968, most software was built in machine-specific Assembly code, and depended on the specific characteristics of the machine
In 1968, the software factory was an idea far from reality, but that changed by the middle of the 1970s, with the first “software factories” built in Japan and the US.
Attempts in Japan & the US
The Japanese company Hitachi built the first-ever ‘software factory’ and it worked surprisingly well – when the focus was on development practices and not automation. Hitachi wanted to create a software factory for a few reasons:
- Shortage of programmers in Japan
- Customer complaints about software bugs
- Corporate bureaucrats seeking more control over software costs
Hitachi went ahead with a series of standardizations in how to design programs, and introduced training for programmers and managers.
Training up programmers to follow “standard” practices worked surprisingly well. By 1974, onIy seven percent of projects were behind schedule compared to 74% in 1970; a circa 10x improvement, if you will. All without much focus on automation.
Then, in the late ‘70s, Hitachi started to invest in tools for design, documentation, and production controls. Interestingly, this investment did not decrease project delivery: between 1976 and 1985, the rate of late projects consistently hovered at around 13-19% – still a considerable improvement from the 74% in 1970, but not as good as the 7% delay rate in 1974! It feels like Hitachi got close to “cracking” the truism that software projects are always late – mostly by training up its programming and management workforce!
The first “software factory” in the US was built at SDC. System Development Corporation was a government contractor which went public in 1970, and it created and copyrighted the “Software Factory.” From the Factory Concepts and Practices in Software Development paper by Michael A. Cusumano:
“SDC engineers constructed a detailed factory plan that consisted of three elements: an integrated set of tools; standardized procedures and management policies for program design and implementation; and a matrix organization, separating high-level system design (at customer sites) for program development (at the Software Factory).
The first site to utilize the factory system, which SDC copyrighted under the name “The Software Factory,” was a facility of about 200 programmers in Santa Monica, California.”
This “Software Factory” was built from 1976 to 1978 and was initially successful: 10 projects went through this factory and nine finished on time. But the 10th “broke” the software factory.
The Los Angeles Police Department (LAPD) arrived with very different requirements. Engineers had little police-domain knowledge, and the project ran into scope creep, rendering the “Software Factory” useless. The requirements analysis alone of the LAPD project took two years (!!), and by the time the specification was complete, the Software Factory’s hardware was outdated.
SDC retired the “centralized Software Factory” idea and went back to dedicated engineering teams solving problems. This is how it shipped the project that broke its “Software Factory”. Again from Cusumano’s paper:
“To complete [the LAPD police system], SDC reverted to its former job-shop structure and created a dedicated project team of the best people available. This group finished the specifications as well as built and tested the software. Future jobs also went back to the project system, rather than using the factory structure for program development.”
Until the 1990s, “software factory” systems struggled to deliver, and what worked best was using sensible engineering practices to ship software. Cusumano summarized his research on software factories:
“Every firm attempting to introduce factory concepts and practices encountered problems.
- IBM found it difficult both to coordinate and standardize programming centers dispersed around the world, as well as to manage large facilities with thousands of software personnel centralized in one location.
- SDC disbanded its software factories after systems engineers had difficulty specifying the requirements of unfamiliar applications. Instead, it moved its systems engineers closer to customers, so they could understand them better.
- In the early 1970s, Hitachi failed to reuse components or introduce one standard methodology for all types of software.
- Other Japanese companies had similar experiences: Fujitsu gradually modified its applications factory organization to allow factory personnel to do more design work. Even Toshiba, which located process R&D for software next to its factory and focused on a relatively narrow range of products, had to tolerate variations in practices and needs among different departments.”
Fast forward a few decades, and software production had finally “grown up.” By 2020, things like automated testing, continuous integration (CI)/continuous deployment (CD), and many other techniques were common across Big Tech and startups. A 2018 report by the US Department of Defense analyzed the state of “software factories” at the time (emphasis mine):
“Modern commercial software development best practices use software factories, which are a set of software tools that programmers use to write their code, confirm it meets style and other requirements, collaborate with other members of the programming team, and automatically build, test, and document their progress. This allows teams of programmers to do iterative development with frequent feedback from users. Additionally, a number of new tools and techniques are being utilized by the commercial sector, including:
- automation at scale;
- continuous development throughout the life of the product;
- increased and cheaper computing power;
- static, dynamic, and fuzz testing techniques, which have allowed substantial automated software testing; and open source, which leverages a larger community of developers to create reusable components and development tools.
These advances allow software production and sustainment to be done rapidly and continuously, enabling greater flexibility as requirements change. Harnessing these techniques and practices has yielded results in many commercial areas, from mobile and web technologies to banking, finance, and trade.”
Personally, I don’t recall anyone working in tech referring to CI/CD and testing as “software factories” at that time. Perhaps the Department of Defense viewed the engineering rigor involved in building software as equivalent to a “software factory”. Then in around 2022, AI emerged and since then the term has spread fast, as AI-powered ways to build software were named.
2. Early 2026: Ralph loops and loop engineering
I started to encounter “software factory” more when AI models got very good at writing code, and devs started to run several parallel agents when building software. Suddenly, as an engineer with several agents, you felt like their “manager” and it got difficult to keep up with each session. From there, it’s a logical next step to ask if agents can verify each other’s work, and do “autonomous” work producing software while the human engineer is away or sleeping.
The idea of “AI agents building software by themselves” started with Ralph loops. In mid 2025, software engineer Geoffrey Huntley published ‘Ralph Wiggum as a software engineer’. From my Loop engineering deepdive:
The ‘Ralph Wiggum loop’ references the naive son of the local police chief in The Simpsons, who is extremely eager to always be helpful. In engineering, “Ralph” is intended to continuously nudge the agent in the right direction. Geoff described it:
“Ralph is a technique. In its purest form, Ralph is a Bash loop:
while :; do cat PROMPT.md | claude-code ; done
Ralph can replace the majority of outsourcing at most companies for greenfield projects. It has defects, but these are identifiable and resolvable through various styles of prompts.
That’s the beauty of Ralph - the technique is deterministically bad in a nondeterministic world.”
The article expands on the idea of the Ralph loop:
- Start the agent with a prompt that captures the task and defines a goal
- Create a plan of work, each item with a success criteria
- Start the loop: 
  - Take one item per loop
  - When the agent is done, check if the goal is achieved
  - If not: start the agent again, with a clear context window
  - Start loops if needed: spawn subagents as and when necessary”
This Ralph Method blew up at the start of this year, when very capable coding AI models arrived, starting with Opus 4.5 and GPT-5.2. These made it very easy to give AI agents an ambitious task, have a “main” agent make a plan, and then let sub-agents implement parts of it.
“Loop engineering” was a buzzword for a few months earlier this year, and I covered the trend, which may have been kicked off by a tweet from Peter Steinberger, creator of OpenClaw:
But as quickly as loop engineering emerged, it was gone. As I reported a bit later:
“The reason “loop engineering” no longer matters for most devs is because AI harnesses are very quick in “one-shotting” more complex workflows. A year ago, it took a 30-minute read by Geoffrey Huntley to understand the theory of Ralph loops, and devs spent hours putting together their own looping environments. Then, Codex, Claude Code, and other AI harnesses built this functionality and abstracted it behind a simple command.
So now, all complexity has been removed, and most devs no longer need to know much about looping or playing with context windows, unless building a harness, or needing to build a similar infra piece from scratch.”
3. Everywhere at once: software factories since mid-2026
On the first day of this year, Steve Yegge’s ‘Gas Town’ experiment with AI agent orchestration at scale launched and started gaining momentum. It was an early effort to make an AI software factory, as he described the “new take on the IDE for 2026”.
From the middle of this year, the “dark factory concept” started gaining traction. In July, Dex Horthy, the engineer who coined “context engineering,” joined me on the Pragmatic Engineer podcast and discussed “dark factories”, and how he spent much of the previous year trying to build one, which had worked for a few months until the codebase got so complex that it could no longer be understood and bugs could not be fixed. So he threw it away. In Dex’s words:
“The dark factory comes from this idea that there are factories where everything is automated by robots. You can imagine a car factory where it’s all robots building the cars, and they don’t have lights because there’s no humans. So, it will be a fully automated software factory where there would be no human input.
In the micro, you can have many loops that are ‘dark.’ For example, if the code review agent comes back with a problem, you loop that back to the builder agent, and fix it. And that’s a dark loop. You don’t need a human loop for that.
But the full dark factory where you don’t read any code.
Us engineers, we feel pretty threatened when someone says ‘all right, we just want to have zero engineers.’ If they have zero engineers, neither of us could work there!
But the ‘token smarter’ approach is to keep humans in the loop: let’s keep adding value and figure out which parts are not as relevant. And so one developer can probably do more than before. And the lights are on in a factory.
AI can write your code, but it can also write your specs and PRDs. But the same rule is always slop in, slop out. If you outsource your thinking, you’re going to get garbage.”
From the middle of this year, several startups and AI labs started building their own “software factories.” These were a series of agentic software development tools that plugged into their software development processes right next to – or even inside of – the coding harness, CI/CD, and observability monitoring. For example, this is what OpenAI’s version looks like:
Ramp’s version has many similarities:
Many companies have similar “software factories:” Uber, Stripe, Monzo and others have built systems like cloud coding harnesses, custom AI code review tools, agentic production monitoring, and “AI SRE” tools. Here’s how Dex Horthy summarized many of the software factories:
But is it truly a new realization of the “software factory” concept, or just improved developer tooling? Looking closely, what I found was superior tooling and more automation options:
- Cloud coding harnesses made it easy for devs and agents to make code changes without local environments
- AI code review tools offer additional “safety nets” with thorough code reviews – although we know code review cannot catch all bugs
- Testing improvements like Ramp’s review agent, Inspect, creating narrated videos of UI fixes
- Agentic automations for deploying code, automated rollouts of feature flags
- Agentic monitoring of production logs
- AI helpers for oncall management
What I saw was improved developer tooling, which is impressive in itself and results in a lot more code generated by AI agents, and much faster. This means there’s a lot more code for devs to review, and makes human code review look like it’s doomed. There’s renewed appetite for formal verification approaches to verify the output of AI agents.
4. Vendors start selling software factories
The question of how real or otherwise “software factories” are is complicated by the fact that vendors have started selling products with the name.
