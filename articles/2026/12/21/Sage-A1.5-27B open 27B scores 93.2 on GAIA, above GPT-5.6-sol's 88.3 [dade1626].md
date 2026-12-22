---
id: "dade1626fe11992c"
title: "Sage-A1.5-27B: open 27B scores 93.2 on GAIA, above GPT-5.6-sol's 88.3"
url: "https://huggingface.co/InternScience/Sage-A1.5-27B"
link: "https://huggingface.co/InternScience/Sage-A1.5-27B"
source: "Hugging Face"
domain: "huggingface.co"
source_type: "community"
collector: "hackernews"
date: "2026-12-21T05:10:39Z"
published_date: "2026-12-21"
collected_at: "2026-12-22T13:03:44Z"
authors: ["wondersky"]
language: "en"
summary: "Run this model with HF Jobs\nRun InternScience/Sage-A1.5-27B on Hugging Face's managed compute, monitor its progress, and retrieve the results when it's done.\nPaste one of these prompts into your coding agent:\nFine-tune on my dataset\nUse HF Jobs and TRL to fine-tune https://huggingface.co/InternScience/Sage-A1.5-27B. Ask me which dataset to train on, then push the fine-tuned model to a new model…"
tags: []
orgs: ["OpenAI", "Hugging Face", "Google"]
topics: ["models & research", "jobs & society", "agents & coding", "chips & infrastructure"]
content_source: "fulltext"
word_count: 2173
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50986015"
score: 10
comments: 0
community: "Hacker News"
---

# Sage-A1.5-27B: open 27B scores 93.2 on GAIA, above GPT-5.6-sol's 88.3

Hugging Face · wondersky · 2026-12-21

Run this model with HF Jobs
Run InternScience/Sage-A1.5-27B on Hugging Face's managed compute, monitor its progress, and retrieve the results when it's done.
Paste one of these prompts into your coding agent:
Fine-tune on my dataset
Use HF Jobs and TRL to fine-tune https://huggingface.co/InternScience/Sage-A1.5-27B. Ask me which dataset to train on, then push the fine-tuned model to a new model repo. Run `hf jobs --help` first to learn the CLI.
Run batch inference
Use HF Jobs to run batch inference with https://huggingface.co/InternScience/Sage-A1.5-27B on the inputs in a mounted HF Bucket. Ask me which Bucket to use, then write the outputs back to it and keep each input ID. Run `hf jobs --help` first to learn the CLI.
Evaluate on a benchmark
Use HF Jobs to evaluate https://huggingface.co/InternScience/Sage-A1.5-27B. Ask me which benchmark to run, then save the scores and the per-example results to a new dataset repo. Run `hf jobs --help` first to learn the CLI.
Quantize for lower memory use
Use HF Jobs to create a 4-bit version of https://huggingface.co/InternScience/Sage-A1.5-27B. Push it to a new model repo, then reload it from there and report its memory footprint. Run `hf jobs --help` first to learn the CLI.
Instructions to use InternScience/Sage-A1.5-27B with libraries, inference providers, notebooks, and local apps. Follow these links to get started.
- Libraries
-  Transformers How to use InternScience/Sage-A1.5-27B with Transformers: # Use a pipeline as a high-level helper
from transformers import pipeline
pipe = pipeline("text-generation", model="InternScience/Sage-A1.5-27B")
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
from transformers import AutoProcessor, AutoModelForMultimodalLM
processor = AutoProcessor.from_pretrained("InternScience/Sage-A1.5-27B")
model = AutoModelForMultimodalLM.from_pretrained("InternScience/Sage-A1.5-27B", device_map="auto")
messages = [
    {
        "role": "user",
        "content": [
            {"type": "image", "url": "https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/p-blog/candy.JPG"},
            {"type": "text", "text": "What animal is on the candy?"}
        ]
    },
]
inputs = processor.apply_chat_template(
	messages,
	add_generation_prompt=True,
	tokenize=True,
	return_dict=True,
	return_tensors="pt",
).to(model.device)
outputs = model.generate(**inputs, max_new_tokens=256)
print(processor.decode(outputs[0][inputs["input_ids"].shape[-1]:]))
- Notebooks
- Google Colab
- Kaggle
- Local Apps Settings
-  vLLM  How to use InternScience/Sage-A1.5-27B with vLLM: Install from pip and serve model# Install vLLM from pip:
pip install vllm
# Start the vLLM server:
vllm serve "InternScience/Sage-A1.5-27B"
# Call the server using curl (OpenAI-compatible API):
curl -X POST "http://localhost:8000/v1/chat/completions" \
	-H "Content-Type: application/json" \
	--data '{
		"model": "InternScience/Sage-A1.5-27B",
		"messages": [
			{
				"role": "user",
				"content": "What is the capital of France?"
			}
		]
	}' Use Docker docker model run hf.co/InternScience/Sage-A1.5-27B
