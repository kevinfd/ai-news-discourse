---
id: "914819c45256ecc3"
title: "See Inside an LLM: Visualize Mixture-of-Experts Routing with Python"
url: "https://kdnuggets.com/see-inside-an-llm-visualize-mixture-of-experts-routing-with-python"
link: "https://kdnuggets.com/see-inside-an-llm-visualize-mixture-of-experts-routing-with-python"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-11T13:00:00Z"
published_date: "2026-12-11"
collected_at: "2026-12-11T13:04:39Z"
authors: ["Abid Ali Awan"]
language: "en"
summary: "Learn how to use Python, MoE Lightup, and OLMoE to explore interactive animations of token routing, expert activation, and batch processing inside large language models."
tags: []
orgs: ["Nvidia", "Apple"]
topics: ["models & research", "business & funding", "chips & infrastructure"]
content_source: "fulltext"
word_count: 872
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/awan_see_inside_llm_visualize_mixtureofexperts_routing_python_8.png"
discussion_url: null
score: null
comments: null
community: null
---

# See Inside an LLM: Visualize Mixture-of-Experts Routing with Python

KDnuggets · Abid Ali Awan · 2026-12-11

See Inside an LLM: Visualize Mixture-of-Experts Routing with Python
Learn how to use Python, MoE Lightup, and OLMoE to explore interactive animations of token routing, expert activation, and batch processing inside large language models.
Have you ever wondered which parts of a large language model actually process your prompt? Mixture-of-Experts (MoE) models make this especially interesting. Instead of activating every expert for every token, they use a router to select a few experts at each layer.
I tried several Python libraries, including TransformerLens and NNsight, to understand how this routing works. They are great for inspecting model internals, but most of the visualizations I ended up with were heatmaps and static charts. They showed me which experts were selected, but I still couldn't clearly see how tokens move through the model and how expert activation changes during inference.
That's why I chose MoE Lightup. It provides an animated, interactive visualization where you can watch experts activate, follow individual tokens across layers, and see what happens when multiple prompts are processed together.
In this tutorial, we will run MoE Lightup locally and explore how expert routing actually works, without writing complicated Python code or building our own visualizations.
1. Set Up the Project
MoE Lightup uses OLMoE-1B-7B-0125, an open-source model with roughly 7 billion total parameters and about 1 billion active per token. It has 16 MoE layers, with 64 experts per layer. The router selects 8 experts for each token at each layer.
Clone the project and install the dependencies using uv:
git clone https://github.com/phenx-inc/moe-lightup
cd moe-lightup
uv venv --python 3.11
source .venv/bin/activate
uv pip install -r requirements.txt
On Windows, activate the environment with .venv\Scripts\activate instead. NVIDIA GPUs, Apple Silicon, and CPUs are supported, although recording on a CPU can be slow.
2. Start the Visualizer
Run the Python server:
uv run --no-project python serve.py
Open http://localhost:8000 in your browser.
The dashboard has four sections: Acquisition for recording prompts, Expert Activation Map for watching experts light up, Layer Routing for following individual tokens, and Batch Loading for comparing batches.
The dashboard starts with an example trace. The first time you record your own prompt, the model weights will be downloaded.
3. Record and Visualize One Prompt
In Acquisition, enter:
Write a Python function to check whether a number is prime.
Set Decode Steps to 16 and click Record. When the recording finishes, open Expert Activation Map and click Run.
Each row represents one of the 16 layers, and each column represents an expert ID from 0 to 63. The bright cells show experts executing at the current step; the dimmer cells show recent activity when persistence is enabled.
You can watch the model move from one layer to the next and see which experts become active.
4. Follow a Token Through All 16 Layers
Open Layer Routing, select your programming prompt, choose a token and decode step, and click Trace Path.
In my example screenshot, the token "prime" makes 128 expert visits: 16 layers × 8 selections.
The display also reports that, on average, only 0.80 out of 8 expert IDs are carried over between adjacent layers. This shows how much the routing pattern changes as the token moves through the model.
One important detail: expert IDs are local to each layer. E31 in layer 0 is not the same physical expert as E31 in layer 1. The bars show routing gate weights, not proof of what an expert has learned.
5. Compare Different Prompts
Now, let's see whether different subjects produce different routing patterns.
Enter these prompts together, with one prompt per line:
Write a Python function to reverse a string.
Explain how black holes are formed.
Calculate compound interest at 5%.
Write a short story about a robot.
Return a JSON object containing three books.
Record the prompts, open Expert Activation Map, and switch between ALL and individual prompts to see how their selected experts differ.
Next, let's see what happens when we process more prompts at once. Return to the Acquisition panel, enable Batch Sweep, and record again. Open Batch Loading to compare the results.
In my experiment, increasing the batch size from 5 to 20 sequences produced the following results:
Even though we quadrupled the batch size, processing time per step increased by only about 45%, while throughput improved by 2.75×.
This is why batching is so useful for MoE models. Multiple tokens can share the cost of loading expert weights, allowing the GPU to process more tokens efficiently, even when more experts become active.
Conclusion
MoE Lightup is a great way to see what actually happens inside an MoE model. Instead of just reading about expert routing, you can watch it happen, experiment with different prompts, and see how batching affects performance. I highly recommend playing around with it to get a better understanding of how MoE models work.
 
Abid Ali Awan (@1abidaliawan) is a certified data scientist professional who loves building machine learning models. Currently, he is focusing on content creation and writing technical blogs on machine learning and data science technologies. Abid holds a Master's degree in technology management and a bachelor's degree in telecommunication engineering. His vision is to build an AI product using a graph neural network for students struggling with mental illness.
