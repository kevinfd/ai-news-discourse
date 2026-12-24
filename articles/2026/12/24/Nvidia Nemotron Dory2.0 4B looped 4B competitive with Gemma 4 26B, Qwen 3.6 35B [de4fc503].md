---
id: "de4fc503b115e06d"
title: "Nvidia Nemotron Dory2.0 4B: looped 4B competitive with Gemma 4 26B, Qwen 3.6 35B"
url: "https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF"
link: "https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF"
source: "Hugging Face"
domain: "huggingface.co"
source_type: "community"
collector: "hackernews"
date: "2026-12-24T00:49:37Z"
published_date: "2026-12-24"
collected_at: "2026-12-24T13:03:37Z"
authors: ["nateb2022"]
language: "en"
summary: "Instructions to use nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF with libraries, inference providers, notebooks, and local apps. Follow these links to get started.\n- Notebooks\n- Google Colab\n- Kaggle\n- Local Apps Settings\n-  llama.cpp  How to use nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF with llama.cpp: Install (macOS, Linux) curl -LsSf https://llama.app/install.sh | sh # Start a local…"
tags: []
orgs: ["Nvidia", "OpenAI", "Google", "Meta", "Hugging Face", "Alibaba"]
topics: ["chips & infrastructure", "models & research", "agents & coding", "products & launches"]
content_source: "fulltext"
word_count: 4810
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51031390"
score: 93
comments: 36
community: "Hacker News"
---

# Nvidia Nemotron Dory2.0 4B: looped 4B competitive with Gemma 4 26B, Qwen 3.6 35B

Hugging Face · nateb2022 · 2026-12-24

Instructions to use nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF with libraries, inference providers, notebooks, and local apps. Follow these links to get started.
- Notebooks
- Google Colab
- Kaggle
- Local Apps Settings
-  llama.cpp  How to use nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF with llama.cpp: Install (macOS, Linux) curl -LsSf https://llama.app/install.sh | sh # Start a local OpenAI-compatible server with a web UI: llama serve -hf nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16 # Run inference directly in the terminal: llama cli -hf nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16 Install from WinGet (Windows) winget install llama.cpp # Start a local OpenAI-compatible server with a web UI: llama serve -hf nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16 # Run inference directly in the terminal: llama cli -hf nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16 Build from source code git clone https://github.com/ggml-org/llama.cpp.git cd llama.cpp cmake -B build cmake --build build -j --target llama-app # Start a local OpenAI-compatible server with a web UI: ./build/bin/llama serve -hf nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16 # Run inference directly in the terminal: ./build/bin/llama cli -hf nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16 Use Docker docker model run hf.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16
- Llama new
- LM Studio
- Jan
-  vLLM  How to use nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF with vLLM: Install from pip and serve model# Install vLLM from pip:
pip install vllm
# Start the vLLM server:
vllm serve "nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF"
# Call the server using curl (OpenAI-compatible API):
curl -X POST "http://localhost:8000/v1/chat/completions" \
	-H "Content-Type: application/json" \
	--data '{
		"model": "nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF",
		"messages": [
			{
				"role": "user",
				"content": "What is the capital of France?"
			}
		]
	}' Use Docker docker model run hf.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16
