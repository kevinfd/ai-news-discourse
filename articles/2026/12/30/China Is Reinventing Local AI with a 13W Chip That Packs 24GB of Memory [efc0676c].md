---
id: "efc0676c9a474bab"
title: "China Is Reinventing Local AI with a 13W Chip That Packs 24GB of Memory"
url: "https://sff-index.com/en/news/houmo-m50-lq50-local-ai-accelerator"
link: "https://sff-index.com/en/news/houmo-m50-lq50-local-ai-accelerator"
source: "SFF Index"
domain: "sff-index.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-30T13:44:25Z"
published_date: "2026-12-30"
collected_at: "2026-12-31T13:03:24Z"
authors: ["thunderbong"]
language: "en"
summary: "Imagine installing an AI accelerator with the same memory capacity as an NVIDIA GeForce RTX 4090 into the M.2 slot of a mini PC, without requiring a massive cooling system or a dedicated high-wattage power supply.\nThat is the proposition behind the LQ50 from Chinese semiconductor company Houmo AI. Measuring just 80 × 22 mm, the accelerator resembles a conventional NVMe SSD but houses a dedicated…"
tags: []
orgs: ["China", "OpenAI", "Nvidia"]
topics: ["models & research", "chips & infrastructure", "business & funding", "search & media"]
content_source: "fulltext"
word_count: 1582
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51118804"
score: 12
comments: 0
community: "Hacker News"
---

# China Is Reinventing Local AI with a 13W Chip That Packs 24GB of Memory

SFF Index · thunderbong · 2026-12-30

