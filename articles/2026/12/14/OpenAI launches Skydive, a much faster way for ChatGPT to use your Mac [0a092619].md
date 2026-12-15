---
id: "0a09261975101887"
title: "OpenAI launches Skydive, a much faster way for ChatGPT to use your Mac"
url: "https://mashable.com/tech/openai-launches-skydive-faster-way-to-use-chatgpt"
link: "https://mashable.com/tech/openai-launches-skydive-faster-way-to-use-chatgpt"
source: "Mashable"
domain: "mashable.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-14T21:02:50Z"
published_date: "2026-12-14"
collected_at: "2026-12-15T13:04:41Z"
authors: ["Chance Townsend"]
language: "en"
summary: "OpenAI has announced the launch of Skydive on Monday, a new way to have ChatGPT operate your Mac while you tell it what to do, either out loud or by typing. In a blog post published Dec. 14 , OpenAI describes Skydive as a new interface for computer use and claims it runs more than 10 times faster than ChatGPT's existing computer-use feature . Skydive runs on GPT-6.1 Terra , the mid-sized model…"
tags: []
orgs: ["OpenAI", "Google", "Anthropic", "Microsoft", "Apple"]
topics: ["models & research", "products & launches", "safety & ethics", "agents & coding"]
content_source: "fulltext"
word_count: 1446
paywalled: false
image: "http://www.bing.com/th?id=ONUT.Iqj4TCzouR3YN7sOrQPzYQ&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# OpenAI launches Skydive, a much faster way for ChatGPT to use your Mac

Mashable · Chance Townsend · 2026-12-14