-  Ollama  How to use nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF with Ollama: ollama run hf.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16
- Unsloth Desktop
-  Pi  How to use nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF with Pi: Start the llama.cpp server # Install llama.cpp: brew install llama.cpp # Start a local OpenAI-compatible server: llama serve -hf nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16 Configure the model in Pi# Install Pi:
npm install -g @earendil-works/pi-coding-agent
# Add to ~/.pi/agent/models.json:
{
  "providers": {
    "llama-cpp": {
      "baseUrl": "http://localhost:9931/v1",
      "api": "openai-completions",
      "apiKey": "none",
      "models": [
        {
          "id": "nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16"
        }
      ]
    }
  }
} Run Pi # Start Pi in your project directory: pi
-  Docker Model Runner  How to use nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF with Docker Model Runner: docker model run hf.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16
-  Lemonade  How to use nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF with Lemonade: Pull the model # Download Lemonade from https://lemonade-server.ai/ lemonade pull nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16 Run and chat with the model lemonade run user.NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF-BF16 List all available models lemonade list
-  Hermes Agent  How to use nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF with Hermes Agent: Start the llama.cpp server # Install llama.cpp: brew install llama.cpp # Start a local OpenAI-compatible server: llama serve -hf nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16 Configure Hermes # Install Hermes: curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash hermes setup # Point Hermes at the local server: hermes config set model.provider custom hermes config set model.base_url http://127.0.0.1:9931/v1 hermes config set model.default nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16 Run Hermes hermes
- Atomic Chat
-  OpenClaw  How to use nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF with OpenClaw: Start the llama.cpp server # Install llama.cpp: brew install llama.cpp # Start a local OpenAI-compatible server: llama serve -hf nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16 Configure OpenClaw # Install OpenClaw: npm install -g openclaw@latest # Register the local server and set it as the default model: openclaw onboard --non-interactive --mode local \ --auth-choice custom-api-key \ --custom-base-url http://127.0.0.1:9931/v1 \ --custom-model-id "nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16" \ --custom-provider-id llama-cpp \ --custom-compatibility openai \ --custom-text-input \ --accept-risk \ --skip-health Run OpenClaw openclaw agent --local --agent main --message "Hello from Hugging Face"
NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF
Model Summary
This is the BF16 GGUF version of NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16 for llama.cpp.
NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF is a 4B-parameter looped language model developed by NVIDIA. Built on a hybrid Gated DeltaProduct (GDP) and attention architecture and trained with Elastic Latent Recurrence, Dory2.0 scales inference compute by repeatedly applying a shared block of layers, increasing computation per token without adding parameters. The loop count can be adjusted during inference, allowing a single checkpoint to serve different compute budgets. In our evaluations, additional loops improve reasoning accuracy while reducing the number of generated tokens, enabling Dory2.0 to compete with substantially larger models. This model is ready for commercial or non-commercial use.
Blog: Dory2.0 4B: A Looped Language Model That Teaches Itself
Paper: One Model to Loop Them All: Elastic Latent Recurrence for Language Models
Dory2.0 Architecture. The shared recurrent block runs k times, with k from 1 to 4 chosen per request. Each loop adds back the input block's output hin and receives loop conditioning ci, which encodes its position and the loop budget.
Highlights
- Elastic Inference Compute: Adjust the loop count per request to balance accuracy and compute using a single checkpoint, without retraining or switching models. From one to four loops, AIME25 rises from 74.8 to 94.6 and SWE-bench Verified from 47.1 to 65.5.
- Strong Accuracy at 4B: At four loops, Dory2.0-4B achieves the highest score among the compared models on τ³-Banking, AIME25, AIME26, IMO-AnswerBench and AA-LCR, including models with substantially more parameters (see Benchmarks).
- Token-Efficient Reasoning: With looping, the model needs fewer generated tokens to solve a task. Extra computation per token goes into thinking in latent space rather than into longer outputs.
- Lower Cost per Solved Task: Shorter outputs and higher task completion rates can offset the additional computation per token. At two loops, Dory2.0 reduces the cost per solved task on most of the benchmarks compared with one loop.
- Memory-Efficient Looping: Dory2.0 supports last-loop key-value (KV) caching, which keeps a single cache per recurrent attention layer. When enabled, attention KV memory stays at the one-loop footprint, regardless of the inference loop count.
- Self-Speculative Decoding: The same checkpoint drafts tokens at one loop and verifies them at a higher loop count, accelerating decoding without a separate draft model.
- Multiple Formats: The model is available in BF16, NVFP4 and GGUF formats.
License/Terms of Use
Governing Download Terms: Use of this model is governed by the OpenMDW-1.1 model license.
Benchmarks
Benchmark numbers as a table
Additional loops improve reasoning accuracy while reducing output length. Compared with one loop, Dory2.0 generates 34%, 42% and 44% fewer output tokens at two, three and four loops, averaged over all benchmarks, with reductions of about 50% on math and agentic tasks.
Shorter outputs and higher task completion rates can offset the additional computation from looping. Cost per solved task combines output length, decode throughput and solve rate, relative to one loop. Values below 1.0× indicate a lower cost. At two loops, Dory2.0 lowers the cost per solved task on 10 of 13 benchmarks, by more than half on SciCode, GDPval and Terminal-Bench 2.1. At four loops, it is lower on six benchmarks.
Last-loop KV caching keeps attention KV memory at the one-loop footprint, regardless of loop count, with no retraining. By comparison, default per-loop caching uses 2.5× as much attention KV memory at four loops as at one loop. At K=4, last-loop caching retains most of the accuracy gains from looping.
Quick Start Guide
The model can be served with vLLM (an open-source inference engine) or llama.cpp.
vLLM
Note: Dory2.0 support in vLLM is under review in vllm-project/vllm#69214. Until it is included in a vLLM release, install vLLM from dory2-rebase-20261103. It adds the Dory2.0 model, per-request loop counts, last-loop KV caching, and self-speculative decoding (loop_draft) with prefix caching.
VLLM_USE_PRECOMPILED=1 \
VLLM_PRECOMPILED_WHEEL_COMMIT=0b5a44fe08c86883a71223ec2920865ca5c1a227 \
pip install "git+https://github.com/fladhak/vllm.git@dory2-rebase-20261103"
VLLM_USE_PRECOMPILED=1 reuses the prebuilt vLLM kernels of the upstream commit the branch is based on (0b5a44fe08), avoiding local CUDA compilation.
Launch the Server
vllm serve nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16 \
    --dtype bfloat16 \
    --max-model-len 262144 \
    --hf-overrides '{"n_recurrent_loops": 4, "recurrent_kv_cache_mode": "per_loop"}' \
    --speculative-config '{"method": "loop_draft", "num_speculative_tokens": 3, "draft_loops": 1}' \
    --enable-prefix-caching \
    --attention-config '{"backend": "FLASH_ATTN"}' \
    --reasoning-parser nemotron_v3 \
    --tool-call-parser qwen3_coder \
    --enable-auto-tool-choice
