---
id: "ca49405e4c8a6034"
title: "Zhenwu M890 – AI chip launched by Alibaba based on T-Head"
url: "https://baike.baidu.com/en/item/Zhenwu%20M890/4005628"
link: "https://baike.baidu.com/en/item/Zhenwu%20M890/4005628"
source: "BaiduWiki"
domain: "baike.baidu.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-22T02:18:02Z"
published_date: "2026-12-22"
collected_at: "2026-12-23T13:03:53Z"
authors: ["embedding-shape"]
language: "en"
summary: "Zhenwu M890 is a new-generation training-inference integrated AI chip released by T-Head Semiconductor, a subsidiary of  Alibaba , on May 20, 2026, at the Alibaba Cloud Summit. Targeting the massive concurrent inference and large model training needs of the Agentic era, it is an important part of the \"Chip-Cloud-Model-Inference\" Full-stack Agentic technology system that Alibaba Cloud is…"
tags: []
orgs: ["Alibaba", "DeepSeek", "China"]
topics: ["chips & infrastructure", "models & research", "products & launches", "agents & coding"]
content_source: "fulltext"
word_count: 1725
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51000835"
score: 12
comments: 6
community: "Hacker News"
---

# Zhenwu M890 – AI chip launched by Alibaba based on T-Head

BaiduWiki · embedding-shape · 2026-12-22