-  SGLang  How to use InternScience/Sage-A1.5-27B with SGLang: Install from pip and serve model# Install SGLang from pip:
pip install sglang
# Start the SGLang server:
python3 -m sglang.launch_server \
    --model-path "InternScience/Sage-A1.5-27B" \
    --host 0.0.0.0 \
    --port 30000
# Call the server using curl (OpenAI-compatible API):
curl -X POST "http://localhost:30000/v1/chat/completions" \
	-H "Content-Type: application/json" \
	--data '{
		"model": "InternScience/Sage-A1.5-27B",
		"messages": [
			{
				"role": "user",
				"content": "What is the capital of France?"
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
        --model-path "InternScience/Sage-A1.5-27B" \
        --host 0.0.0.0 \
        --port 30000
# Call the server using curl (OpenAI-compatible API):
curl -X POST "http://localhost:30000/v1/chat/completions" \
	-H "Content-Type: application/json" \
	--data '{
		"model": "InternScience/Sage-A1.5-27B",
		"messages": [
			{
				"role": "user",
				"content": "What is the capital of France?"
			}
		]
	}'
-  Docker Model Runner  How to use InternScience/Sage-A1.5-27B with Docker Model Runner: docker model run hf.co/InternScience/Sage-A1.5-27B
Sage-A1.5-27B
This repository contains the weights and configuration files for Sage-A1.5-27B in Hugging Face Transformers format. You can serve the model with SGLang or vLLM.
Sage-A1.5-27B is a dense, 27-billion-parameter model from Shanghai AI Laboratory for scientific tasks that require multiple steps of research, analysis, and verification. It builds on Qwen3.8-27B and Sage-A1.5.
Sage-A1.5-27B can divide a research question into independent tasks, delegate them to subagents, and check their findings against the available evidence. When results conflict, it can revise its plan and investigate alternative explanations.
View results for all 18 benchmarks
Highlights
- Agentic Orchestration allows subagents to investigate independent questions in parallel, each with its own context window.
- Verification Mode prompts the model to review its progress, check evidence, and revise its approach within the same turn.
- Agentic Reasoning helps the model break complex tasks into steps and adapt its plan as new results come in.
- Tool Use connects the model to search engines, code interpreters, and APIs through functions you provide.
- Open Scientific Discovery combines domain knowledge and tool use to explore research questions and produce analyses that researchers can inspect and build on.
- Instruction Following helps the model meet multiple requirements at once, including constraints on the scope and format of an answer.
Performance
We compare six models on 18 benchmarks across six categories. Sage-A1.5-27B leads on MatTools with 59.1 points, 5.9 ahead of GLM-5.3. On MLE-Lite, it ties GPT-5.6-sol for first place at 77.3.
- Sage-A1.5-27B ranks first among comparable models on 10 of 18 benchmarks. It leads this group on all five engineering tasks as well as BrowseComp, AA-LCR, HLE with tools, ALE-CLI, and MatTools.
- It outscores all three larger models on six benchmarks. Besides MatTools, these include GAIA (93.2), IFBench (73.5), FrontierScience-Olympiad (80.0), FrontierScience-Research (43.4), and CMT (76.0).
- It outperforms Qwen3.8-27B on 16 of 18 benchmarks. The three largest gains are in scientific research, on CMT (+64.0 points), FrontierScience-Research (+33.4), and HLE with tools (+26.2). Other gains include MatTools (+24.2), FrontierScience-Olympiad (+21.0), DeepSWE (+18.9), MLE-Lite (+11.4), and ALE-CLI (+10.2).
See Agent Capability Evaluation for score sources and evaluation methods.
🥇 Highest score across all six models, including ties
🟢 Highest score among comparable models when a larger model leads
We evaluate SWE-bench Pro and SWE-bench Multilingual offline using mini-SWE-agent with a temperature of 1.0, a top-p of 0.95, a 200K-token context window, and automatic context compaction.
Usage
Choose either SGLang or vLLM. Each example starts an OpenAI-compatible server at http://localhost:8000/v1.
The standard configuration uses the model's native context window of 262,144 tokens (256K).
SGLang
Install SGLang in a virtual environment with uv.
uv venv --python 3.12 --seed --managed-python
source .venv/bin/activate
uv pip install sglang
See the SGLang installation guide for additional setup options.
- Multi-token prediction (MTP) sglang serve --model-path InternScience/Sage-A1.5-27B \
  --trust-remote-code \
  --kv-cache-dtype fp8_e4m3 \
  --mem-fraction-static 0.85 \
  --attention-backend flashinfer \
  --chunked-prefill-size 32768 \
  --max-prefill-tokens 32768 \
  --reasoning-parser qwen3 \
  --tool-call-parser qwen3_coder \
  --mamba-full-memory-ratio 8.26 \
  --speculative-algorithm EAGLE \
  --speculative-num-steps 3 \
  --speculative-eagle-topk 1 \
  --speculative-num-draft-tokens 4 \
  --mamba-radix-cache-strategy extra_buffer \
  --mamba-ssm-dtype float32 \
  --port 8000
Extend the SGLang context window to 512K
Use --json-model-override-args to enable YaRN with a scaling factor of 2.0 and set
--context-length to 524,288 tokens.
SGLANG_ALLOW_OVERWRITE_LONGER_CONTEXT_LEN=1 \
sglang serve --model-path InternScience/Sage-A1.5-27B \
  --trust-remote-code \
  --kv-cache-dtype fp8_e4m3 \
  --mem-fraction-static 0.85 \
  --attention-backend flashinfer \
  --chunked-prefill-size 32768 \
  --max-prefill-tokens 32768 \
  --reasoning-parser qwen3 \
  --tool-call-parser qwen3_coder \
  --mamba-full-memory-ratio 8.26 \
  --speculative-algorithm EAGLE \
  --speculative-num-steps 3 \
  --speculative-eagle-topk 1 \
  --speculative-num-draft-tokens 4 \
  --mamba-radix-cache-strategy extra_buffer \
  --mamba-ssm-dtype float32 \
  --context-length 524288 \
  --json-model-override-args '{
      "text_config": {
          "rope_parameters": {
              "mrope_interleaved": true,
              "mrope_section": [11, 11, 10],
              "rope_type": "yarn",
              "rope_theta": 10000000,
              "partial_rotary_factor": 0.25,
              "factor": 2.0,
              "original_max_position_embeddings": 262144
          }
      }
  }' \
  --port 8000
