---
id: "6dd2adaed7878f54"
title: "DeepSeek-v4.1-Flash-1214 is out"
url: "https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214"
link: "https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214"
source: "Hugging Face"
domain: "huggingface.co"
source_type: "community"
collector: "hackernews"
date: "2026-12-14T12:06:02Z"
published_date: "2026-12-14"
collected_at: "2026-12-14T13:04:52Z"
authors: ["bananaquant"]
language: "en"
summary: "Run this model with HF Jobs\nRun deepseek-ai/DeepSeek-V4.1-Flash-1214 on Hugging Face's managed compute, monitor its progress, and retrieve the results when it's done.\nPaste one of these prompts into your coding agent:\nFine-tune on my dataset\nUse HF Jobs and TRL to fine-tune https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214. Ask me which dataset to train on, then push the fine-tuned…"
tags: []
orgs: ["DeepSeek", "OpenAI", "Anthropic", "Google", "Hugging Face"]
topics: ["models & research", "jobs & society", "agents & coding", "chips & infrastructure"]
content_source: "fulltext"
word_count: 913
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50888693"
score: 44
comments: 10
community: "Hacker News"
---

# DeepSeek-v4.1-Flash-1214 is out

Hugging Face · bananaquant · 2026-12-14

Run this model with HF Jobs
Run deepseek-ai/DeepSeek-V4.1-Flash-1214 on Hugging Face's managed compute, monitor its progress, and retrieve the results when it's done.
Paste one of these prompts into your coding agent:
Fine-tune on my dataset
Use HF Jobs and TRL to fine-tune https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214. Ask me which dataset to train on, then push the fine-tuned model to a new model repo. Run `hf jobs --help` first to learn the CLI.
Run batch inference
Use HF Jobs to run batch inference with https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 on the inputs in a mounted HF Bucket. Ask me which Bucket to use, then write the outputs back to it and keep each input ID. Run `hf jobs --help` first to learn the CLI.
Evaluate on a benchmark
Use HF Jobs to evaluate https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214. Ask me which benchmark to run, then save the scores and the per-example results to a new dataset repo. Run `hf jobs --help` first to learn the CLI.
Quantize for lower memory use
Use HF Jobs to create a 4-bit version of https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214. Push it to a new model repo, then reload it from there and report its memory footprint. Run `hf jobs --help` first to learn the CLI.
Instructions to use deepseek-ai/DeepSeek-V4.1-Flash-1214 with libraries, inference providers, notebooks, and local apps. Follow these links to get started.
- Libraries
-  Transformers How to use deepseek-ai/DeepSeek-V4.1-Flash-1214 with Transformers: # Use a pipeline as a high-level helper
from transformers import pipeline
pipe = pipeline("image-text-to-text", model="deepseek-ai/DeepSeek-V4.1-Flash-1214")
messages = [
    {
        "role": "user",
        "content": [
            {"type": "image", "url": "https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/p-blog/candy.JPG"},
            {"type": "text", "text": "What animal is on the candy?"}
        ]
    },
]
pipe(text=messages) # pip install -U transformers accelerate
# Load model directly
from transformers import AutoModelForCausalLM
model = AutoModelForCausalLM.from_pretrained("deepseek-ai/DeepSeek-V4.1-Flash-1214", device_map="auto")
- Notebooks
- Google Colab
- Kaggle
- Local Apps Settings
-  vLLM  How to use deepseek-ai/DeepSeek-V4.1-Flash-1214 with vLLM: Install from pip and serve model# Install vLLM from pip:
pip install vllm
# Start the vLLM server:
vllm serve "deepseek-ai/DeepSeek-V4.1-Flash-1214"
# Call the server using curl (OpenAI-compatible API):
curl -X POST "http://localhost:8000/v1/chat/completions" \
	-H "Content-Type: application/json" \
	--data '{
		"model": "deepseek-ai/DeepSeek-V4.1-Flash-1214",
		"messages": [
			{
				"role": "user",
				"content": [
					{
						"type": "text",
						"text": "Describe this image in one sentence."
					},
					{
						"type": "image_url",
						"image_url": {
							"url": "https://cdn.britannica.com/61/93061-050-99147DCE/Statue-of-Liberty-Island-New-York-Bay.jpg"
						}
					}
				]
			}
		]
	}' Use Docker docker model run hf.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
-  SGLang  How to use deepseek-ai/DeepSeek-V4.1-Flash-1214 with SGLang: Install from pip and serve model# Install SGLang from pip:
pip install sglang
# Start the SGLang server:
python3 -m sglang.launch_server \
    --model-path "deepseek-ai/DeepSeek-V4.1-Flash-1214" \
    --host 0.0.0.0 \
    --port 30000
