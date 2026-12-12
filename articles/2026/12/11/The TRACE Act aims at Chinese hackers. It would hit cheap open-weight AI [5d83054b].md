---
id: "5d83054bf8aad8d3"
title: "The TRACE Act aims at Chinese hackers. It would hit cheap open-weight AI."
url: "https://thenewstack.io/trace-act-chinese-open-weight"
link: "https://thenewstack.io/trace-act-chinese-open-weight"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-11T18:03:33Z"
published_date: "2026-12-11"
collected_at: "2026-12-12T13:04:23Z"
authors: ["Matthew Burns"]
language: "en"
summary: "A new bill introduced in Congress would require anyone who wants to download some open-weight LLMs to provide their name, phone number, and affiliation. That’s a bad trade. \n\n This week, OpenRouter and Vercel published their annual AI usage reports, showing how many open-weight models were used and adopted this year. The numbers show a clear trend: Open-weight models are being used by more…"
tags: ["AI", "AI Models", "AI Strategy"]
orgs: ["China", "Anthropic", "US government", "OpenAI", "Google", "Hugging Face", "Alibaba", "DeepSeek"]
topics: ["agents & coding", "models & research", "policy & regulation"]
content_source: "summary"
word_count: 1196
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# The TRACE Act aims at Chinese hackers. It would hit cheap open-weight AI.

The New Stack · Matthew Burns · 2026-12-11

