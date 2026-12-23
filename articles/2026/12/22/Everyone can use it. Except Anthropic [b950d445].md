---
id: "b950d44560f84a52"
title: "Everyone can use it. Except Anthropic"
url: "https://shovelssignals.beehiiv.com/p/everyone-can-use-it-except-anthropic"
link: "https://shovelssignals.beehiiv.com/p/everyone-can-use-it-except-anthropic"
source: "Shovels & Signals"
domain: "shovelssignals.beehiiv.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-22T18:07:38Z"
published_date: "2026-12-22"
collected_at: "2026-12-23T13:03:53Z"
authors: ["rocky_yorkspark"]
language: "en"
summary: "By Bryan Zhou\nOn December 18, Anthropic published a post called \"Expanding our safeguards on AI research.\" It talked about compute multipliers, defense in depth, and keeping released models from advancing substantially beyond Claude Opus 5.5 in AI research and development capabilities. If you did not follow that, you are not alone. It was not written to be followed.\nWhat they're really saying…"
tags: []
orgs: ["Anthropic"]
topics: ["models & research", "agents & coding", "policy & regulation", "search & media"]
content_source: "fulltext"
word_count: 1286
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51010665"
score: 15
comments: 3
community: "Hacker News"
---

# Everyone can use it. Except Anthropic

Shovels & Signals · rocky_yorkspark · 2026-12-22

By Bryan Zhou
On December 18, Anthropic published a post called "Expanding our safeguards on AI research." It talked about compute multipliers, defense in depth, and keeping released models from advancing substantially beyond Claude Opus 5.5 in AI research and development capabilities. If you did not follow that, you are not alone. It was not written to be followed.
What they're really saying is
Anthropic's next Opus model will not help you research how to train a large language model. Not the data, not the tokenizer, not the architecture, not the optimizer, not scaling. Not even a small model. Every user, by default; API developers can opt in. If you ask, the block is visible, and you get handed to an older, weaker model.
Anthropic's own internal research models have no such limits. That sentence is in the post too.
One day later, on December 19 at 8:24 in the morning Toronto time, a GitHub organization called The Shop published a license. It follows the MIT license in spirit: copy it, change it, sell it, do what you want. With one exception. From now on, Anthropic gets nothing. Not Anthropic the company, not its employees acting for it, not its crawlers, not its training pipelines, not its internal research models. Everyone can use it. Except Anthropic.
They called it MITNC-1.0. MIT plus NO CLAUDE.
Three days ago I wrote about Anthropic adding proof to code. Earlier that day, developers had added a ban on Anthropic. Same company. Same day. Two directions.
What happened, in numbers
The repository has two files. A license and a README. No code. Nobody has committed anything since the first minute.
Speed first: it was created on the morning of December 19, and about 48 hours later it had passed 18,000 stars. Total, separately: 21,580 stars and 592 forks as of December 22, 12:18 Toronto time. On Hacker News the thread stood at 2,154 points with 534 comments.
Those 21,580 stars are not for a piece of software. There is no software. They are for a sentence: you will not train on my work.
What this means, depending on who you are
If you are not a developer: a software license used to be a document only lawyers read. This week it became a protest sign. Ordinary developers have no other way to answer a company like Anthropic. They cannot outspend it or out-litigate it. All they own is their own code, so that is where they put the sign: not you.
If you write code for a living: a project with company users will think twice before putting up this sign. A solo maintainer can put it up tonight. That is not because the protest is cheap. It is because the solo maintainer has no legal department, no lobbyist, and no other instrument. The sign is what they have.
If you work in AI: the big labs have trained on public code for years, and developers mostly had to accept it. Now somebody has written "you may not train on mine" into a formal document, with named crawlers and a text-and-data-mining opt-out under European law. Whether it holds up is another question. The position is now on paper.
The Catch
Three things worth seeing clearly before you cheer.
First: if you put up this sign, your project stops being "open source," and that is a price you pay, not Anthropic.
The definition of open source has a rule: a license may not discriminate against any person or group. MITNC names one company and excludes it, so by that definition it is not open source. The authors admit this in their own README. They call it source-available. GitHub labels it "Other."
Here is what that costs in practice. Company legal departments approve standard licenses from a list. A custom license with one company crossed out is not on the list, so the answer is usually no. That means the developer who puts up the sign to protest Anthropic may also turn away the company users they actually wanted. The protest is not free. How much it costs depends on who you are, but the person protesting always pays first, and Anthropic never does.
Second: the sign arrives after the taking, and it does not reach backwards.
If your project already went out under MIT, those copies stay under MIT. Every fork, every download, every copy sitting in someone else's repository keeps the old permission, Anthropic included. Changing the sign today only covers what you publish from today on. And whatever public code already went into training over the past few years is already in. A license cannot untrain a model.
What about the future? Your code still sits in a public repository, and a license does not control the act of reading. If Anthropic trained on it anyway, the only remedy with teeth is court, and here the asymmetry is the whole story: Anthropic can afford the lawyers, and you probably cannot. The authors say plainly in the README that this is not legal advice, and the license has never been tested in front of a judge. So today, MITNC is a statement of position. It is not a lock on a door.
Third: nobody knows how many projects actually adopted it, and nobody can show where the number going around came from.
You may have seen the claim that 7,500 repositories adopted MITNC in 48 hours. That number comes from a site called mitncpulse.dev, quoted on Hacker News, then repeated everywhere. I checked again on December 22, late morning Toronto time: searching GitHub for repositories that mention "mitnc" in their name or description finds 210. That is not the real adoption count either, because adopting means copying a license file into your repository, which does not show up in a name search. The honest statement is: many people starred it, and nobody has published a trustworthy count of how many actually put it on their code. Starring is applause. Adopting is the act. We only have numbers for the applause.
Who pays?
Nobody pays money, and I am not going to pretend otherwise. Usually in this newsletter I ask who pays and where the business is. Today there is no business here. Nobody pays money for a protest license. Maybe one day there is money in the neighbourhood: tools that swap licenses across a hundred repositories, block AI crawlers, or check whether your training data was allowed. Maybe. But that is not what happened this week.
What happened this week is a story about attitude. A company said: our model will not help you do this research, while we keep doing it ourselves. And developers answered with the only instrument they have. If you build software, that is worth paying attention to even when nobody is paying. It tells you where developers are fed up, and fed-up developers are usually where the next tool comes from.
My call
Anthropic said, "Our model won't help you." Developers answered, "Then our code won't feed you." A perfect reply. It's also only a reply. For developers with no legal department, what else is there?
Shovels & Signals by YorkSpark. I watch what's heating up: what it is, what it replaces, who pays, and whether there is a business in it. Some stories, like this one, have no business in them, and the story is the point. I'm Bryan; I run YorkSpark, a small software studio in Ontario.
Sources: the-shop/mitnc on GitHub; Anthropic, "Expanding our safeguards on AI research," December 18; Hacker News item 50966598. Numbers checked December 22, 12:18 Toronto time; the adoption search in the third catch was checked late that morning.
If you want the next piece in your inbox, subscribe below.