vLLM
Install vLLM in a virtual environment with uv.
uv venv --python 3.12 --seed --managed-python
source .venv/bin/activate
uv pip install vllm --torch-backend=auto
See the vLLM installation guide for additional setup options.
- Multi-token prediction (MTP) vllm serve InternScience/Sage-A1.5-27B \
  --tensor-parallel-size 1 \
  --enable-auto-tool-choice \
  --tool-call-parser qwen3_coder \
  --reasoning-parser qwen3 \
  --speculative-config '{"method":"mtp","num_speculative_tokens":3}' \
  --mm-encoder-tp-mode data \
  --port 8000
Extend the vLLM context window to 512K
Use --hf-overrides to enable YaRN with a scaling factor of 2.0 and set
--max-model-len to 524,288 tokens.
VLLM_ALLOW_LONG_MAX_MODEL_LEN=1 \
vllm serve InternScience/Sage-A1.5-27B \
  --tensor-parallel-size 1 \
  --enable-auto-tool-choice \
  --tool-call-parser qwen3_coder \
  --reasoning-parser qwen3 \
  --speculative-config '{"method":"mtp","num_speculative_tokens":3}' \
  --mm-encoder-tp-mode data \
  --max-model-len 524288 \
  --hf-overrides '{
    "text_config": {
      "rope_parameters": {
        "rope_type": "yarn",
        "rope_theta": 10000000,
        "partial_rotary_factor": 0.25,
        "factor": 2.0,
        "original_max_position_embeddings": 262144,
        "mrope_interleaved": true,
        "mrope_section": [11, 11, 10]
      }
    }
  }' \
  --port 8000
