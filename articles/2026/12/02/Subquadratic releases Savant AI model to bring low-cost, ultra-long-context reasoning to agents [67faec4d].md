---
id: "67faec4d184cd6e6"
title: "Subquadratic releases Savant AI model to bring low-cost, ultra-long-context reasoning to agents"
url: "https://siliconangle.com/2026/12/02/subquadratic-releases-savant-ai-model-to-bring-low-cost-ultra-long-context-reasoning-to-agents"
link: "https://siliconangle.com/2026/12/02/subquadratic-releases-savant-ai-model-to-bring-low-cost-ultra-long-context-reasoning-to-agents"
source: "SiliconANGLE"
domain: "siliconangle.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-02T07:30:00Z"
published_date: "2026-12-02"
collected_at: "2026-12-03T13:06:55Z"
authors: ["Kyt Dotson"]
language: "en"
summary: "Subquadratic releases Savant AI model to bring low-cost, ultra-long-context reasoning to agents - SiliconANGLE ..."
tags: []
orgs: ["Anthropic", "OpenAI", "Amazon"]
topics: ["models & research", "business & funding", "agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 1125
paywalled: false
image: "http://www.bing.com/th?id=ONUT.A9i-JTNieThDrKXovM1HNQ&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Subquadratic releases Savant AI model to bring low-cost, ultra-long-context reasoning to agents

SiliconANGLE · Kyt Dotson · 2026-12-02

Subquadratic releases Savant AI model to bring low-cost, ultra-long-context reasoning to agents
Subquadratic Inc., a company developing novel generative artificial intelligence models, today announced the release of Savant, an AI model that combines a 4-million-token context window with powerful reasoning capabilities.
As AI agents take on longer-running tasks, they draw in more data, so they must “remember” more as they run. As a large language model runs, it builds context; this requires it to reason over more data, and this “window” means it must scale attention across scattered information from numerous sources.
Even the largest frontier models from leading developers such as OpenAI Group PBC and Anthropic PBC currently reach only 1 million tokens in context, and even they aren’t accurate at peak usage, so they can use only a fraction of that amount. Financial institutions looking at years of documents or coding agents working with exceptionally large repositories must break the information into smaller, curated chunks to fully digest it.
“The main reason an enterprise builds an AI product in the first place is typically that they have differentiated data, and so the value is AI being able to take that data and turn it into insights, into question answers, into actions taken, into code written, so on and so forth,” co-founder and Chief Executive Alex Whedon told SiliconANGLE in an interview.
The problem is that filtering data into a smaller window to fit the questions you expect to answer means that later, when you ask other questions, you’re missing the data you need. Suddenly, you must wait while new data is retrieved.
According to Whedon, the enterprises Subquadratic has worked with typically limit themselves to about 100,000 to 200,000 tokens, even when using models that can accept up to 1 million. The company has found that encouraging customers to provide substantially more information can improve the performance of their existing applications.
In the industry, the problem underneath is known as “context rot.” This represents a challenge for processing extremely large amounts of data. To address this, a strategy known as retrieval-augmented generation, or RAG, has been created, where another model selects smaller document chunks to feed into the context window each time, choosing those most likely to answer the question without filling it entirely. However, with a larger window that can be filled as much as possible, this isn’t necessary.
Traditional transformer-based AI models use dense attention, meaning every token in a context window is weighed against every other token to determine their relationships. As the amount of information fed into the model grows, the computational overhead grows quadratically: doubling the number of tokens quadruples the work attention must do.
Subquadratic takes a different architectural approach using sparse attention, allowing the model to focus its computational resources on meaningful relationships between tokens rather than examining every possible connection. This lets the company scale the amount of information its models can reason over without incurring the same steep increases in cost and latency.
Starting with 4 million tokens and moving to 12 million
Subquadratic launched with $29 million in seed funding in May, offering a 12 million-token context window AI model named SubQ, based on its subquadratic architecture, but why is its newest model only starting at 4 million tokens?
Whedon said he wanted customers to adjust to the extremely large window first. Saturating 4 million would give them a chance to understand the capabilities and provide the company with necessary feedback on Savant before expanding further. With the model’s general availability, this will give Subquadratic time to fine-tune its operation alongside 20 design partners.
“We’ve also seen that it takes people a while to figure out how to adjust from a world where they’ve been trying to, let’s say, token ‘min max’ their usage into like a ‘token maxing’ or what we like to call a ‘context maxing’ paradigm,” Whedon said.
Whedon added that Savant scored 92.6% across the 13 benchmarks on the RULER Leaderboard at its full 4 million-token context length.
As for why he called it Savant, he said the name just came to him because the word refers to a person who is very knowledgeable or intelligent about something – essentially about to reason over a lot of data, like the company’s model.
Cheaper, scalable context inference
With its launch today, Savant will become the company’s first generally available LLM.
Savant will be available through Subquadratic’s own platform, Amazon Web Services Inc.’s SageMaker JumpStart and BaseTen Labs Inc. The company is also seeking distribution through OpenRouter Inc. Pricing will be 10 cents per million input tokens, 50 cents per million output tokens and one cent per million cached tokens.
For readers unfamiliar with LLM pricing, processing the full uncached context window – something unlikely to happen during a usual run – at the quoted price would run about 40 cents, excluding output tokens.
“Our token costs are the same no matter what and the reason why [competitor] costs go up is that they are based on the transformer architecture and that has that quadratic cost, and we don’t have that,” Whedon said.
This matters especially because traditional transformers get more expensive the more tokens you dump into the context window. Whedon went on to claim that Savant would be 20 times cheaper than Anthropic’s Sonnet at larger input sizes.
Although Savant represents Subquadratic’s most broadly available attempt yet to demonstrate the advantages of its new architecture, Whedon said the company’s ambitions extend beyond changing how AI models process context. Next year, the company intends to introduce what he calls “attention-free architectures,” part of a longer-term effort to upend the dominant technology behind today’s generative AI models.
“We want to basically rip and replace the infrastructure upon which AI is built today, and this is like a first step towards that,” Whedon said.
Image: Pixabay
A message from John Furrier, co-founder of SiliconANGLE:
Support our mission to keep content open and free by engaging with theCUBE community. Join theCUBE’s Alumni Trust Network, where technology leaders connect, share intelligence and create opportunities.
- 15M+ viewers of theCUBE videos, powering conversations across AI, cloud, cybersecurity and more
- 11.4k+ theCUBE alumni — Connect with more than 11,400 tech and business leaders shaping the future through a unique trusted-based network
Are you an AWS customer? Support SiliconANGLE financially by buying your AWS services from our Marketplace portal page and links: https://siliconangle.com/aws-marketplace/
About SiliconANGLE Media
Founded by tech visionaries John Furrier and Dave Vellante, SiliconANGLE Media has built a dynamic ecosystem of industry-leading digital media brands that reach 15+ million elite tech professionals. Our new proprietary theCUBE AI Video Cloud is breaking ground in audience interaction, leveraging theCUBEai.com neural network to help technology companies make data-driven decisions and stay at the forefront of industry conversations.
