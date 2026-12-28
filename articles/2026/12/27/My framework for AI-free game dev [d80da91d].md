---
id: "d80da91d8519917f"
title: "My framework for AI-free game dev"
url: "https://joelotter.com/posts/2026/12/ai-free-dev"
link: "https://joelotter.com/posts/2026/12/ai-free-dev"
source: "Joel Auterson"
domain: "joelotter.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-27T22:34:42Z"
published_date: "2026-12-27"
collected_at: "2026-12-28T13:04:42Z"
authors: ["JayOtter"]
language: "en"
summary: "I don’t use generative AI when I make games with Bearwaves. I’m not going to spend too much time litigating the why of that, because I’m assuming if you’re reading this you’re not coming here to be convinced from either direction and frankly I’m so tired, but to summarise:\n- I dislike these companies and do not wish to give them money.\n- I hate the environmental, societal and cognitive impacts…"
tags: []
orgs: ["Google"]
topics: ["policy & regulation", "jobs & society", "agents & coding", "search & media"]
content_source: "fulltext"
word_count: 1279
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51078967"
score: 27
comments: 12
community: "Hacker News"
---

# My framework for AI-free game dev

Joel Auterson · JayOtter · 2026-12-27

I don’t use generative AI when I make games with Bearwaves. I’m not going to spend too much time litigating the why of that, because I’m assuming if you’re reading this you’re not coming here to be convinced from either direction and frankly I’m so tired, but to summarise:
- I dislike these companies and do not wish to give them money.
- I hate the environmental, societal and cognitive impacts of the use of this technology.
- I find the idea of programming being something I now need to pay an ongoing fee to participate in to be abhorrent.
- I still don’t like the code they produce, though I suspect that will probably change this year, alas.
- I don’t really enjoy the process of it and I’ve always made games for fun and education as well as for the end product. I wrote about this earlier this year and it got a lot more attention than I expected which was scary. I still have not read the HN comments.
Local open-weight models address some of these concerns, particularly the first two. I may experiment with them a bit more on some private personal projects (not been hugely impressed so far) but, for the foreseeable, Bearwaves is a no-AI game studio.
The reason I wanted to write this was because I’ve seen a few comments about the place, from folks on all sides of the argument, that I find to be unhelpful, confusing or misinformed.
Here’s what I mean when I say Bearwaves doesn’t use generative AI. Feel free to use it as a starting point for your own studio’s policy, or sent it to people when they make stupid arguments. Please just don’t yell at me about it because, again, I am so tired.
Scopes
I used to work in climate tech - specifically in carbon accounting - and when we talked about emissions we talked about Scopes 1, 2 and 3. These are, to oversimplify:
- Directly releasing CO2 or other greenhouse gases. You’re probably burning stuff.
- Indirectly causing carbon emissions. You’re probably using electricity, and someone else is burning stuff on your behalf.
- Everything else, really.
Scopes 1 and 2 are very directly within a company’s control. Scope 3 is all about your supply chain.
I don’t think this translates directly into AI usage but, to give it a go, your AI usage scopes are:
- You’re using AI. You’re engaging with an agent, a chatbot, Google’s summary, whatever. This is directly within your control (or your employer’s).
- You’re using or paying for tools or services which are almost certainly doing LLM shit in the background somewhere. A lot of third-party data platforms work like this these days, as well as tools like automated vulnerability scanners.
- You’re using third party tools or dependencies which may have been made with AI assistance.
My definition of no-AI game development is that we have no Scope 1 usage, we aren’t aware of us having any Scope 2 usage and we will try to continue not to have any1, and when it comes to Scope 3 we just have to accept that we try our best. I think when it comes to AI disclosure, Scope 1 is what you disclose, along with any known Scope 2 if we’re aligning with the GHG Protocol.
The line between my Scopes 2 and 3 here is clearly a lot fuzzier than the carbon one, but they do provide a nice segue into my least favourite of the Stupid Arguments.
“But you use Linux and that’s got AI code in it-”
I hear variations of this one so much.
- Linux/macOS/whatever has some AI-assisted code in it so by using it you’re using AI
- IDEs have AI plugins or chat panels so if you boot IntelliJ you’re an AI user
- Epic are all-in on AI so any Unreal project is definitionally an AI project
- Adobe tools all have AI baked in now
I find this argument to be nonsensical. It is ludicrous. It’s just that Bors comic2. If I’m in a very charitable mood I think part of it comes from similar responses to AI art, but I simply don’t think that AI-generated code is in some way radioactive or, like, makes you guilty by association. The problem is in running the damn machine.
At Bearwaves, we have our own game engine, Growl. Many of our third-party vendored dependencies were added before the LLM age, but it’s very likely that a number of them now have an AI contribution policy that differs from my own.
If these projects were fully given over to irresponsible development practices then I would switch, but I try not to invest too much mental energy into this because if we start defaulting to mistrusting maintainers then AI will have finally killed open-source. I trust these projects to maintain their high quality bar, and their AI policy is not something over which I have any control. I do not consider my engine using these third-party dependencies to be AI usage on my part.
This argument gets brought out a lot as a sort of thought-terminating cliché and I hate it. Stop doing it and stop trying to argue with people who deploy it.
Some practical considerations
Peter Molyneux said a couple months ago that it’s “almost impossible to code now without using AI”, which is such a silly statement that I’m not even going to try to unpack it. However, it is true that it’s harder to avoid now, if only because of things like Google Search’s automatic AI summary. I don’t think anyone who reads a Google AI summary is forever poisoned by blood knowledge but here are a few things I do to try and retain my sanity a bit:
- I use DuckDuckGo for search. I used to use their “NO AI” mode but I discovered you can just turn off the AI summary on the normal one, which is helpful on mobile.
- I got way better at using manpages. These are available offline and usually written directly by maintainers, so the intent comes through as well as the raw info. The RTFMers were right all along, it seems.
- I’ve also gotten better at actually reading the source code of the libraries I use. I confess I used to do this as a last resort if documentation and Stack Overflow both failed me but nowadays I’m doing it far sooner in the process. I think I’m a better programmer as a result, and this is something I’d really lose if I let an LLM do it.
2027
I have found 2026 to be an abysmally hard year. It’s been really hard to not become incredibly defeatist about all this. I understand why some people have.
I think 2027 will be more of the same, though hopefully more of a gradual descent into madness than the big shock of agentic coding. I will probably need to use AI a lot in my day job. What won’t change, for me, is that I will keep writing code myself on my game projects, and I will continue to not give Sam Altman a penny. I am battening down the hatches, but every time I see someone say “nah, I’m still writing code” it warms my heart. If you have your own takes on this I’d love to hear them.
Thanks for reading.
- Some of this is unavoidable. If we had a bigger API surface I’d certainly be considering a vulnerability scanning service on the server because I think user safety trumps my personal ethics. ↩︎
- https://thenib.com/mister-gotcha/ ↩︎