OpenAI launches Skydive, a much faster way for ChatGPT to use your Mac
OpenAI has announced the launch of Skydive on Monday, a new way to have ChatGPT operate your Mac while you tell it what to do, either out loud or by typing. In a blog post published Dec. 14, OpenAI describes Skydive as a new interface for computer use and claims it runs more than 10 times faster than ChatGPT's existing computer-use feature.
Skydive runs on GPT-6.1 Terra, the mid-sized model OpenAI released Oct. 26. So Skydive isn't a new model. It's new software built around an existing one, designed to make it much faster. In a rare company livestream, led by Product & Engineering Manager Ari Weinstein, OpenAI showed off several admittedly impressive demos of Skydive in action.
To start, Skydive wrote text directly on the screen and changed its color on command. It opened Chrome to play the puzzle game 2048, first following Weinstein's spoken directions move by move, then playing on its own at whatever speed he asked for. In Gmail, it drafted an email, then turned it into a haiku and formatted it as instructed. It also scrubbed through videos on the computer.
You May Also Like
The quirkiest demo used Photo Booth. Skydive kept score of a game of rock, paper, scissors, showed names and scores on screen, and snapped a photo whenever someone won. OpenAI says the model can tell background conversation apart from instructions meant for it.
If those demos were truly live, Skydive is impressively fast. One of OpenAI's big pitches for Skydive is as a creative collaborator. For example, in an Adobe Illustrator demo, the team had Skydive sketch clocks and suggest ways to improve the drawing. It was a basic clock more than anything — produced by following simple instructions. That could make pro software more approachable to beginners, but the demo didn't show much skill or creativity yet.
OpenAI also made a case for Skydive as an accessibility tool, presenting a video featuring Danny Kurtzman and Steve Way, co-founders of The Good Bad Things, a platform focused on disability storytelling. In the video, they use Skydive to edit a video in Adobe Premiere Pro without ever touching the computer.
What is computer use?
For quick context, "computer use" is the industry's term for an AI model that operates software the way a person does. It looks at the screen, then moves the cursor, clicks buttons, and types. Most AI tools connect to apps through behind-the-scenes integrations, which developers have to build for each app individually. Computer use skips that step: if a person can do it by looking and clicking, in theory the AI can too. That's why AI companies treat it as a path to general-purpose automation.
Computer-use agents are also not new. Anthropic launched Claude 3.5 Sonnet with computer use in Oct. 2024. OpenAI followed in Jan. 2025 with Operator, initially only for U.S. subscribers on the $200-a-month Pro plan. Six months later, OpenAI folded it into ChatGPT agent and shut down the standalone version. Google and Microsoft have since released their own computer-use models, including Microsoft's small, on-device Fara-7B, and Google DeepMind's recently shut-down Gemini 2.5 Computer Use.
Nearly all of them worked in a similar way, requiring turn-based actions in which the model takes a screenshot, makes a decision, performs the action, and takes another screenshot. Instead, Skydive streams a live video feed of your desktop to the model, along with a live audio feed of your voice. OpenAI says video, voice, and reasoning run at the same time, which lets Skydive start a task before you've finished describing it.
Skydive is also a culmination of work from Software Applications Incorporated, which OpenAI bought in 2025. The startup is responsible for Skydive's spiritual ancestor, Sky, an unreleased Mac app that could read your screen and act inside your apps. Its founders, including Weinstein, previously built Workflow, which Apple bought and turned into Shortcuts.
Skydive's safety and safeguards
When any model is released, safety is always at the center of the conversation. For Skydive, its speed is where OpenAI's safety researchers had the most concern.
OpenAI's numbers compare Skydive with GPT-6.1 Terra running in ChatGPT's existing computer-use tool. OpenAI states that Skydive reacts to what's on screen 17 times faster on its Default tier and 26 times faster on a pricier Fastest tier. On the Fastest tier, it can click more than 300 times a minute.
On OSWorld 2.1, a benchmark of real-world tasks in desktop software, OpenAI reports that Skydive averaged about 2 minutes per task, compared with 11 minutes for the older setup. OpenAI cites an average human time of 1.6 hours per task. The catch is that OpenAI says Skydive's accuracy on that test was "similar" to the old tool, and it did not publish a score. So, Skydive isn't necessarily better at getting tasks right, just faster at finishing them, per OpenAI's own published testing. Though it should be noted that Skydive's speed is capped by the apps and software it uses.
All that to say, speed is OpenAI's safety concern. As OpenAI explained during the livestream, older computer use was turn-based, and each pause between steps was a natural point to run a safety check. Skydive works continuously, so those pauses are gone, with OpenAI describing the risks of "superhuman speed computer use."
In response, OpenAI says it's rebuilt its safety model from the ground up. A fast first layer screens what Skydive is about to say or do, and anything suspicious goes to a reasoning model that looks more closely. Both run in real time for every user, so a flagged action can be stopped before it happens. During the stream, OpenAI said Skydive is as safe as GPT-6.1 Terra, and possibly safer and better aligned.
The new second layer catches more harmful biology- and cybersecurity-related content than the system it replaces, according to OpenAI's testing. But the new first layer catches a smaller share of harmful biology-related content (90.3 percent, down from 94.6 percent). OpenAI rates GPT-6.1 Terra "High" for biological and chemical risk and "Critical" for cybersecurity on its internal risk scale, the Preparedness Framework. Critical is the top tier.
On privacy, OpenAI says it doesn't keep Skydive's screen video or your audio, and said on stream that it doesn't train its models on them. There's one exception: if a safety check flags something, OpenAI may keep a transcript of what you said, a text summary of what was on your screen, and a log of what Skydive did.
You can stop Skydive with an on-screen button, by pressing Escape twice, or by moving your mouse, since your input always overrides the AI's. OpenAI says Skydive also pauses and asks you to review certain actions first, like sending a message or permanently deleting files.
How to use Skydive
Skydive is rolling out now in the ChatGPT desktop app for macOS. It's available to Pro subscribers outside the European Economic Area, the U.K., and Switzerland, and to Business Premium users worldwide. OpenAI said during the stream that Skydive is expensive to run and that Windows support is coming soon. It also said Plus and Business Standard users will be able to try Skydive over the holidays.
Skydive counts against your existing ChatGPT and Codex usage limits whenever it's acting or listening. If you spent your whole allowance on Skydive, OpenAI says you'd get roughly:
- Pro 100: 5 hours per week
- Pro 200: 10 hours per week
- Pro 500 (Default): 25 hours per week
- Pro 500 (Fastest): 2.7 hours per week
- Business Premium: 5 hours per week
The Fastest tier is only on Pro 500, and it uses up your allowance about nine times faster than Default. To start, update the ChatGPT Mac app, then click the new Skydive icon in the bottom-left corner next to your profile.
Disclosure: Ziff Davis, Mashable’s parent company, in April 2025 filed a lawsuit against OpenAI, alleging it infringed Ziff Davis copyrights in training and operating its AI systems.
Topics Artificial Intelligence ChatGPT OpenAI
Chance Townsend is the General Assignments Editor at Mashable, covering tech, video games, dating apps, digital culture, and whatever else comes his way. He has a Master's in Journalism from the University of North Texas and is a proud orange cat father. His writing has also appeared in PC Mag and Mother Jones.
In his free time, he cooks, loves to sleep, and greatly enjoys Detroit sports. If you have any tips or want to talk shop about the Lions, you can reach out to him on Bluesky @offbrandchance.bsky.social, by email at [email protected], or on Signal at 224-417-6628.