Validated context: 256K tokens. Lower --max-model-len if you are memory-constrained or want more KV-cache headroom at higher concurrency.
Choosing the Loop Count
We recommend two loops as the default starting point for a good balance between accuracy and compute. Most of the accuracy gain from looping comes from the second loop, with smaller gains beyond that (see the benchmarks).
Use one loop when minimizing compute per token is the priority. Consider four loops when additional accuracy matters more, particularly for agentic tasks such as Terminal-Bench and SWE-bench. Because higher loop counts can also reduce the number of generated tokens, evaluate the end-to-end latency and cost on your workload when choosing a setting.
To use a different loop count, update n_recurrent_loops in --hf-overrides in the command above.
Reducing the KV Cache Memory Overhead
By default, each loop keeps its own attention KV cache, so KV cache memory grows with the loop count. Last-loop KV caching instead keeps a single cache per recurrent attention layer where each loop overwrites the previous loop's entries, so the cache holds only the final loop's keys and values. This keeps the KV cache footprint at the one-loop size for any loop count, leaving more capacity for longer contexts or concurrent requests.
To enable it, set recurrent_kv_cache_mode to "last_loop". In our experiments, the accuracy with last-loop caching stays close to the per-loop mode with nearly unchanged output lengths (see the figure above).
Self-Speculative Decoding
The same checkpoint drafts tokens at a lower loop count and verifies them at the request's loop count in a single pass, so no separate draft model is needed. The command above enables it with --speculative-config '{"method": "loop_draft", "num_speculative_tokens": 3, "draft_loops": 1}'; draft_loops must be below n_recurrent_loops. Remove --speculative-config to serve without speculation.
Self-speculative decoding works with both per_loop and last_loop KV caching. With speculative decoding, prefix caching is off unless --enable-prefix-caching is passed, as in the command above. Prefix-cache entries are kept separate per loop count.
llama.cpp
Note: Dory2.0 support in llama.cpp is available in ggml-org/llama.cpp#32766. Until it is included in a llama.cpp release, build from the Dory2.0 enabled source below. These examples use the nemotron-academia branch and pin revision c7a2009584dce855eb7dece379010e89f1ceb521.
Build on Apple Silicon
These commands target native ARM64 macOS on Apple Silicon. Install Homebrew and Apple's Command Line Tools (xcode-select --install) first.
brew install cmake openssl@3
git clone --branch nemotron-academia https://github.com/shan18/llama.cpp.git llama.cpp-dory
cd llama.cpp-dory
git checkout --detach c7a2009584dce855eb7dece379010e89f1ceb521
HF_UI_VERSION=b12110 cmake -S . -B build \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_OSX_ARCHITECTURES=arm64 \
    -DCMAKE_OSX_SYSROOT="$(xcrun --show-sdk-path)" \
    -DGGML_METAL=ON -DGGML_METAL_EMBED_LIBRARY=ON \
    -DGGML_BLAS=ON -DGGML_BLAS_VENDOR=Apple \
    -DLLAMA_BUILD_SERVER=ON \
    -DLLAMA_BUILD_TESTS=OFF -DLLAMA_BUILD_EXAMPLES=OFF -DLLAMA_BUILD_APP=OFF \
    -DLLAMA_BUILD_UI=OFF -DLLAMA_USE_PREBUILT_UI=ON \
    -DLLAMA_OPENSSL=ON -DOPENSSL_ROOT_DIR="$(brew --prefix openssl@3)"