Imagine installing an AI accelerator with the same memory capacity as an NVIDIA GeForce RTX 4090 into the M.2 slot of a mini PC, without requiring a massive cooling system or a dedicated high-wattage power supply.
That is the proposition behind the LQ50 from Chinese semiconductor company Houmo AI. Measuring just 80 × 22 mm, the accelerator resembles a conventional NVMe SSD but houses a dedicated AI processor and 24 GB of onboard memory.
At its heart is the MOMAGIC M50, officially introduced on July 25, 2025. While the processor itself is not a new announcement, its growing adoption in commercial AI computers throughout 2026 makes it increasingly relevant to the compact PC market.
The interesting question is whether this architecture can make local AI inference practical without the cost, physical size and power requirements of conventional desktop graphics cards.
Compute-in-memory: Rethinking how AI processors work
One of the biggest obstacles in running large language models locally is the movement of data between memory and processing units.
A 70-billion-parameter model quantized to four bits requires approximately 35 GB just to store its weights, before accounting for quantization metadata, context memory and runtime overhead.
Even if a system has enough RAM to load a model, its performance can be severely restricted by how quickly the processor can access that memory.
Houmo approaches this problem through a technology known as compute-in-memory (CIM).
Its second-generation architecture integrates certain mathematical operations into SRAM-based memory circuits, allowing model weights to be loaded while matrix calculations are taking place.
By reducing unnecessary data movement, the architecture aims to improve energy efficiency and make specialized AI inference possible in smaller devices.
External LPDDR5 or LPDDR5X memory is still required to store large models, however, and memory bandwidth remains a significant limitation.
24 GB of memory does not make it an RTX 4090
Although the LQ50 matches the RTX 4090's memory capacity, the two products operate in dramatically different performance and power categories.
The following comparison illustrates why memory capacity alone is insufficient when evaluating local AI hardware.
The RTX 4090 offers approximately 6.6 times the memory bandwidth of a single M50, while the RTX 5090 increases that advantage to nearly 12 times.
Houmo's advantage is its compact footprint and low advertised power consumption. A complete 13 W accelerator fits into a space where installing a traditional desktop graphics card would be impossible.
Its PCIe 4.0 ×4 interface also means mini PC manufacturers could potentially integrate dedicated AI acceleration without significantly increasing chassis size, provided motherboard power delivery, cooling and software compatibility are addressed.
The price is less exciting. Firefly's storefronts display prices between $1,199 and $1,299 for the 24 GB accelerator alone. At that price, Houmo will need to demonstrate compelling inference efficiency and software support to justify the investment.
Lenovo's P7 brings 80 GB of memory into a pocket-sized AI computer
The M50 is already finding its way into commercial products.
Chinese manufacturer Great Wall introduced its N90 Pro AI laptop in May 2026, incorporating Houmo's processor and advertising support for offline 35-billion-parameter models.
Perhaps more interesting for compact computing enthusiasts is the Lenovo AI Host P7, which recently became available in China.
The P7 combines a CIX P1 ARM processor with a Houmo M50 accelerator. Its total memory capacity reaches 80 GB, distributed across two separate components:
• 32 GB associated with the main processor.
• 48 GB dedicated to the M50 accelerator.
Lenovo advertises support for mixture-of-experts models containing up to 125 billion parameters, a 1 TB SSD and a 30 W TDP.
Notebookcheck reported Chinese pricing of 17,999 yuan on December 17, 2026, equivalent to approximately $2,684 at the time.
That puts the P7 into the price territory of high-memory AI workstations, despite its remarkably compact dimensions.
There is an important architectural distinction, however. Its 80 GB of memory is not a single unified memory pool. Only 48 GB is directly attached to the M50 at its native memory bandwidth.
Houmo's own developer documentation lists a 24 GB M50 configuration as sufficient for Qwen3.8-27B, but specifies two 48 GB accelerators for its tested build of Qwen3.8-Flash-Next.
Lenovo may be using different quantization and model distribution techniques to overcome that limitation. Exactly how those optimizations affect performance requires independent testing.
The $2,099 Tiiny Pocket reveals what 120B inference actually looks like
The Tiiny AI Pocket Lab adopts a similar hardware approach, offering 80 GB of total memory in a device weighing approximately 305 grams.
Its dedicated accelerator delivers 160 INT8 TOPS and has access to 48 GB of memory, with another 32 GB allocated to the host processor. The complete system carries an advertised 30 W TDP.
Tiiny currently lists the device at $2,099 before sales tax, with orders restricted to eligible addresses in the contiguous United States.
Unlike many AI hardware announcements, Tiiny publishes detailed performance reports covering both prompt processing and text generation.
One of its most interesting benchmarks uses OpenAI's GPT-OSS 120B, an open-weight mixture-of-experts model containing approximately 117 billion parameters.
Only 5.1 billion parameters are active for each token, reducing the computational workload considerably. The entire model's weights must nevertheless remain accessible.
Tiiny reports memory utilization of approximately 46.07 GB on the dedicated NPU and 19.4 GB on the host processor during its tests.
With short coding prompts, the results are surprisingly usable.
The hidden problem: Waiting nine minutes for the first token
Tiiny's published GPT-OSS 120B coding benchmarks reveal a considerable performance drop as the context grows.
The difference is substantial. At roughly 1,000 input tokens, the machine begins generating an answer in less than three seconds. At approximately 105,000 input tokens, users wait almost nine minutes before the response begins.
Even the move from 3,847 to 61,565 input tokens raises the first-token delay from 9.06 seconds to 234.35 seconds (3 minutes 54 seconds), approximately 26 times longer. Generation speed simultaneously falls from 15 to 5.8 tokens per second. At the longest tested prompt, generation speed drops by more than 76% compared with the shortest prompt, to just 3.9 tokens per second.
This is particularly relevant for developers interested in autonomous coding agents. A large software repository, conversation history, system instructions and repeated tool calls can quickly build up tens of thousands of tokens.
Manufacturers frequently advertise generation speed, but time to first token can have an even greater impact on productivity when handling large contexts.
Prompt caching may reduce the cost of repeated context processing, but it cannot eliminate every long-context workload.
Being capable of loading a 120B model and being capable of running it at productive speeds are two very different things.
Xiaomi is attacking the memory bandwidth problem from another direction
Houmo is not the only Chinese company developing alternatives to traditional GPU-based AI computing.
In August 2026, Xiaomi unveiled its AI Cube, an engineering prototype combining three proprietary processors:
• XRING O3 main SoC.
• XRING O100 high-bandwidth AI accelerator.
• XRING D100 AI processor originally aimed at intelligent driving applications.
The most impressive specification is the O100's advertised memory bandwidth of 1.22 TB/s, confirmed in Xiaomi's third-quarter financial report.
That is nearly eight times the bandwidth of a single Houmo M50 and approximately 21% higher than the RTX 4090's published memory bandwidth.
Xiaomi demonstrated an architecture capable of operating two local language models, one with 3 billion parameters for simpler requests and another with 120 billion parameters for more demanding reasoning tasks.
The ability to intelligently distribute workloads between smaller and larger models could become a particularly attractive feature for future local AI computers.
The AI Cube remains a prototype, with commercial pricing, independent performance benchmarks and retail availability still unknown.
Should NVIDIA be worried?
Chinese semiconductor companies are demonstrating that dedicated AI inference hardware does not necessarily need to follow the traditional graphics card model.
But NVIDIA's greatest competitive advantage extends well beyond its hardware specifications.
The CUDA ecosystem, broad model compatibility, developer libraries and established applications such as llama.cpp make NVIDIA GPUs extremely flexible.
Specialized accelerators generally require additional model conversion, compilation or software optimization. Buyers may have to wait for newly released models to become compatible with their hardware.
Houmo's developer platform and Tiiny's model store are steps toward addressing that problem, but their flexibility still needs to be demonstrated against mature GPU software ecosystems.
For consumers who also want gaming, 3D rendering, model training or unrestricted experimentation with different AI frameworks, a conventional graphics card remains considerably more versatile.
Could dedicated AI accelerators become standard in mini PCs?
The most promising market for Houmo's technology may be somewhere between desktop computers and home servers.
Imagine a compact AI appliance running continuously alongside a home NAS, performing document analysis, managing connected devices, monitoring information sources and executing automated workflows without relying on cloud subscriptions.
For those background workloads, maximum token generation speed may be less important than power consumption, memory capacity and reliable operation.
A future mini PC could combine an AMD or Intel processor for general computing with a dedicated 24 GB or 48 GB AI accelerator occupying an M.2 expansion slot.
For manufacturers including GMKtec, MINISFORUM, Beelink and GEEKOM, dedicated AI modules could represent an interesting alternative to increasingly expensive high-capacity unified-memory configurations.
Houmo's M50 has not demonstrated that it can replace NVIDIA's flagship graphics cards. What it has demonstrated is that local AI inference can take a radically different hardware form.
If memory bandwidth improves, prices become more competitive and software support matures, dedicated AI accelerators could become as important to future mini PCs as their CPU and integrated graphics.