Zhenwu M890 is a new-generation training-inference integrated AI chip released by T-Head Semiconductor, a subsidiary of  Alibaba , on May 20, 2026, at the Alibaba Cloud Summit. Targeting the massive concurrent inference and large model training needs of the Agentic era, it is an important part of the "Chip-Cloud-Model-Inference" Full-stack Agentic technology system that Alibaba Cloud is building. As of August 2026, Zhenwu M890 has achieved commercial application among more than 650 external customers in more than 20 industries, including autonomous driving, the Internet, and financial services; its deployment in the financial industry has exceeded 100,000 cards, covering more than 150 mainstream institutions. On July 18, 2026, Alibaba Cloud released the Lingjun Zhenwu M890 Super Node instance, providing AI computing power services in Super Node form to external users through the public cloud for the first time. In July 2026, the Lingjun Super Node instance built on Zhenwu M890 successfully completed adaptation and launched support for the  Qwen 3.8 Max model with 2.4 trillion parameters and the  Kimi K3  model. On September 22, 2026, T-Head released the AI chip  Zhenwu V900 , whose computing performance is three times that of Zhenwu M890. On November 19, 2026,  Wu Yongming , CEO of Alibaba Group, stated that Zhenwu M890 had been fully launched and that Zhenwu V900 was planned for mass production in the first quarter of 2027. On November 27, 2026, the Alibaba Cloud Lingjun Zhenwu M890 Super Node Instance was officially commercialized in the Zhongwei region.1
The chip adopts a self-developed parallel computing architecture, features 144GB of built-in HBM memory, and has an inter-chip interconnect bandwidth of 800GB/s. Its overall performance is three times that of the previous-generation Zhenwu 810E, with performance approximately tripled in training scenarios such as intelligent driving and embodied intelligence. It natively supports multiple data precisions ranging from FP32 to FP4, covering the full range of scenarios from high-precision training to ultra-low-precision inference. Paired with the self-developed ICN Switch 1.0 interconnect chip, Zhenwu M890 can achieve 64-card full-bandwidth interconnect and form a 128-card single logical node, with point-to-point communication latency between chips below 150 nanoseconds. On the software side, hardware-software co-design is achieved through T-Head's self-developed T-Head SAIL software stack. On July 18, 2026, T-Head open-sourced its self-developed AI software stack T-Head SAIL. Zhenwu M890 has been applied to the  Alibaba  Cloud Panjiu AL128 Super Node Server, which has been launched on Alibaba Cloud Model Studio and supports mainstream large models such as  Qwen ,  DeepSeek , and Kimi. In December 2026, MiniMax M4 completed inference deployment and optimization on the Zhenwu M890 Super Node.1
- Chinese name
- 真武M890
- Developer
- Alibaba
Product Overview
Zhenwu M890 is a training-inference integrated AI chip released by Alibaba's T-Head Semiconductor at the Alibaba Cloud Summit on May 20, 2026. The product is designed for the Agentic era, and its application areas include large-scale concurrent Agent inference and large-model training. It is also part of Alibaba Cloud's "Chip-Cloud-Model-Inference" full-stack technology system.1
Zhenwu M890 has been deployed in the Alibaba Cloud Panjiu AL128 Super Node Server and is paired with the self-developed ICN Switch 1.0 interconnect chip. Zhenwu series chips have served customers across multiple industries.1
Technical specifications
Zhenwu M890 is a new-generation training-inference integrated AI chip released by T-Head on May 20, 2026, with performance three times that of the previous-generation Zhenwu 810E.3
The chip integrates 144GB HBM memory, and its inter-chip interconnect bandwidth reaches 800GB/s. The chip natively supports multiple data precisions from FP32 to FP4, covering the full range of high-precision training, low-precision and ultra-low-precision inference scenarios. Zhenwu M890 is paired with the self-developed ICN Switch 1.0 interconnect chip, achieving communication latency as low as hundreds of nanoseconds (P2P latency below 150ns) and enabling 64-card full-bandwidth interconnection. It adopts a self-developed parallel computing architecture.3
Release and Market Launch
On May 20, 2026, at the 2026 Alibaba Cloud Summit, T-Head Semiconductor released the training-inference integrated AI chip Zhenwu M890. On September 2, 2026, Li Qiang, Vice President of Alibaba Cloud Intelligence Group and General Manager of the AI Automotive Industry, said at the Into Changan event that the Zhenwu M890 chip had been launched in August 2026. On November 19, 2026, at the Fiscal Year 2027 Second Quarter Earnings Analyst Call, Wu Yongming, CEO of Alibaba Group, said that Zhenwu M890 had been fully launched.1
At the summit, Alibaba Cloud simultaneously released the 128-card Super Node server based on Zhenwu M890 (Panjiu AL128). The server is equipped with the self-developed interconnect chip ICN Switch 1.0, which can reduce inter-chip communication latency to the hundreds of nanoseconds level (P2P latency below 150 ns), enabling 128 AI chips to logically form a single computing node, and can be used in scenarios such as concurrent inference and large-model training.5
The Panjiu AL128 Super Node server has been launched on Alibaba Cloud Model Studio and supports large models such as Qwen, DeepSeek, and Kimi.5
Zhenwu M890 adopts a self-developed parallel computing architecture, has built-in 144 GB of HBM memory, and has an inter-chip interconnect bandwidth of up to 800 GB/s. T-Head claims that its overall performance is three times that of the previous-generation product Zhenwu 810E; the chip natively supports multiple data precisions ranging from FP32 to FP4, making it suitable for scenarios such as high-precision training and ultra-low-precision inference; the chip is T-Head's training-inference integrated AI chip and can be used in Agent scenarios.3
Technical Features
In training scenarios such as intelligent driving and embodied intelligence, the performance of Zhenwu M890 is approximately three times that of the previous-generation product Zhenwu 810E; in Agentic inference scenarios, performance is improved by up to approximately 1.5 times.25
On the software side, based on the T-Head SAIL software stack self-developed by T-Head, hardware-software co-design is achieved to improve computing power utilization.3
In terms of design, Zhenwu M890 adopts a training-inference integrated design, and in low-precision inference scenarios, it can ensure model output quality while reducing the computing power overhead of a single inference.3
Application Scenarios
Zhenwu M890 is a training-inference integrated AI chip with integrated 144GB HBM memory and an inter-chip interconnect bandwidth of 800GB/s. It natively supports data formats spanning the full precision range from FP32 to FP4, covering AI computing tasks across all scenarios, including high-precision training, low-precision inference, and ultra-low-precision inference. Working in conjunction with the ICN Switch 1.0 interconnect chip, it can address massive concurrent inference demands in Agentic scenarios. The chip has been deployed in Alibaba Cloud Panjiu AL128 Super Node Server and launched on Alibaba Cloud Model Studio, supporting mainstream models such as Qwen, DeepSeek, and Kimi.1
The Lingjun Zhenwu M890 Super Node instance built on this chip can support running large models with more than 2 trillion parameters, providing services for models such as Kimi K3 and Qwen3.8 Max with 2.4 trillion parameters. In training scenarios such as intelligent driving and embodied intelligence, its performance is approximately three times that of the previous-generation Zhenwu 810E; in Agentic inference scenarios, it delivers performance improvements of up to approximately 1.5 times. It also supports enterprise customers in provisioning 64-card high-speed interconnected computing power units on the cloud to handle ultra-large-scale model inference.25
Market Performance
As of August 2026, the Zhenwu M890 chip has achieved commercial application among more than 650 external customers across over 20 industries, including autonomous driving, the Internet, and financial services.26
In the intelligent driving industry, the Zhenwu AI chip has been deployed on more than 130,000 cards, serving over 30 automakers and autonomous driving companies.10
In the financial industry, the deployment scale of the Zhenwu chip has exceeded 100,000 cards, covering more than 150 mainstream institutions such as banks, securities firms, insurance companies, and fund companies, and is applied in core scenarios such as wealth management, credit risk control, investment research and advisory, application intake recognition, and compliance monitoring.26
Development history
On May 20, 2026, at the 2026 Alibaba Cloud Summit, T-Head released the training-inference integrated AI chip "Zhenwu M890". The chip has 144GB of built-in memory and an inter-chip interconnect bandwidth of 800GB/s, and its performance is three times that of the previous-generation Zhenwu 810E; it supports multiple data precisions from FP32 to FP4 and can be used for concurrent inference and large model training. At the same time, the Panjiu AL128 Super Node Server equipped with the self-developed ICN Switch 1.0 interconnect chip was released; the server can achieve low-latency interconnection of 128 Zhenwu M890 chips. At the summit, T-Head announced the roadmap for the Zhenwu series chips, with plans to successively launch two generations of chips, Zhenwu V900 and Zhenwu J900. As of May 2026, cumulative shipments of the Zhenwu series chips had reached 560,000 units.1
On July 23, 2026, the Zhenwu M890 Super Node was adapted for the Alibaba model Qwen3.8 (2.4 trillion parameters) and launched on Alibaba Cloud Bailian Platform for model inference services.23
On July 28, 2026, the Alibaba Cloud Zhenwu M890 Super Node instance had been adapted for Kimi K3; the two parties will carry out domestic computing power cooperation, and the Qwen AI Platform and Alibaba Cloud Model Studio will provide model APIs for Kimi K3.24
On August 20, 2026, Zhenwu M890 achieved commercial application among more than 650 external customers, covering more than 20 industries.26
On September 2, 2026, Li Qiang, Vice President of Alibaba Cloud Intelligence Group and General Manager of the AI Automotive Industry, stated at the Into Changan event that the V900 chip is expected to be launched.27
On September 22, 2026, at the 2026 Hangzhou Apsara Conference, T-Head released the AI chip Zhenwu V900, whose computing performance is three times that of the previous-generation Zhenwu M890, and a single cluster can scale to 500,000 cards.28
On November 19, 2026, at the Fiscal Year 2027 Second Quarter Earnings Analyst Call, Alibaba Group CEO Wu Yongming stated that T-Head's three-generation GPU product roadmap is progressing: Zhenwu M890 was launched in 2026, the production supply chains for Zhenwu V900 in 2027 and Zhenwu J900 in 2028 are advancing and entering mass production; Zhenwu V900 is planned to enter mass production in the first quarter of 2027.30
References
1.阿里发布“真武M890”128卡超节点服务器，百纳秒级时延助力Agentic时代 . 太平洋科技 . [2026-05-20]
2.阿里云发布“真武M890”AI芯片，公共事业部总裁：我们已全栈就绪 . 新浪网 . [2026-05-20]
3.平头哥AI芯片真武M890首次亮相,性能提升至3倍 . 百家号 . 2026-05-20
4.国产人工智能芯片真武M890首次亮相 . 百家号 . 2026-05-20
5.面向Agentic时代,阿里云重构“芯—云—模型—推理”全栈技术体系 . 百家号 . 2026-05-20
6.阿里发布基于新一代真武芯片的超节点服务器 可支持海量Agent并发推理 . 百家号 . 2026-05-20
7.真武M890问世,平头哥离上市还远吗? . 百家号 . 2026-05-21
8.平头哥AI芯片真武M890首次亮相,性能提升至3倍 . 百家号 . 2026-05-20
9.真武M890只是开胃菜!阿里平头哥首曝路线图:V900+J900两年两代 . 百家号 . 2026-05-20
10.阿里AI芯片路线图曝光,AI芯片已出货56万片 . 百家号 . 2026-05-20
Expand
