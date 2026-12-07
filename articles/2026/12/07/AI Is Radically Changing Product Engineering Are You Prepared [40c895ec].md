---
id: "40c895ec616eeaf8"
title: "AI Is Radically Changing Product Engineering: Are You Prepared?"
url: "https://forbes.com/councils/forbestechcouncil/2026/12/07/ai-is-radically-changing-product-engineering-are-you-prepared"
link: "https://forbes.com/councils/forbestechcouncil/2026/12/07/ai-is-radically-changing-product-engineering-are-you-prepared"
source: "Forbes"
domain: "forbes.com"
source_type: "mainstream_news"
collector: "rss"
date: "2026-12-07T11:45:00Z"
published_date: "2026-12-07"
collected_at: "2026-12-07T13:04:59Z"
authors: ["Zi Nean Teoh, Forbes Councils Member"]
language: "en"
summary: "As AI transforms the landscape of product engineering, let's look at some of the benefits and drawbacks of AI in the industry."
tags: ["Innovation", "/innovation", "technology", "standard"]
orgs: []
topics: ["agents & coding", "models & research"]
content_source: "fulltext"
word_count: 1032
paywalled: false
image: "https://imageio.forbes.com/specials-images/imageserve/685c2bb14ab730ec3fe135d9/0x0.jpg?width=960"
discussion_url: null
score: null
comments: null
community: null
---

# AI Is Radically Changing Product Engineering: Are You Prepared?

Forbes · Zi Nean Teoh, Forbes Councils Member · 2026-12-07

By Zi Nean Teoh, VP of Product at RomeAI.
Over my tenure as the vice president of product at RomeAI, I have seen how AI has transformed the landscape of product engineering. Here, I’d like to distill some of my observations on the benefits, the drawbacks and the importance of a well-structured codebase.
Building Great Products With AI
The main draw of AI is its non-deterministic nature, which allows it to personalize responses based on context about a user’s preferences, interests or needs. As a result, I’ve found that customer-facing AI is most useful in situations where users provide varying inputs and expect responses tailored to their specific requests.
At RomeAI, for example, one of our customers wanted to know their ROI at Walmart in the southeastern U.S. last quarter. Our product would need to run a specialized query against their data to answer this question. This is fine at the scale of one question, but it quickly becomes impractical for engineers to write individual queries for every customer request. Instead, we built an AI agent into our product and connected MCP tools to grant access to that customer’s data.
This approach allows customers to ask more varied questions without requiring engineers to build a separate query for each request. It also changes how users interact with the underlying data, shifting some routine information-gathering from direct conversations with colleagues to self-service tools. However, the usefulness of this approach still depends on the quality of the available data and the agent’s ability to interpret each request accurately.
AI is also particularly effective at processing large volumes of textual data, such as documentation and research. This makes it useful for surfacing insights across information that would otherwise take users considerable time and effort to review. By helping users move past low-level details, AI allows them to focus on higher-value work.
I’ve seen a similar application in email-based communication, which is an important part of our work. By combining relevant customer-specific information with context from enterprise resource management systems, we can help users account for information across different sources when managing routine communications. 
The Pitfalls Of AI
While an advantage of AI is its non-deterministic nature, this variability can be a limitation for tasks requiring consistent, reproducible results, such as precise mathematical computations.
AI also relies heavily on the context it is given. In general, our agents have a lot less context than we think. This can lead to hallucinations or misinformation, both of which can be very damaging. Therefore, AI should not make any high-stakes decisions on its own.
Approving or denying a rescheduling request from a supplier is one decision we have to make at RomeAI. If mishandled, this could delay or even shut down production at several factories. Instead of allowing AI to directly approve or deny this request, we use AI to show a suggested decision based on data-driven context of downstream effects of this rescheduling but let a human make the final call.
A lack of context for AI can also give it tunnel vision, which makes it difficult for AI to predict all the edge cases or failure modes that your application needs to handle. Consequently, any AI-related changes to your reliability and availability layers should require a human with proper domain knowledge in the loop.
The Importance Of AI-Ready Codebases
A well-structured codebase with good coding patterns can be the difference between 10 agents shipping 100 times the features at record speed and a tangled mess of incomprehensible errors. While there are many good ways to structure a codebase, most of the advice boils down to designing an intuitive codebase.
First, since folders provide a direct hierarchy of all your code, you should ensure that this hierarchy makes sense. If you were to represent your entire repository as a graph, can you intuitively grasp what each branch and major sub-branch is responsible for? Using the folder structure as a crude mental model of your app, you should be able to deduce your core product from just the main folders and subfolders. For example, say you are looking at a codebase with this folder structure:
• /src
• /agent-harness
• /database
• /entities/calls
This suggests an application built around an AI agent that interacts with calls and stores related information, providing a useful starting point for understanding the product, even if the specific workflows aren’t immediately clear.
Another advantage of clear folder structure is that it becomes easy to trace the logic flow of any feature through the codebase, even for your most junior engineer. This is important because it means that all the knowledge you need in order to understand the main workings of the code is stored in the codebase rather than in your engineer’s heads, which then means that an AI agent does not need much prompting to contribute good code to that repository. 
In general, the less intuitive your codebase, the more resources you will waste on confusion or failures. In his book Design of Everyday Things, Don Norman talks about Norman doors as an example of bad design. If you’ve ever tried to push a door open only to realize it’s meant to be pulled, that’s a Norman door.
If your codebase is littered with these doors, an AI agent trying to push it open might believe that the reason why the door doesn’t open is that it is not using enough force, and so it might try to push harder until it breaks the door.
Conclusion
I find it helpful to think of AI as an incredibly smart librarian manning the vastest library that humans have ever cataloged. This makes AI an incredible generalist—it can reliably answer unstructured requests by pulling from appropriate resources. 
However, this also means that AI should not be expected to have any special domain knowledge. It can only look something up if nudged, but it doesn’t inherently have the understanding and context of someone who has spent multiple years working in any particular field. AI may miss things that seem obvious or suggest things that are incompatible with your product vision, and it is up to you to ensure that you can filter the good from the bad.