# Call the server using curl (OpenAI-compatible API):
curl -X POST "http://localhost:30000/v1/chat/completions" \
	-H "Content-Type: application/json" \
	--data '{
		"model": "deepseek-ai/DeepSeek-V4.1-Flash-1214",
		"messages": [
			{
				"role": "user",
				"content": [
					{
						"type": "text",
						"text": "Describe this image in one sentence."
					},
					{
						"type": "image_url",
						"image_url": {
							"url": "https://cdn.britannica.com/61/93061-050-99147DCE/Statue-of-Liberty-Island-New-York-Bay.jpg"
						}
					}
				]
			}
		]
	}' Use Docker imagesdocker run --gpus all \
    --shm-size 32g \
    -p 30000:30000 \
    -v ~/.cache/huggingface:/root/.cache/huggingface \
    --env "HF_TOKEN=<secret>" \
    --ipc=host \
    lmsysorg/sglang:latest \
    python3 -m sglang.launch_server \
        --model-path "deepseek-ai/DeepSeek-V4.1-Flash-1214" \
        --host 0.0.0.0 \
        --port 30000
# Call the server using curl (OpenAI-compatible API):
curl -X POST "http://localhost:30000/v1/chat/completions" \
	-H "Content-Type: application/json" \
	--data '{
		"model": "deepseek-ai/DeepSeek-V4.1-Flash-1214",
		"messages": [
			{
				"role": "user",
				"content": [
					{
						"type": "text",
						"text": "Describe this image in one sentence."
					},
					{
						"type": "image_url",
						"image_url": {
							"url": "https://cdn.britannica.com/61/93061-050-99147DCE/Statue-of-Liberty-Island-New-York-Bay.jpg"
						}
					}
				]
			}
		]
	}'
-  Docker Model Runner  How to use deepseek-ai/DeepSeek-V4.1-Flash-1214 with Docker Model Runner: docker model run hf.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
DeepSeek-V4.1-Flash-1214
Introduction
DeepSeek-V4.1-Flash-1214 is an upgraded release building on DeepSeek-V4.1-Flash and DeepSeek-V4.1-Flash-1017, systematically addressing key limitations from earlier versions. Across our benchmarks, DeepSeek-V4.1-Flash-1214 achieves overall performance on par with open-source models several times its size, though it still trails leading proprietary models.
Coding-agent benchmarks for DeepSeek-V4.1-Flash-1214 are evaluated using the Claude Code harness. THU-ResearchMath is a private benchmark from Tsinghua University comprising 65 research-level mathematics problems.
Compared with DeepSeek-V4.1-Flash-1017, DeepSeek-V4.1-Flash-1214 keeps total output length comparable while using parallel tool calling to substantially reduce tool-call round trips and wait time, dramatically shortening end-to-end task completion time.
Substantial improvement in the performance–wall-clock time Pareto frontier on coding (DeepSWE v1.1) and long-horizon (Terminal-Bench 4.1) tasks.
Prompt Encoding
The encoding folder contains a self-contained Python reference implementation (encoding.py) with test cases for multi-turn conversations, tool calling, thinking mode, numeric reasoning effort, mid-conversation system messages, and interleaved image content. We also include a Jinja-format chat template (chat_template.jinja) for reference only; in case of any discrepancy, the encoding implementation is authoritative.
For production use, we additionally release deepseek-recipe, a set of Rust libraries with Python bindings that provides the same prompt format as a maintained, protocol-aware toolkit. It converts Messages, Chat Completions, and Responses API requests into the Conversation format, encodes them into DeepSeek V4 and V4.1 prompts or token IDs, and parses model output back into complete or streamed responses — covering thinking, tool calls, images, and generation settings. Model inference, tool execution, and HTTP transport are left to the caller.
Minimal Inference
Please refer to the inference folder for instructions on weight conversion and running inference locally.
Recommended sampling parameters:
License
This repository and the model weights are licensed under the MIT License.
Citation
@misc{deepseekai2026deepseekv41flash,
      title={DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression},
      author={DeepSeek-AI},
      year={2026},
}
Contact
If you have any questions, please raise an issue or contact us at service@deepseek.com.
- Downloads last month
- -
Model tree for deepseek-ai/DeepSeek-V4.1-Flash-1214
Evaluation results
- harborframework/terminal-bench · Terminalbench 4 1 View evaluation results leaderboard
- harborframework/terminal-bench-science · Terminalbenchscience 0 1 View evaluation results leaderboard
