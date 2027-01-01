---
id: "30220ffa3cd76fa0"
title: "With One DGX Spark, I Put a 120-Billion-Parameter AI on My Desk. Now I Can Use It From Anywhere"
url: "https://pcmag.com/articles/nvidia-dgx-spark-nemotron-3-super-120-billion-parameter-ai"
link: "https://pcmag.com/articles/nvidia-dgx-spark-nemotron-3-super-120-billion-parameter-ai"
source: "PCMag"
domain: "pcmag.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-31T13:00:00Z"
published_date: "2026-12-31"
collected_at: "2027-01-01T13:03:21Z"
authors: ["Charles Jefferies"]
language: "en"
summary: "Using one of Nvidia's AI developer mini desktops, an open model, and a free Tailscale account, I set up—in just an afternoon—a private assistant that I can access from anywhere."
tags: []
orgs: ["Nvidia", "Hugging Face", "Microsoft", "Alibaba"]
topics: ["chips & infrastructure", "models & research", "business & funding", "products & launches"]
content_source: "fulltext"
word_count: 1726
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# With One DGX Spark, I Put a 120-Billion-Parameter AI on My Desk. Now I Can Use It From Anywhere

PCMag · Charles Jefferies · 2026-12-31

When I decided to dive into local AI, the biggest obstacle wasn't the hardware. It was my skill set—or so I thought. Thanks to Nvidia's Grace Blackwell GB10 "superchip" and its excellent learning resources, I managed to get a model running, with no prior experience, in under an hour. That early win erased the hesitation I’d felt about AI feeling inaccessible. It also gave me the confidence to push further, which I did by clustering two GB10 systems.
Now, I'm advancing my knowledge beyond that with the Nvidia DGX Spark 128GB reference design—powered by the same Grace Blackwell GB10 superchip—to run a massive 120-billion-parameter Nemotron model and expose it through a VPN. Why? So I can query it from anywhere without a subscription fee. My own private AI assistant.
A Closer Look at the Nvidia DGX Spark: Can This Box Beat the Cloud?
The DGX Spark is a compact powerhouse of a dedicated AI PC. At 5.9 inches square and two inches tall, it fits in one hand. I'm using Nvidia's own Founders Edition of the DGX Spark here, something of a reference model for the platform. (Partners including Asus, Dell, Lenovo, and MSI offer their own spins on the DGX Spark platform using the same core chip but different outer designs.) The gold colorway and mesh front panel on Nvidia's unit are a nod toward the DGX Spark's distant predecessor, the circa-2016 DGX-1 deep learning computer.
All connectivity lives on the rear panel: four USB Type-C ports (one reserved for power delivery from its 240-watt adapter), an HDMI 2.1a output, a 10Gbps Ethernet jack, and two Quad Small Form Factor Pluggable (QSFP) ports, driven by an Nvidia ConnectX-7 network adapter. These last two ports are used for high-speed clustering with other GB10-based systems.
Although the DGX Spark’s basic design is shared across vendors, other GB10-based mini-PCs from vendors like Dell and Asus vary in case styling and port layout. At the same time, the Nvidia DGX Spark units receive Nvidia’s software updates ahead of third-party models.
You set up the DGX Spark just like other GB10-based systems, such as the Dell Pro Max with GB10 that I covered in my first experiment with the platform. No peripherals are needed; once the unit is powered up, it broadcasts its own Wi-Fi hotspot, which you can connect to from any device to complete the setup via a web browser. It's that simple. (Pro tip: Install Nvidia's Sync app to make connecting to your DGX Spark even more seamless.) Beginners and advanced users alike would do well to reference Nvidia's outstanding DGX Spark Playbook tutorials on GitHub.
The DGX Spark debuted at $3,999, but the ongoing memory shortage has inflated street prices for the original 128GB DGX Spark to around $7,000. Its price basically confines the DGX Spark to deep-pocketed, dedicated hobbyists now, or businesses in need of AI platforms. In response to the skyrocketing prices for the 128GB DGX Spark models, Nvidia also released a 64GB version of the DGX Spark, which is available only in OEM partner versions: no Nvidia-branded Founders model. Those 64GB models were selling for between $5,000 and $6,000 at this writing.
Nemotron 3 Super, or How I Squeezed a 120-Billion-Parameter Model Onto a Spark
I’d previously set up a GB10 cluster using two Dell Pro Max GB10 systems to run a powerful Qwen large language model (LLM). This time, I’m working with just one DGX Spark, but I still wanted to push the hardware to its limits by running a truly huge model. I landed on the Hugging Face repository for Nvidia’s Nemotron 3 Super 120B-A12B-NVFP4, a 120-billion-parameter model that can fully exploit the Spark’s 128GB of unified LPDDR5X memory.
For context, this is, indeed, one massive model. A consumer GPU with only 8GB of memory, such as the GeForce RTX 5060, would be limited to quantized models in the four-to-eight-billion-parameter range. In other words, immense models like this are the very reason to invest in a 128GB DGX Spark. Even the epic GeForce RTX 5090 couldn’t hold this model in its 32GB of memory.
A quick word about LLMs: It's important to pick one that's built for what you want to do, such as analyzing documents or research. If you plan to build workflows around those tasks, it's also wise to seek models that have promised updates. LLMs cannot update themselves or browse the web on their own; they rely on a fixed training snapshot, and on added tools to access the outside. That's why I went with Nvidia's Nemotron family—Nemotron 3 Super, released in March 2026, has a post-training data cutoff of February 2026. Nvidia’s public commitment to future Nemotron models gives confidence that any workflow built around this family can evolve with improving safety, reasoning, and efficiency over time. I plan to periodically swap in newer Nemotron releases as Nvidia makes them available; that said, Nemotron 4, announced as I was submitting this story and expected in 2027, may be too large to fit on a single DGX Spark.
After choosing my model, I had to choose a platform on which to run it. (A good starting point: Ask an AI like Copilot for suggestions.) My choice of vLLM was straightforward given my prior experience with it. The DGX Spark community provides a GB10-tuned build with a quick-start guide. Running vLLM inside a Docker container, as the build describes, is especially valuable because it isolates dependencies; each model can run in its own container without modifying the DGX Spark’s base Linux OS, making it trivial to host multiple models side by side, assuming you have the space for them.
With the GB10-tuned vLLM build in place, I simply used the Spark-specific command line from the Hugging Face repository page to pull Nemotron 3 Super onto my Spark. Given the model's massive size, I created a Hugging Face account and generated an access token, which reduced my download time to roughly a tenth. (It still took more than an hour, even on my relatively fast home internet.)
When vLLM starts, it automatically fetches the model’s safetensors shards directly from Hugging Face. The Nemotron 3 Super model is distributed as hundreds of NVFP4-quantized shards; vLLM reads the index file, streams each shard, reconstructs the full tensor layout, and maps the weights into GPU memory. Once all shards are loaded, the server boots and exposes an OpenAI-compatible API. The model indeed consumed nearly all of the DGX Spark’s memory.
Open WebUI: Giving My AI a Friendly Face
To give myself a friendly front end, on the DGX Spark I installed Open WebUI, a browser-based interface that connects seamlessly to that API. When I tested it with a quick query (“Basic guide for calculating the area under a curve”), the model started to reply within about 20 seconds, delivering a steady 23 to 24 tokens per second.
Another quick word, this one about Nemotron 3 Super: This model is text-only, so for it to analyze objects like files and images, those must first be converted to text. Open WebUI already handles most structured documents out of the box, so nothing more is required if there’s no requirement to read images. Otherwise, you can build a document-processing pipeline with a custom optical character recognition (OCR) step, similar to this Nvidia RAG example, to ingest documents like PDFs and feed the extracted text to the model.
All in all, it took only part of an afternoon to go from unboxing to running an extremely powerful, 120-billion-parameter model on my DGX Spark. My lingering question was what would happen to my model if I restarted the Spark, but my concerns were unfounded: The same command used to fetch the model from Hugging Face works to reload the model into the Spark’s memory. To avoid retyping the launch command after reboots, I wrapped the vLLM invocation in a Docker Compose file. (For a more dedicated setup, you can turn the container into a system service that starts on boot.)
Tailscale: How I Access My AI From Anywhere
With a Nemotron model running on my Spark and available to anyone on my home network via Open WebUI, the question then became, "How do I make this available from anywhere?"
For this, I turned to Tailscale. Once I created a free account, installing the client on the Spark required only a simple Linux command line. I also added Tailscale to my phone and laptop, forming a virtual network where, once connected, every device sees the others as if they were on the same LAN.
This setup lets me SSH into the Spark or use Open WebUI from a coffee shop, a friend’s house, or even the subway, all while keeping traffic encrypted and private. The peace of mind that comes with a zero-trust mesh network is invaluable.
Is a Private AI Worth the Money for You?
What impressed me most about the DGX Spark wasn't its hardware, but how approachable it made local AI. In a single afternoon, I went from unboxing the hardware to running a sophisticated, private LLM that I can access from anywhere. While the up-front investment remains substantial, and DGX Spark prices have risen, it's still far less than this locally hosted capability would have cost not long ago. (Of course, at $7,000 for a new 128GB Spark, breaking even against, say, a $20 monthly cloud-AI plan will take decades...not to mention the cost of electricity.)
Local AI will only become more compelling as hardware becomes more powerful and open-source tools continue to improve. For those who value privacy, ownership, and the freedom to experiment, GB10-based systems like the DGX Spark enable a practical future in which your AI assistant lives on your desk, not in someone else's cloud—no paywalls, no usage limits, and far fewer privacy concerns attached.
About Our Expert
Computers are my lifelong obsession. I wrote my first laptop review in 2005 for NotebookReview.com, continued with a consistent PC-reviewing gig at Computer Shopper in 2014, and moved to PCMag in 2018. Here, I test and review the latest high-performance laptops and desktops, and sometimes a key core PC component or two. I also review enterprise computing solutions for StorageReview.
I work full-time as a technical analyst for a business software and services company. My hobbies are digital photography, fitness, two-stroke engines, and reading. I’m a graduate of the Rochester Institute of Technology.