Advanced Modes
Both advanced modes are off by default. To enable Agentic Orchestration, register a tool in your application. To enable Verification Mode, set a flag in the chat template for each request.
Agentic Orchestration
Agentic Orchestration lets the model delegate independent questions to subagents that work
in parallel. Each subagent has its own context window and access to a set of tools.
The model calls spawn_subagent with a batch of tasks. Your application must handle the call,
run each task, and return the results to the model. The schema below describes the tool
interface. Your application supplies the implementation.
In the reference implementation, subagents inherit the main agent's tools by default.
Use subagent_tools to give them a different set of tools. For example, you can limit
subagents to web search and page reading while reserving code execution and access
to internal APIs for the main agent.
Register this schema alongside your other tools.
SPAWN_SUBAGENT_SCHEMA = {
    "type": "function",
    "function": {
        "name": "spawn_subagent",
        "description": (
            "Dispatch one or more sub-agents IN PARALLEL to investigate independent "
            "sub-questions. Each sub-agent has access to google_search and read_page "
            "but CANNOT see your conversation. You MUST give each sub-agent everything "
            "it needs via the `task`, `context`, and `expected_output` fields. Sub-agents "
            "return structured JSON: {answer, status, evidence, unresolved_issues}."
        ),
        "parameters": {
            "type": "object",
            "properties": {
                "tasks": {
                    "type": "array",
                    "minItems": 1,
                    "description": "List of independent sub-tasks to dispatch in parallel.",
                    "items": {
                        "type": "object",
                        "properties": {
                            "task": {
                                "type": "string",
                                "description": "Self-contained sub-question. The sub-agent has no other context.",
                            },
                            "context": {
                                "type": "string",
                                "description": "Background facts and constraints the sub-agent needs.",
                            },
                            "expected_output": {
                                "type": "string",
                                "description": "Form of the desired answer (e.g. 'a year YYYY', 'a person name').",
                            },
                        },
                        "required": ["task", "context", "expected_output"],
                    },
                },
            },
            "required": ["tasks"],
        },
    },
}
Subagents cannot see the main conversation. Provide a self-contained task, the relevant
context, and the expected_output for each one. Each subagent returns a JSON object with
four fields (answer, status, evidence, and unresolved_issues). The application passes
these results back to the main model in the order of the original tasks.
Implementation notes
- Keep tasks in the same batch independent. If a task depends on an earlier result,
wait for that result and submit the next task in a separate spawn_subagent call.
- Use expected_output to specify the answer format, such as a four-digit year or
a person's name. This makes the results easier to combine.
- Check status before using an answer. When a subagent cannot resolve a task, it returns "UNKNOWN" with a status of unknown or insufficient_evidence.
- The reference implementation allows five tasks per batch (max_tasks_per_spawn) and
20 turns per subagent (subagent_max_turns) by default. It rejects batches that
exceed the task limit.
- The example tool description gives subagents access to google_search and read_page.
If you change the available tools, update the description so the main agent knows
which tasks it can delegate.
Verification Mode
Verification Mode (see Highlights) is opt-in and off by default. Enable it per request by
passing verification through chat_template_kwargs; the chat template then appends the verification
protocol trigger to the end of your system message.
- OpenAI Python client (via extra_body):
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8000/v1", api_key="EMPTY")
response = client.chat.completions.create(
    model="InternScience/Sage-A1.5-27B",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Find the population of Beijing and cross-check it."},
    ],
    tools=TOOLS,
    extra_body={"chat_template_kwargs": {"verification": True}},
)
message = response.choices[0].message
print(message.reasoning_content)  # self-review happens inside the chain of thought
print(message.content)
- curl: curl http://localhost:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "InternScience/Sage-A1.5-27B",
    "messages": [
      {"role": "system", "content": "You are a helpful assistant."},
      {"role": "user", "content": "Find the population of Shanghai and cross-check it."}
    ],
    "chat_template_kwargs": {"verification": true}
  }'
Notes:
- A non-empty system message is required. Because the trigger is appended to the end of the system
content, a request with verification: true and no system message (or a whitespace-only one) is
rejected with HTTP 400.
- Pass a JSON boolean, not a string: {"verification": true}, not {"verification": "true"}.
- Omitting chat_template_kwargs is equivalent to {"verification": false}, which renders the prompt
unchanged.
- Verification Mode is independent of tool use — it works with or without tools.
- The self-review is emitted as reasoning content, so read reasoning_content in addition to content.
Recommended Sampling Parameters
We recommend these settings as a starting point for generation.
- temperature: 1.0
- top_p: 0.95
- top_k: 20
- min_p: 0.0
- presence_penalty: 1.5
- repetition_penalty: 1.0
Agent Capability Evaluation
We evaluate Sage-A1.5-27B with our open-source framework for tool use and multi-step reasoning. The Agents-A1 evaluation directory contains the scripts, task definitions, metrics, and instructions for reproducing the results.
For the other models in the performance table, we use scores from their original technical reports when available. For missing scores, we evaluate the model with the same protocol we use for Sage-A1.5-27B.
Citation
If you use Sage-A1.5-27B in your research, please cite the Sage-A1.5 technical report.
@misc{lou2026sagea15longhorizonexecutionscientific,
      title={Sage-A1.5: From Long-Horizon Execution to Scientific Exploration with Capability Composition},
      author={Sage-A1.5 Team},
      year={2026},
      eprint={2610.28578},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2610.28578},
}
- Downloads last month
- 92