A new bill introduced in Congress would require anyone who wants to download some open-weight LLMs to provide their name, phone number, and affiliation. That’s a bad trade. 

 This week, OpenRouter and Vercel published their annual AI usage reports, showing how many open-weight models were used and adopted this year. The numbers show a clear trend: Open-weight models are being used by more developers and companies than ever, and the TRACE Act would impose serious restrictions on these low-cost options. 

 Reps. Josh Gottheimer, a New Jersey Democrat, and John Moolenaar, a Michigan Republican who chairs the House Select Committee on China, introduced the TRACE Act on December 9. It would require platforms like Hugging Face and GitHub to collect the name, country, affiliation, verified email, and phone number of anyone who wants to download a covered model. These platforms would have to keep records of the downloads, including the date and time of each download and the downloader’s IP address. 

 The TRACE Act is being pitched as a way to catch hackers. The press release says Chinese state-backed hackers are already using free, widely available open-source AI tools to automate attacks on American targets, and that investigators can’t trace who downloaded them. 

 The sponsors pointed to this summer’s water utility attacks, a Google report on hackers using AI agents in multistage intrusions, and an FBI warning about AI-assisted attacks on U.S. agencies and businesses to make the case for requiring platforms to record who downloads certain AI models and hacking tools. 

 But the bill ( PDF ) reaches well past hacking tools. A foundation model from a Chinese company could be covered simply because of its size, based on a threshold set by the Commerce Department. Size alone would subject it to the rules, even if it wasn’t built or used for hacking. 

 And derivatives count, too. The bill specifically names fine-tuned, distilled, merged, and quantized models in its definition of derived models. Depending on the arbitrary number the Commerce Department sets, that could include, for example, the compressed versions of Qwen that a lot of developers now run locally. 

 Open-weight models are quickly gaining use 

 OpenRouter’s State of AI 2026 report shows open-weight models accounted for 31% of its token traffic in early December 2025. As of late November 2026, they account for 78%. Seven of the top ten open-weight labs on OpenRouter are based in China, and together they account for 83% of the open-weight tokens OpenRouter measured. 

 Vercel saw a similar shift across its AI Gateway this year. The company’s year-end report shows that open-weight models went from 7% of token volume in December 2025 to 62% in November 2026. 

 Open-weight models now handle most tokens on OpenRouter and Vercel 
 Share of each gateway’s monthly tokens processed by open-weight models, December 2025 to November 2026 

 OpenRouter 
 Vercel AI Gateway 

 25% 50% 75% 100% 0% 
 
 39% 7% 75% 62% 

 Dec Jan Feb Mar Apr May Jun Jul Aug Sep Oct Nov 

 Sources and notes 
 
 OpenRouter, State of AI 2026 : monthly averages of weekly shares, excluding stealth models. The weekly share rose from 31% (week of Dec. 1, 2025) to 78% (week of Nov. 23, 2026). 
 Vercel, The State of Production AI in 2026 : monthly share of AI Gateway tokens. 
 Spend: in November, open-weight models took 29% of spend on OpenRouter and 31% on Vercel (Vercel estimates spend at list prices). 
 The two gateways serve different customers, so their numbers aren’t directly comparable. 

 Agents are driving much of this token use. OpenRouter says agents accounted for 79% of the tokens it tracked in November, up from 19% in December 2025. An agent can work nonstop, chewing through millions of tokens as it navigates through a codebase. That can get very expensive on a frontier model. 

 Meanwhile, developers are finding that models from DeepSeek, Qwen, or Kimi can do much of that agentic labor for a fraction of the cost, and they reserve the latest models from OpenAI or Anthropic for harder problems. 

 Benchmarks show that the best frontier models still outperform the best open-weight models (most of the time). But real-world problems are often more manageable than tough benchmarks, and benchmarks also highlight the cost gap. An October analysis from Hugging Face and OpenRouter showed Moonshot’s Kimi K3.1 Pro scored 46 on the Artificial Analysis Intelligence Index, compared with 65 for Anthropic’s Claude Fable 5.2. But Kimi K3.1 Pro cost $3.68 per benchmark task, compared with $26.54 for Fable 5.2. 

 The TRACE Act targets model downloads rather than inference API calls, but the usage data shows the commercial importance of the models Congress wants to regulate. 

 American companies are making money off Chinese models 

 Most of the money spent on Chinese open-weight models already goes to American companies. For example, in November, US-based inference providers took 96 cents of every dollar spent on Chinese open-weight models through Vercel’s AI Gateway. That’s up from just 9 cents last December, reports our own Paul Sawers . He notes U.S. hosts passed the halfway mark on spending back in July 2026. 

 Chinese labs are building the models, and American companies like Baseten and Fireworks AI host them and sell access. Developers, in turn, get inexpensive inference that meets their security and compliance requirements. Paul quotes Jason Andersen, an analyst at Moor Insights & Strategy, who compares it to Linux, where cloud providers make far more money hosting the open-source operating system than the commercial distributions ever did. 

 US hosting doesn’t settle every security question. Andersen says enterprises still need to check what data reaches the LLM model. But the open market already built the arrangement that security-minded buyers asked for, and it did so without a federal-mandated registry. 

 OpenAI, Anthropic, and Google all produce premium models, and they carry a premium price. Making competing open-weight models harder to obtain could give those companies a significant advantage while adding serious compliance costs for other American businesses. 

 Congress is targeting the wrong thing 

 Model weights are just files. Once they’re public, copies spread beyond the original host. A registration record can tell investigators who downloaded a model from Hugging Face, but it doesn’t tell them who later used a copy in an attack. 

 When Hugging Face disclosed an autonomous cyberattack on its systems in July, it said commercial frontier models blocked its requests to analyze the forensic evidence. So it turned to a self-hosted copy of GLM-5.2, a leading open-weight model from Chinese lab Z.ai. Running it in-house also kept incident data and credentials out of Hugging Face’s systems. 

 The TRACE Act already suggests a narrower fix. Lawmakers could aim it at purpose-built hacking tools instead of using parameter counts, which sweep in general-purpose models and their derivatives. 

 Remember the storylines from early 2026, when organizations got massive AI bills? Chinese labs are earning their spot in developers’ workloads and stacks by shipping capable, inexpensive models. And American companies are using them to cut the cost of building and shipping AI products. 

 Congress should want American AI labs to win those developers back the same way. 

 The post The TRACE Act aims at Chinese hackers. It would hit cheap open-weight AI. appeared first on The New Stack .