cmake --build build --target llama-server --parallel
./build/bin/llama-server --list-devices
The build uses Metal and a prebuilt browser UI. Confirm that --list-devices reports the Apple GPU before launching the server. No Python environment or JavaScript build is required to run the server.
Build on Linux with CUDA
These commands require Linux with a supported NVIDIA GPU and driver, the CUDA toolkit, a C/C++ compiler, CMake, and Git. Run them from the directory that will contain llama.cpp-dory/:
git clone --branch nemotron-academia https://github.com/shan18/llama.cpp.git llama.cpp-dory
cd llama.cpp-dory
git checkout --detach c7a2009584dce855eb7dece379010e89f1ceb521
HF_UI_VERSION=b12110 cmake -S . -B build-cuda \
    -DCMAKE_BUILD_TYPE=Release \
    -DGGML_CUDA=ON -DGGML_CUDA_GRAPHS=ON \
    -DGGML_NATIVE=OFF \
    -DLLAMA_BUILD_SERVER=ON \
    -DLLAMA_BUILD_TESTS=OFF -DLLAMA_BUILD_EXAMPLES=OFF -DLLAMA_BUILD_APP=OFF \
    -DLLAMA_BUILD_UI=OFF -DLLAMA_USE_PREBUILT_UI=ON
cmake --build build-cuda --target llama-server --parallel
./build-cuda/bin/llama-server --list-devices
For NVIDIA GB300, add -DCMAKE_CUDA_ARCHITECTURES=103 to the CMake command. For another NVIDIA GPU, set the option to its CUDA compute capability or omit it for native detection. Confirm that --list-devices reports the NVIDIA GPU before launching the server.
Download the GGUF Checkpoint
Download the NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16.gguf checkpoint and place it in llama.cpp-dory/.
Launch the Server
Apple Silicon
From llama.cpp-dory/, start a local server with two loops and reasoning enabled:
./build/bin/llama-server \
    -m ./NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16.gguf \
    --alias dory \
    --host 127.0.0.1 --port 8080 \
    -ngl 999 \
    --ctx-size 4096 --parallel 1 \
    --batch-size 512 --ubatch-size 512 \
    --cache-type-k f16 --cache-type-v f16 \
    --flash-attn on \
    --no-context-shift \
    --jinja --reasoning on \
    --temp 1.0 --top-p 0.95 --top-k 0 --min-p 0 --repeat-penalty 1 \
    --override-kv "dory2.num_loops=int:2,dory2.recurrent_kv_cache_mode=str:per_loop"
Linux with CUDA
From llama.cpp-dory/, start a local CUDA server with two loops and reasoning enabled:
export LD_LIBRARY_PATH="$PWD/build-cuda/bin${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
./build-cuda/bin/llama-server \
    -m ./NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16.gguf \
    --alias dory \
    --host 127.0.0.1 --port 8080 \
    -ngl 999 \
    --ctx-size 32768 --parallel 1 \
    --batch-size 512 --ubatch-size 512 \
    --cache-type-k f16 --cache-type-v f16 \
    --flash-attn on \
    --no-context-shift \
    --jinja --reasoning on \
    --temp 1.0 --top-p 0.95 --top-k 0 --min-p 0 --repeat-penalty 1 \
    --override-kv "dory2.num_loops=int:2,dory2.recurrent_kv_cache_mode=str:per_loop"
