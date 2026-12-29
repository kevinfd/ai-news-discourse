---
id: "b3b96eb293e5cf58"
title: "What Is a Token Factory? How It Works, Costs and Limits"
url: "https://marktechpost.com/2026/12/28/what-is-a-token-factory"
link: "https://marktechpost.com/2026/12/28/what-is-a-token-factory"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-28T21:47:17Z"
published_date: "2026-12-28"
collected_at: "2026-12-29T13:03:43Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "A token factory is computing infrastructure that produces AI tokens at volume, like a plant produces goods. Power and prompts go in. Tokens come out, and they are metered and sold. \n\n The phrase now covers 3 things. It can mean a data center built for inference, or a hosted service that sells tokens. It can also mean software that helps GPU owners sell tokens. This guide covers all 3, with the…"
tags: ["AI Infrastructure", "AI Shorts", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Large Language Model", "Machine Learning", "Staff", "Tech News", "Technology"]
orgs: ["Nvidia", "Google", "DeepSeek", "Baidu"]
topics: ["chips & infrastructure", "models & research", "products & launches"]
content_source: "summary"
word_count: 3343
paywalled: false
image: "https://www.marktechpost.com/wp-content/uploads/2026/12/what-is-a-token-factory-01-meaning.png"
discussion_url: null
score: null
comments: null
community: null
---

# What Is a Token Factory? How It Works, Costs and Limits

MarkTechPost · Asif Razzaq · 2026-12-28

A token factory is computing infrastructure that produces AI tokens at volume, like a plant produces goods. Power and prompts go in. Tokens come out, and they are metered and sold. 

 The phrase now covers 3 things. It can mean a data center built for inference, or a hosted service that sells tokens. It can also mean software that helps GPU owners sell tokens. This guide covers all 3, with the math, the products and the limits. 

 Key Takeaways 

 A token factory turns electricity and prompts into AI tokens, and is judged on output. 

 The name covers 3 things: facilities, hosted APIs and software for GPU operators. 

 Cost per token depends on hardware price, tokens per second and how busy the GPUs are. 

 Vendor multipliers such as 10x or 35x hold only for 1 model, 1 speed and 1 baseline. 

 For most teams, buying tokens is cheaper than running GPUs until volume is high and steady. 

 What does “token factory” mean? 

 A token factory takes in power and prompts and sends out tokens. 

 A token is a small piece of text, image or audio that a model reads or writes. In English text, 1 token is roughly three quarters of a word. Models read your prompt as input tokens and write their answer as output tokens. 

 A token factory is the place that does this work at scale. NVIDIA describes AI data centers as operating as token factories tied to the energy system. Land, power and buildings decide where they go. Efficiency decides how much they make. 

 Inference is the key word here. Inference means running a trained model to answer requests. Training happens in runs that start and finish. Inference never stops while people use the product, so it looks more like a production line. 

 Here is the example we will follow. A software company wants a short summary of every support ticket. Each ticket is about 3,000 input tokens, including instructions. Each summary is about 300 output tokens. The company sends 100,000 tickets a day. 

 What it does not mean 

 The same words have an older meaning in crypto. On Cosmos blockchains, tokenfactory is a software module that lets any account create a new coin . Those tokens are digital assets. They have nothing to do with AI tokens. 

 A token factory is also not a tokenizer. A tokenizer only splits text into tokens. The factory runs the whole model. 

 Where did the term come from? 

 The name went from 1 product to many in about a year. 

 The idea grew out of “AI factory”, a phrase NVIDIA had already been using. NVIDIA defines an AI factory by its output: intelligence, measured by token throughput . 

 Some sources credit Jensen Huang with introducing “token factory” at GTC in March 2026 . That is when the phrase spread. On stage he pointed at a chart and said, “ This is your token factory .” 

 The name was already on a product, though. Nebius launched Nebius Token Factory on November 5, 2025 , about 4 months before that keynote. It replaced a service called Nebius AI Studio. 

 After GTC, the name moved quickly: 

 April 2026: Rafay released Token Factory for GPU operators , with metering and self-service access. 

 May 2026: Baidu AI Cloud renamed its model service “Token Factory”. 

 June 9, 2026: Saturn Cloud announced a Token Factory platform for GPU clouds. 

 October 2026: Korean telecom KT unveiled KT Token Factory . 

 November 17, 2026: We covered Sarvam Token Factory , which serves open models from India. 

 December 22, 2026: Toronto’s AutoInference launched TokCAN , a “sovereign Canadian token factory”. 

 How does a token factory work? 

 1 request passes through 6 stations. 

 Follow 1 support ticket through the line. The steps are similar at most large providers. 

 Receive. The API checks the key, the quota and the model name. 

 Tokenize. The ticket becomes about 3,000 input tokens. 

 Route. A router looks for a GPU that already holds part of this prompt in memory. 

 Prefill. The model reads the whole prompt and builds its working memory, called the KV cache. 

 Decode. The model writes the summary 1 token at a time, about 300 times. 

 Meter. Input, cached and output tokens are counted and billed. 

 Prefill and decode stress hardware in different ways. Prefill needs raw compute, while decode needs memory bandwidth . Large factories therefore run them on separate GPU pools. Engineers call this disaggregated serving. 

 Why routing and caching matter so much 

 Many requests start with the same text. Our support tickets all share the same instructions. If a GPU already holds that part, it can skip the work. 

 This saves a lot in practice. Sarvam says 95.7% of prompt tokens for DeepSeek V4.1 Flash come from cache. Google reports that better routing doubled the Gemini platform’s cache hit rate , from 35% to 70%. Both are the companies’ own figures. 

 What is inside a token factory? 

 The 5 layers of a token factory. 

 Think of 5 layers, from the ground up. 

 Power and cooling. Power sets the ceiling. NVIDIA says up to 40% can be lost before it reaches the chips at gigawatt scale. 

 Accelerators and network. GPUs or other AI chips do the math. Fast links let many chips serve 1 large model. 

 Inference engine. Software such as vLLM, SGLang or TensorRT-LLM batches requests and runs the model. 

 Orchestration. A control layer routes requests, manages the cache and splits prefill from decode. llm-d and NVIDIA Dynamo work here. 

 Product layer. API keys, rate limits, metering, prices and invoices turn output into a business. 

 The fifth layer is easy to forget. Without it you have a cluster, not a factory that sells anything. It is also what Rafay’s product adds: metering, pricing, quotas and access control. 

 The software tricks that raise output 

 Batching: serve many users in the same pass. 

 Lower precision: store numbers in 8 or 4 bits. See our guide to LLM model formats . 

 Speculative decoding: a small model guesses several tokens and the large model checks them in 1 pass. 

 Mixture of experts: use only part of a large model per token. We explain it in our MoE guide . 

 Cache offload: move KV cache from GPU memory to cheaper storage. 

 Software can matter as much as new chips. For Sarvam 105B, lower precision plus speculative decoding raised throughput about 2.2x . That is Sarvam’s own number. 

 What are the main types? 

 1 name, 3 different products. 

 When someone says “token factory”, ask which of these 3 they mean. 

 Type What it is Who buys it Example Facility A data center designed around inference output Clouds, AI labs, governments NVIDIA’s AI factory designs Hosted service An API that sells tokens from open models Developers and companies Nebius, Sarvam, KT, TokCAN Operator software Tools that turn GPUs into a paid token service GPU clouds and telecoms Rafay, Saturn Cloud 

 A fourth type is starting to appear: the factory in a box. xFusion showed a Token Factory architecture and an appliance called TokenBox at GITEX Global 2026. It targets companies that want to own the hardware. The claims come from vendor-supplied content, so treat them with care. 

 “Sovereign” token factories are hosted services with a location promise. TokCAN, for example, says every GPU serving its traffic is in Canada. It also says it does not keep prompts. 

 Which numbers matter? 

 Volume and speed pull against each other. The curve shape is illustrative. 

 A normal data center is judged on uptime. A token factory is judged on output, speed and cost together. 

 Metric What it tells you Better Tokens per second per megawatt Output from a fixed power supply Higher Cost per 1M tokens What it takes to make the product Lower Time to first token (TTFT) How long a user waits before text appears Lower Tokens per second per user How fast the answer streams Higher Goodput Output that also meets the speed target Higher Error rate Requests that fail Lower 

 Goodput deserves the most attention. It counts only tokens delivered within a service target , such as a maximum wait for the first token. A factory can post a huge total and still feel slow. 

 The trade-off every factory makes 

 Volume and speed pull against each other. Large batches make cheap tokens, but each user waits longer. Small batches feel fast, but each token costs more. 

 NVIDIA gave a clear example in 2025. A 1-megawatt site with Hopper GPUs could make 180,000 tokens per second in total, or serve 1 user at 225 . It could not do both at once. 

 That is why providers sell tiers. The same model often has a standard price and a “fast” price. Our support tickets can wait a few seconds, so the slow, cheap tier fits them. 

 How do the economics work? 

 The seller’s side 

 Idle GPUs raise the cost of every token. Our calculation from NVIDIA’s inputs. 

 1 formula explains most of the business. Both NVIDIA and the InferenceX benchmark use it: 

 cost per 1M tokens = GPU cost per hour ÷ (tokens per second per GPU × 3,600) × 1,000,000 

 NVIDIA filled it in for DeepSeek-R1 in April 2026. These are NVIDIA’s numbers, based partly on InferenceX data. 

 Hopper (HGX H200) Blackwell (GB300 NVL72) Cost per GPU per hour $1.41 $2.65 Tokens per second per GPU 90 6,000 Tokens per second per megawatt 54,000 2,800,000 Cost per 1M tokens $4.20 $0.12 

 The newer GPU costs almost 2x more per hour. Its tokens cost 35x less, because output rose far more than price. If you redo the Hopper sum with the rounded inputs, you get $4.35. The table prints $4.20. 

 The formula hides 1 assumption: the GPU is always busy. Real demand has nights and weekends. At 70% use, the same Blackwell GPU makes tokens at about $0.18 per 1M, not $0.12. At 30% use, it is about $0.41. That is our calculation, and the use levels are illustrative. 

 The buyer’s side 

 What 1,000 support tickets cost at December 14, 2026 prices. 

 Now price the support tickets. On December 14, 2026, DeepSeek V4.1 Flash on Nebius Token Factory listed at $0.30 per 1M input tokens and $1.20 per 1M output tokens . Cached input cost $0.006. 

 Input: 3,000 tokens × $0.30 per 1M = $0.00090 

 Output: 300 tokens × $1.20 per 1M = $0.00036 

 Per ticket: $0.00126 

 Per day, 100,000 tickets: $126 

 If 90% of the input came from cache, the daily bill would fall to about $47. That is 63% less for the same work. The 90% is illustrative, since tickets differ from each other. 

 Buy tokens or rent GPUs? 

 The lowest on-demand B200 price we track was $3.69 per GPU per hour on December 28, 2026. That offer is sold in groups of 8. A full node therefore costs about $708 a day, whether it is busy or not. 

 At $0.00126 per ticket, you would need about 562,000 tickets a day to match that. The node must also be able to serve them all. At 100,000 tickets a day, buying tokens is far cheaper. 

 How is it different from an AI factory or a data center? 

 The main difference is what gets measured. 

 Data center AI factory Token factory Inference API Main job Store data, run apps Whole AI life cycle Produce tokens Give access to a model Includes training Sometimes Yes Usually not No Judged on Uptime, capacity Token throughput Cost per token, tokens per megawatt Price, speed, errors You see it as Servers and storage A site or platform A site or a service An endpoint 

 AI factory is the wider term. NVIDIA’s definition covers data ingestion, training, fine-tuning and high-volume inference . A token factory is the inference part, described by what it ships. Many people, Huang included, use both names for the same building. 

 Inference API is the narrower term. A hosted token factory gives you an inference API. The “factory” label adds the operations behind it: capacity, tiers, metering and often fine-tuning. 

 So is it just a new name for inference hosting? For hosted services, largely yes. The useful part is the shift in what gets measured. You stop counting GPUs and start counting finished output. 

 Which token factories can you use now? 

 Hosted token factories by number of models. Sarvam and KT figures are from launch. 

 This table lists products that use the name, as of December 28, 2026. Details come from each vendor or from launch coverage. 

 Product Type What it offers Location Worth knowing Nebius Token Factory Hosted 60+ open models, fine-tuning, dedicated endpoints EU and US Claims a 99.9% uptime SLA Sarvam Token Factory Hosted 8 models at launch, including Sarvam 105B India On-premise option for enterprises KT Token Factory Hosted 73 models at launch, 7 on domestic servers South Korea Prepaid or postpaid, like a phone plan TokCAN Hosted Open models, reserved or dedicated capacity Canada Zero data retention Rafay Token Factory Software Token-metered APIs for GPU operators Runs on your GPUs Aimed at GPU clouds and telecoms Saturn Cloud Software Fine-tuning, serving, white-label billing Runs on the operator’s GPUs Bills per token or per GPU hour 

 Many strong providers do the same job without the name. Our comparison of inference platforms covers more than 30 hosts. 

 What a call looks like 

 Most hosted token factories copy the OpenAI API format. You change the address and the key, and existing code keeps working. This example follows the Nebius quickstart : 

 import os
from openai import OpenAI

client = OpenAI(
 base_url="https://api.tokenfactory.nebius.com/v1/",
 api_key=os.environ.get("NEBIUS_API_KEY"),
)

reply = client.chat.completions.create(
 model="deepseek-ai/DeepSeek-R1-0528", # pick a current model from the catalog
 messages=[
 {"role": "system", "content": "Summarize this support ticket in 3 lines."},
 {"role": "user", "content": ticket_text},
 ],
)
print(reply.choices[0].message.content) 

 The shared format also makes it easy to leave. Keep the address and model name in a settings file, and you can switch providers in minutes. 

 How are token factories benchmarked? 

 Ask which model, which speed and which baseline. 

 The most cited independent test is InferenceX, from the research firm SemiAnalysis. It runs the same models on many systems and plots throughput per megawatt against speed per user . Its AgentX workload replays long coding-agent sessions. 

 Read the big multipliers with 3 questions: which model, which speed, and compared with what? 

 Claim Conditions Who measured Up to 30x throughput per megawatt Vera Rubin vs GB300, DeepSeek V4 Pro, 160 tokens per second per user NVIDIA, on AgentX 12.6x throughput per megawatt Vera Rubin vs GB200, Kimi K3.1 Pro, about 228 tokens per second per user Nebius, on AgentX Up to 10x tokens per megawatt Vera Rubin vs GB200 NVIDIA 

 All 3 rows describe the same new hardware. The results run from 10x to 30x, because the model, the speed and the baseline differ. 

 The Nebius figure also counts cached prompt tokens as throughput. You can’t compare it with a test that counts only new tokens. 

 Rivals object to some of these comparisons. AMD said NVIDIA’s GTC figures used settings where “each choice favors NVIDIA’s result.” AMD says its MI355X costs less per token in some matched settings. AMD sells the competing chip, so check that claim too. 

 A provider can look good on 1 test and weak on another 

 We saw this in December. Nebius showed 100% uptime for Kimi K3.1 Pro on OpenRouter . In Artificial Analysis agent runs of the same model, 9.7% of its requests failed. PrimaLabs had the lowest cost per task, $2.94, and the highest error rate, 14.5%. 

 Those are readings from 1 day. They can change in a week. The lesson is to test your own workload. 

 Where does the idea fall short? 

 Token prices fell 41% in about 6 months, based on Ramp data. 

 Tokens are not equal. Small models and frontier models both count output in tokens. The value of each token is very different. A cheap model can also use more tokens to reach the same answer. 

 More tokens is not more value. Some companies ranked staff by token use, a habit called tokenmaxxing . It rewards spending, not results. Measure cost per finished task. 

 Prices are falling. Ramp data shows US businesses paid 68 cents per 1M tokens in September 2026 , down from a $1.15 peak in March. That is a 41% drop. It helps buyers and squeezes sellers. 

 Input costs can rise at the same time. Citadel Securities notes that GPU rental rates have climbed while token prices fell. Factories must keep raising output per GPU to protect their margin. 

 Idle GPUs still cost money. A car plant can store unsold cars. A token factory can’t store unsold answers. Empty hours are lost. 

 The label can hide the details. In 2025, Jonathan Ross, then CEO of chip maker Groq, called “AI factory” “a marketing way to make AI sound less scary.” Always ask which model version, precision and region you get. 

 When should you use one? 

 Match the option to your workload. 

 Use a hosted token factory when an open model is good enough and traffic goes up and down. 

 Use dedicated endpoints when you need steady speed or your own fine-tuned weights. 

 Run your own GPUs when volume is high and steady, and you have people to run them. 

 Use a sovereign service when law or contracts decide where data is processed. 

 Stay with a closed model’s API when only that model passes your quality test. 

 Our support tickets fit the first case. Summaries are simple, volume is moderate and a short wait is fine. 

 How do you test one before you commit? 

 8 steps to run before you commit. 

 Collect 200 real requests. Include long and awkward ones. 

 Score the answers first. A cheap wrong summary is still wrong. 

 Confirm the exact model. Ask for the version and the precision. 

 Measure from your region. Record time to first token and tokens per second. 

 Look at the slow end. Check the slowest 5% of requests, not only the average. 

 Test at peak load. Send your real number of parallel requests. 

 Count errors and retries. Retries cost time and money. 

 Calculate cost per finished task. Include cached, input and output tokens. 

 Run the same 8 steps on 2 providers. Keep the second one ready as a backup. 

 FAQ 

 Is a token factory the same as an AI factory? 

 Not exactly. An AI factory covers data, training and inference. A token factory is the inference side. In speech, many people use the 2 names for the same site. 

 Is a token factory related to crypto? 

 No. In crypto, tokenfactory is a module that creates digital coins. In AI, tokens are the pieces of text, image or audio that a model processes. 

 Who invented the term? 

 No single source is certain. Nebius used it as a product name in November 2025. Jensen Huang made it popular at GTC in March 2026. 

 What does a token factory sell? 

 Most sell input, cached input and output tokens, priced per 1M. Some also sell reserved capacity, dedicated endpoints and fine-tuning. 

 How much does it cost to produce 1M tokens? 

 It depends on the model, the chip, the speed and how busy the GPUs are. NVIDIA’s DeepSeek-R1 example gives $0.12 on GB300 and $4.20 on H200. 

 Can a company build its own token factory? 

 Yes. You need GPUs, a serving engine, a router, monitoring and metering. Open-source tools such as vLLM and llm-d cover much of the software. The hard part is keeping the GPUs busy. 

 Does a token factory train models? 

 Usually not from scratch. Several offer fine-tuning, which adjusts an existing open model on your data. 

 Sources 

 Prices and product details were read between December 14 and 28, 2026. 

 NVIDIA: Scaling Token Factory Revenue and AI Efficiency 

 NVIDIA: cost per token explained 

 NVIDIA: What Is an AI Factory? 

 SemiAnalysis InferenceX: cost per million tokens 

 Nebius Token Factory launch 

 Nebius: Vera Rubin results 

 AMD: The Many Aspects of Inference Performance 

 AutoInference: TokCAN launch 

 The Korea Times: KT Token Factory 

 The Register: tokenomics 

 Fortune: token prices, with Ramp data 

 Marktechpost: inference platforms compared 
 
 The post What Is a Token Factory? How It Works, Costs and Limits appeared first on MarkTechPost .
