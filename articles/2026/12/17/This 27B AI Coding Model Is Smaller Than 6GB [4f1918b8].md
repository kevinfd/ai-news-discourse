---
id: "4f1918b8c96a2a65"
title: "This 27B AI Coding Model Is Smaller Than 6GB"
url: "https://kdnuggets.com/this-27b-ai-coding-model-is-smaller-than-6gb"
link: "https://kdnuggets.com/this-27b-ai-coding-model-is-smaller-than-6gb"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-17T13:00:00Z"
published_date: "2026-12-17"
collected_at: "2026-12-17T13:03:29Z"
authors: ["Abid Ali Awan"]
language: "en"
summary: "Learn how to run Ternary Bonsai 2.5 27B locally using llama.cpp, a powerful AI coding model compressed to under 6GB with ternary quantization."
tags: []
orgs: ["Nvidia", "Hugging Face", "OpenAI"]
topics: ["models & research", "chips & infrastructure", "agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 1217
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/awan_27b_ai_coding_model_smaller_6gb_3.png"
discussion_url: null
score: null
comments: null
community: null
---

# This 27B AI Coding Model Is Smaller Than 6GB

KDnuggets · Abid Ali Awan · 2026-12-17

This 27B AI Coding Model Is Smaller Than 6GB
Learn how to run Ternary Bonsai 2.5 27B locally using llama.cpp, a powerful AI coding model compressed to under 6GB with ternary quantization.
If you have a GPU with limited VRAM, particularly a gaming laptop with just 8GB of VRAM, you should give Ternary Bonsai 2.5 27B a try. It is a highly compressed version of Qwen3.8-27B, one of the leading local coding models. It takes up less than 6GB of storage while retaining approximately 90% of the original model's agentic coding performance.
What makes this model interesting is that you no longer need an expensive GPU to run a capable 27-billion-parameter model locally. Thanks to ternary quantization, you can run it on consumer-grade hardware without sacrificing much of its original performance.
In this guide, you will learn how Ternary Bonsai 2.5 achieves such a small size, how it compares with the original model, and how to run it locally using llama.cpp. You will also learn how to launch an interactive web interface and access the model through an OpenAI-compatible API for building your own AI applications.
What Is Ternary Bonsai 2.5 27B?
Ternary Bonsai 2.5 27B is an open-weight, multimodal reasoning model developed by PrismML. It is a highly compressed version of Qwen3.8-27B that focuses on agentic coding, tool calling, and solving complex tasks.
Despite its small size, the model comes with all the features you would expect from a modern language model:
- 27 billion parameters with a 5.93GB model footprint
- 262K-token context window
- Text and image understanding
- Thinking and non-thinking modes
- Native tool calling
- Multi-token prediction for faster inference
- Apache 2.0 license
You can download the model from Hugging Face and run it locally using compatible versions of llama.cpp and MLX.
How Did They Fit 27 Billion Parameters Into 6GB?
PrismML uses a technique called ternary quantization to reduce the size of the model.
Instead of representing model weights using 16-bit, 8-bit, or even 4-bit numbers, ternary quantization uses just three possible values: -1, 0, and +1.
PrismML combines this approach with additional mathematical techniques to preserve model performance, bringing the effective precision down to approximately 1.76 bits per weight.
How Well Does Bonsai 2.5 Perform?
The biggest improvement over the previous version is agentic coding. The model is now significantly better at navigating codebases, modifying files, using tools, running tests, and fixing errors.
As you can see, Bonsai 2.5 performs close to the original model on most benchmarks despite being significantly smaller. It also achieves an average score of 77.2 across five tool-calling benchmarks, compared with 77.7 for the original model.
In terms of speed, PrismML reports approximately 204 tokens per second on an RTX 4090 using multi-token prediction. These are impressive results for such a highly compressed model, although the benchmarks are reported by the model developer.
Running Bonsai 2.5 27B Locally
In this section, you will learn how to download and run Bonsai 2.5 27B locally, launch a web interface, and access the model through an OpenAI-compatible API.
I tested the model on a Linux machine equipped with an NVIDIA GeForce RTX 4080 SUPER with 32GB of reported VRAM. However, as you will see in the screenshots below, the fully loaded model uses only around 6.5GB of VRAM.
1. Downloading the Pre-Built llama.cpp
To run the smallest version of the model, you need PrismML's customized version of llama.cpp.
Create a project directory, download the pre-built CUDA binaries, and extract them.
mkdir -p ~/bonsai
cd ~/bonsai
wget https://github.com/PrismML-Eng/llama.cpp/releases/download/prism-b12303-ba8becb/llama-prism-b12303-ba8becb-bin-linux-cuda-12.4-x64.tar.gz
mkdir -p bin
tar -xzf llama-prism-b12303-ba8becb-bin-linux-cuda-12.4-x64.tar.gz -C bin --strip-components=1
The binaries are already compiled, so you do not have to install CMake or build llama.cpp from source.
2. Verifying GPU Support
Before downloading the language model, verify that llama.cpp is installed correctly and can detect your NVIDIA GPU.
export LD_LIBRARY_PATH="$PWD/bin:$LD_LIBRARY_PATH"
./bin/llama-cli --version
./bin/llama-cli --list-devices
As you can see from the output below, llama.cpp is working correctly and has successfully detected my NVIDIA GPU.
version: 0.7.0-dev (build 12303, commit ba8becbe8)
built with GNU 11.4.0 for Linux x86_64
Available devices:
  CUDA0: NVIDIA GeForce RTX 4080 SUPER (32230 MiB, 31960 MiB free)
3. Downloading the Model
The model is available in three GGUF formats on Hugging Face. We will download the PTQ1_0 version, which takes up approximately 6GB of disk space.
wget -c https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF/resolve/main/Ternary-Bonsai-2.5-27B-PTQ1_0.gguf
You can download the model directly without installing any additional Python packages or the Hugging Face CLI.
4. Running the Model Locally
Once the download is complete, run the model using llama-cli and provide a simple coding prompt.
./bin/llama-cli \
    -m Ternary-Bonsai-2.5-27B-PTQ1_0.gguf \
    -ngl 99 -fa on -c 8192 \
    --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 \
    -p "Write a Python script to build a REST API." \
    -n 4096
The model will generate the code along with instructions for running the REST API.
I was able to achieve a prompt processing speed of 157.3 tokens per second and a generation speed of 87.7 tokens per second, which is quite impressive for a 27B model running locally.
You can also open another terminal and run the following command while the model is loaded to check GPU memory usage.
nvidia-smi
As shown in my GPU usage screenshot, the llama.cpp process consumes only 6,670 MiB (approximately 6.5 GiB) of VRAM. This makes the model particularly interesting for users with 8GB GPUs, although you may need to reduce the context length depending on the available memory.
5. Launching the Web Interface
Instead of interacting with the model through the terminal, you can launch the built-in web interface using llama-server.
./bin/llama-server \
    -m Ternary-Bonsai-2.5-27B-PTQ1_0.gguf \
    -ngl 99 -fa on -c 8192 -np 1 \
    --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 \
    --host 127.0.0.1 --port 8090
Open http://localhost:8090 in your browser, and you can start chatting with the model using a graphical interface.
The server also provides an OpenAI-compatible API. You can test it by sending a simple request using curl.
curl http://localhost:8090/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Ternary-Bonsai-2.5-27B-PTQ1_0.gguf",
    "messages": [
      {"role": "user", "content": "Write a Python script to create a snake game."}
    ],
    "temperature": 1.0,
    "max_tokens": 4096,
    "stream": false
  }'
You can now integrate the model into your own AI applications, coding agents, and development tools without relying on external APIs.
Final Thoughts
What I liked most about Bonsai 2.5 was how easy it was to set up and run locally. The model was fast, efficient, and consumed surprisingly little VRAM for a 27B-parameter model. You can even increase the context window depending on how much VRAM you have available, making it more useful for working with larger codebases and complex coding tasks.
Bonsai 2.5 shows that heavy compression no longer has to mean giving up most of a model's coding ability. If you have been looking for a capable local coding model but are limited by your GPU memory, I highly recommend giving it a try.
 
Abid Ali Awan (@1abidaliawan) is a certified data scientist professional who loves building machine learning models. Currently, he is focusing on content creation and writing technical blogs on machine learning and data science technologies. Abid holds a Master's degree in technology management and a bachelor's degree in telecommunication engineering. His vision is to build an AI product using a graph neural network for students struggling with mental illness.