Keep -ngl 999 to request GPU offload for all model layers. Verify GPU detection and layer offload in the startup logs.
Once the server is ready, open http://127.0.0.1:8080 on the same machine for the chat interface. The server is local-only and unauthenticated. Its OpenAI-compatible API is at http://127.0.0.1:8080/v1, with model identifier dory from --alias. Use the API client examples below to prompt the model programmatically.
Loop Count and KV Cache
Set dory2.num_loops in --override-kv to 1, 2, 3, or 4. As with vLLM, start with two loops, use one loop to minimize compute per token, or consider four loops when accuracy matters more.
The command above uses per-loop KV caching. To keep the KV cache footprint at the one-loop size, replace its --override-kv argument with:
--override-kv "dory2.num_loops=int:2,dory2.recurrent_kv_cache_mode=str:last_loop"
API Client
The examples below use the OpenAI-compatible client. Reasoning is on by default; pass extra_body={"chat_template_kwargs": {"enable_thinking": False}} to turn it off. vLLM registers the model under the identifier passed to vllm serve unless --served-model-name is set; copy the identifier returned by GET /v1/models into MODEL below.
Recommended sampling settings are Temperature 1.0 and Top_P 0.95.
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8000/v1", api_key="EMPTY")
MODEL = "nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16"
MAX_TOKENS = 16000
For llama.cpp, use port 8080 and the dory alias instead. Use temperature 1.0 and top_p 0.95 in the examples below. The smaller output limit below leaves room for the prompt in the 4,096-token context; always keep prompt, history, and generated tokens within --ctx-size.
from openai import OpenAI
client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="EMPTY")
MODEL = "dory"
MAX_TOKENS = 2048
Chat
response = client.chat.completions.create(
    model=MODEL,
    messages=[{"role": "user", "content": "Write a haiku about GPUs"}],
    max_tokens=MAX_TOKENS,
    temperature=1.0,
    top_p=0.95,
)
print(response.choices[0].message.content)
Per-Request Loop Count (vLLM only)
response = client.chat.completions.create(
    model=MODEL,
    messages=[{"role": "user", "content": "What is 17 * 23?"}],
    max_tokens=MAX_TOKENS,
    temperature=1.0,
    top_p=0.95,
    extra_body={"vllm_xargs": {"num_loops": 2}},
)
print(response.choices[0].message.content)
Streaming
stream = client.chat.completions.create(
    model=MODEL,
    messages=[{"role": "user", "content": "Explain how a transformer works in two sentences"}],
    max_tokens=MAX_TOKENS,
    temperature=1.0,
    top_p=0.95,
    stream=True,
)
for chunk in stream:
    print(chunk.choices[0].delta.content or "", end="", flush=True)
Tool Calling
The vLLM launch command above already enables tool calling with --enable-auto-tool-choice --tool-call-parser qwen3_coder --reasoning-parser nemotron_v3.
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get the current weather for a city",
        "parameters": {
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"],
        },
    },
}]
response = client.chat.completions.create(
    model=MODEL,
    messages=[{"role": "user", "content": "What's the weather in Santa Clara?"}],
    tools=tools,
    max_tokens=MAX_TOKENS,
    temperature=1.0,
    top_p=0.95,
)
print(response.choices[0].message.tool_calls)
Deployment Geography: Global
Use Case
NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF is a research model for general-purpose reasoning, intended to be used in English and code contexts. Its loop count can be set per request, so a single checkpoint can trade inference compute for accuracy. It is intended to be used by developers designing AI agent systems, chatbots, RAG systems, and other AI-powered applications, as well as by researchers studying looped language models.
Release Date
Hugging Face - 12/22/2026 via Hugging Face
Model Architecture
- Architecture Type: Other: Looped (latent-recurrent) hybrid Gated DeltaProduct (GDP) and attention model
- Network Architecture: Other: Looped hybrid GDP model; 14 input, 24 recurrent and 14 output layers
- Number of model parameters: 4B
Model Design
The model was pre-trained on 7T tokens at 8K context length followed by a context extension phase of 50B tokens at 256K context length. It supports up to 256K context length.
Training Methodology
Dory2.0-4B is trained with Elastic Latent Recurrence (see the paper).
Stage 1: Pre-Training
- NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16 model was pre-trained on 7T at 8K context length, with crawled and synthetic code, math, science, and general knowledge data.
- Pre-training was followed by a context extension phase of 50B tokens at 256K context length.
- Software used for pre-training: MegatronLM
Stage 2: Supervised Fine-Tuning
- The model was further fine-tuned on an NVIDIA-curated SFT dataset.
Stage 3: Reinforcement Learning
- The model underwent multi-environment reinforcement learning using GRPO (Group Relative Policy Optimization) across math, code, science, instruction following, multi-step tool use, multi-turn conversations, and structured output environments. It utilized an asynchronous RL architecture that decouples training from inference.
- Software used for reinforcement learning: NeMo RL, NeMo Gym
Stage 4: GGUF Conversion
- NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF is a BF16 GGUF export of NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16 for llama.cpp.
Input
- Input Type(s): Text
- Input Format(s): String
- Input Parameters: One-Dimensional (1D): Sequences
- Other Properties Related to Input: Maximum context length up to 256K tokens. Supported language: English.
Output
- Output Type(s): Text
- Output Format: String
- Output Parameters: One-Dimensional (1D): Sequences
- Other Properties Related to Output: Maximum context length up to 256K tokens. Our AI models are designed and/or optimized to run on NVIDIA GPU-accelerated systems. By leveraging NVIDIA's hardware (e.g. GPU cores) and software frameworks (e.g., CUDA libraries), the model achieves faster training and inference times compared to CPU-only solutions.
Software Integration
- Runtime Engine(s): PyTorch
- Supported Hardware Microarchitecture Compatibility: NVIDIA Blackwell; NVIDIA Hopper
- Preferred/Supported Operating System(s): Linux
The integration of foundation and fine-tuned models into AI systems requires additional testing using use-case-specific data to ensure safe and effective deployment. Following the V-model methodology, iterative testing and validation at both unit and system levels are essential to mitigate risks, meet technical and functional requirements, and ensure compliance with safety and ethical standards before deployment.
Model Version(s)
- v2.0: the model can be integrated into AI systems through the vLLM OpenAI-compatible server or llama.cpp (GGUF); see the Quick Start Guide.
Training, Testing, and Evaluation Datasets
Training
Data Modality: Text
Training Data Size: 1 Billion to 10 Trillion Tokens (7 trillion tokens for pre-training; 50 billion tokens for context extension)
Total Size: 4,494,540 supervised fine-tuning samples, plus 7.05 trillion tokens of pre-training text whose document count is not disclosed (3.1 trillion tokens from the Nemotron 3 Ultra phase 1 blend, 3.9 trillion tokens from the phase 2 blend, and 50 billion tokens for context extension)
Total Number of Datasets: 215 (111 pre-training dataset groups with 1,998 data files across the two blends, 81 supervised fine-tuning datasets, and 23 reinforcement learning environments)
Dataset partition: Training [100%], testing [0%], validation [0%]
Time period for training data collection: 2013 to 2026
Time period for testing data collection: 2013 to 2026
Time period for validation data collection: 2013 to 2026  
Data processing: Web text is downloaded from Common Crawl snapshots CC-MAIN-2013-20 through CC-MAIN-2025-13 (English) and CC-MAIN-2024-51, CC-MAIN-2025-08 and CC-MAIN-2025-18 (other languages), then deduplicated and filtered with model-based quality classifiers and heuristics as described in the Nemotron-CC paper; for languages without reliable quality classifiers, heuristic filtering is used instead. Source code is collected from GitHub, and files whose license is not in a permissive-license set are removed. Documents such as PDFs, books and papers are converted to text and categorized by domain. Synthetic data is generated from seed datasets with the models listed in the synthetic-data tables below, then checked with automated verification (compilers, numerical checks, language identification) and filtered for quality. Benchmark data is decontaminated from reasoning-style training data. The data is tokenized and combined into two weighted blends: the phase 1 blend (1,975 data files, 3.1 trillion tokens consumed) and the phase 2 blend (1,260 data files, 3.9 trillion tokens consumed), which keeps most phase 1 sources, drops lower-quality ones and adds newer document, code and domain data. Validation and test splits are held out from the phase 1 sources.
Harmful data mitigation: Training datasets were passed through layered automated and human safeguards designed to reduce the presence of illegal, harmful or policy-violating content, including child sexual abuse material (CSAM), sexual content involving minors, weapons and criminal-planning content, harassment, hate speech, profanity, threats and incitement to violence, self-harm and suicide-related content, and graphic violence. A guard model fine-tuned on the Nemotron Content Safety Dataset v2 was used to exclude potentially illegal or harmful content from training and to quality-filter synthetically generated data. Translated web data is safety-filtered before use. Safety-alignment datasets, rule-based filtering and model-based filtering were also used, and datasets were subject to content-safety checks appropriate to their source. In post-training, malformed examples are removed with structural checks, reasoning traces with pathological repetition are removed, and keyword- and regex-based filters remove trajectories that align with specific political entities or promote nationalistic narratives. To respect rights reservations relevant to text and data mining, NVIDIA respects robots.txt directives at the domains accessed where those directives constitute a reservation of rights under Article 4(3) of Directive (EU) 2019/790, and filters datasets on any actionable metadata identifiers provided by rightsholders. Synthetic data is evaluated through internal validation before inclusion. After training, benchmark evaluations and red-team testing are applied to surface remaining safety gaps, and dataset review continues after release. More details are in the Public Summary of Training Content.
Dataset Properties: Data count: 4,494,540 supervised fine-tuning samples and 7 trillion pre-training tokens plus 50 billion context-extension tokens (pre-training document count not disclosed). Modality: text, including code. Content includes webpages, dialogue, articles, code, math and science problems, and synthetic reasoning and question-answering data. Linguistic characteristics: English natural language (about 5% of pre-training tokens are in 11 other languages: Arabic, Chinese, French, German, Hebrew, Hindi, Italian, Japanese, Korean, Portuguese and Spanish) and 43 programming languages; post-training data is primarily English.
Data Collection Method by dataset: Hybrid: Automated, Manually-Collected, Synthetic
Labeling Method by dataset: Hybrid: Automated, Manually-Labeled, Synthetic  
NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF is pre-trained on a large corpus of high-quality curated and synthetically-generated data. It is trained in the English language, as well as 11 other languages and 43 programming languages. Our sources cover a variety of document types such as: webpages, dialogue, articles, and other written materials. The corpus spans domains including legal, math, science, finance, and more. We also include a small portion of question-answering, and alignment style data to improve model accuracy. The model was pre-trained for 7 trillion tokens using the two NVIDIA Nemotron 3 Ultra pre-training blends (3.1 trillion tokens from phase 1, then 3.9 trillion tokens from phase 2), followed by 50 billion tokens of context extension.
The post-training corpus for NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF consists of high-quality curated and synthetically-generated data. The primary language used for post-training is English.
These datasets, such as FinePDFs, EssentialWeb, HotpotQA, SQuAD, and HelpSteer3, do not collectively or exhaustively represent all demographic groups (and proportionally therein). For instance, these datasets do not contain explicit mentions of demographic classes such as age, gender, or ethnicity in 64-99% of samples, depending on the source. In the subset where such terms are present, document-based datasets (FinePDFs and EssentialWeb) contain representational skews, such as references to "male" outnumbering those to "female", and mentions of "White" as the most frequent among ethnic identifiers (comprising 43-44% of ethnicity mentions). To mitigate these imbalances, we recommend considering evaluation techniques such as bias audits, fine-tuning with demographically balanced datasets, and mitigation strategies like counterfactual data augmentation to align with the desired model behavior. This evaluation used a 3,000-sample subset per dataset, identified as the optimal threshold for maximizing embedder accuracy.
During post-training, we generate synthetic data by distilling trajectories and solutions from strong teacher models and agent systems, often grounded in real tasks or documents and aggressively filtered for quality. For math, code, and science, we start from curated problem sets and use open source permissive models such as GPT-OSS-120B to produce step-by-step reasoning traces, candidate solutions, best-of-n selection traces, and verified CUDA kernels. For long-context and science, we build synthetic QA and reasoning data by retrieving passages from long documents, generating MCQ/OpenQA questions and answers, and paraphrasing them into multiple prompt/response formats to ensure diversity. Across all pipelines we stack automated verification—compilers, numerical checks, language identification—to ensure our data is high quality.
For all domains, we apply a unified data filtering pipeline to ensure that only high-quality, license-compliant, and verifiable samples are used for post-training. We first discard malformed examples using structural checks (e.g., missing tool definitions when tool calls are present). We then aggressively filter reasoning traces exhibiting pathological repetition, such as repeated n-grams within a sliding window or across the entire trajectory, which we found to be a strong indicator of malformed or low-quality reasoning. Finally, based on internal audits of synthetically generated datasets, we observed that some teacher models occasionally produce reasoning traces and final responses that implicitly align with specific political entities or promote nationalistic narratives. To mitigate this, we apply targeted keyword- and regex-based filters and remove all trajectories matching such behavior.
For more information about the datasets used to train this model, please see the Public Summary of Training Content
Detailed Training Dataset Information
For Detailed Dataset Information: Click here!
Base Pre-Training Corpus (Nemotron 3 Foundation)
NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF was pre-trained on the same phase 1 and phase 2 blends as NVIDIA-Nemotron-3-Ultra, drawn from the Nemotron-3-Ultra corpus. The token counts below are for the full collections; Dory2.0 sampled 7 trillion tokens from these blends. The corpus comprises the following datasets from the Nemotron Pretraining Datasets collection:
Public Datasets
Crawled and Scraped from Online Sources by NVIDIA
The English Common Crawl data was downloaded from the Common Crawl Foundation (see their FAQ for details on their crawling) and includes the snapshots CC-MAIN-2013-20 through CC-MAIN-2025-13. The data was subsequently deduplicated and filtered in various ways described in the Nemotron-CC paper. Additionally, we extracted data for fifteen languages from the following three Common Crawl snapshots: CC-MAIN-2024-51, CC-MAIN-2025-08, CC-MAIN-2025-18. The fifteen languages included were Arabic, Chinese, Danish, Dutch, French, German, Italian, Japanese, Korean, Polish, Portuguese, Russian, Spanish, Swedish, and Thai. As we did not have reliable multilingual model-based quality classifiers available, we applied just heuristic filtering instead—similar to what we did for lower quality English data in the Nemotron-CC pipeline, but selectively removing some filters for some languages that did not work well. Deduplication was done in the same way as for Nemotron-CC.
The GitHub Crawl was collected using the GitHub REST API and the Amazon S3 API. Each crawl was operated in accordance with the rate limits set by its respective source, either GitHub or S3. We collect raw source code and subsequently remove any having a license which does not exist in our permissive-license set (for additional details, refer to the NVIDIA Nemotron 3 Ultra technical report).
Private Non-publicly Accessible Datasets of Third Parties
Private Non-publicly Accessible Datasets by NVIDIA
NVIDIA-Sourced Synthetic Datasets (Pre-Training)
NVIDIA-Sourced Synthetic Datasets (Post-Training)
The supervised fine-tuning data is the text portion of the NVIDIA-Nemotron-3.5-Super post-training data: 81 datasets with 4,494,540 samples in total. Reinforcement learning used 23 environments from the same post-training data (math, science, code, software engineering, tool use, search, instruction following, long context, structured outputs, safety and abstention). The rows below are the corresponding entries from the NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16 model card.
Internally-Generated / User-Sourced Data
Self-Sourced Synthetic Data
Testing Datasets
Data Collection Method by dataset: Hybrid: Automated, Manually-Collected, Synthetic
Labeling Method by dataset: Hybrid: Automated, Manually-Labeled, Synthetic
Properties: 13 public benchmarks, listed in the Benchmarks section: agentic tasks (GDPval, 220 tasks; τ³-Banking, 97 tasks; Terminal-Bench 2.1, 89 tasks), knowledge (HLE, 2,158 text-only questions; GPQA Diamond, 198 questions), math (AIME25, 30 problems; AIME26, 30 problems; IMO-AnswerBench, 400 problems), coding (SciCode, 65 problems with 288 subproblems; LiveCodeBench v6, 454 problems; SWE-bench Verified, 500 tasks), instruction following (IFBench, 300 prompts) and long-context reasoning (AA-LCR, 100 questions).
Data count: 4,864 items in total
Modality: Text, including code
Nature of content: Publicly released benchmark questions, problems and agentic tasks with reference answers or automated graders; not intended to contain personal data
Linguistic characteristics: English natural language and source code
Evaluation Datasets
Data Collection Method by dataset: Hybrid: Automated, Manually-Collected, Synthetic
Labeling Method by dataset: Hybrid: Automated, Manually-Labeled, Synthetic
Properties: 13 public benchmarks, listed in the Benchmarks section: agentic tasks (GDPval, 220 tasks; τ³-Banking, 97 tasks; Terminal-Bench 2.1, 89 tasks), knowledge (HLE, 2,158 text-only questions; GPQA Diamond, 198 questions), math (AIME25, 30 problems; AIME26, 30 problems; IMO-AnswerBench, 400 problems), coding (SciCode, 65 problems with 288 subproblems; LiveCodeBench v6, 454 problems; SWE-bench Verified, 500 tasks), instruction following (IFBench, 300 prompts) and long-context reasoning (AA-LCR, 100 questions).
Data count: 4,864 items in total
Modality: Text, including code
Nature of content: Publicly released benchmark questions, problems and agentic tasks with reference answers or automated graders; not intended to contain personal data
Linguistic characteristics: English natural language and source code
Inference
- Acceleration Engine: llama.cpp
- Test Hardware:
  - NVIDIA Hopper H100
  - NVIDIA Blackwell B200
  - NVIDIA Blackwell B300
  - NVIDIA Blackwell DGX Spark
Other Checkpoint Formats
In addition to this GGUF checkpoint, other versions of Dory2.0-4B are available:
- NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16: BF16 checkpoint for vLLM.
- NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4: mixed-precision export (NVFP4 and MXFP8 weights, BF16 activations; about 3.5 GB) for vLLM.
Ethical Considerations
NVIDIA believes Trustworthy AI is a shared responsibility and we have established policies and practices to enable development for a wide array of AI applications. When downloaded or used in accordance with our terms of service, developers should work with their internal model team to ensure this model meets requirements for the relevant industry and use case and addresses unforeseen product misuse.
We advise against circumvention of any provided safety guardrails contained in the Model without a substantially similar guardrail appropriate for your use case. For more details: Safety and Explainability Subcards.
For more detailed information on ethical considerations for this model, please see the Model Card++ Bias, and Privacy Subcards.
Please report model quality, risk, security vulnerabilities or NVIDIA AI Concerns here.
- Downloads last month
- 26,381
16-bit
