---
id: "888da600537d7b6f"
title: "AWS Reveals Open-Weight Model Ergo"
url: "https://huggingface.co/Amazon-FMR/Ergo"
link: "https://huggingface.co/Amazon-FMR/Ergo"
source: "Hugging Face"
domain: "huggingface.co"
source_type: "community"
collector: "hackernews"
date: "2026-12-01T17:55:08Z"
published_date: "2026-12-01"
collected_at: "2026-12-02T13:06:29Z"
authors: ["nathanfries"]
language: "en"
summary: "Instructions to use Amazon-FMR/Ergo with libraries, inference providers, notebooks, and local apps. Follow these links to get started.\n- Libraries\n-  Transformers How to use Amazon-FMR/Ergo with Transformers: # Use a pipeline as a high-level helper\nfrom transformers import pipeline\npipe = pipeline(\"text-generation\", model=\"Amazon-FMR/Ergo\")\nmessages = [\n    {\"role\": \"user\", \"content\": \"Who are…"
tags: []
orgs: ["Amazon", "OpenAI", "Google"]
topics: ["models & research", "safety & ethics", "agents & coding", "business & funding"]
content_source: "fulltext"
word_count: 1304
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50718438"
score: 10
comments: 1
community: "Hacker News"
---

# AWS Reveals Open-Weight Model Ergo

Hugging Face · nathanfries · 2026-12-01

Instructions to use Amazon-FMR/Ergo with libraries, inference providers, notebooks, and local apps. Follow these links to get started.
- Libraries
-  Transformers How to use Amazon-FMR/Ergo with Transformers: # Use a pipeline as a high-level helper
from transformers import pipeline
pipe = pipeline("text-generation", model="Amazon-FMR/Ergo")
messages = [
    {"role": "user", "content": "Who are you?"},
]
pipe(messages) # pip install -U transformers accelerate
# Load model directly
from transformers import AutoTokenizer, AutoModelForCausalLM
tokenizer = AutoTokenizer.from_pretrained("Amazon-FMR/Ergo")
model = AutoModelForCausalLM.from_pretrained("Amazon-FMR/Ergo", device_map="auto")
messages = [
    {"role": "user", "content": "Who are you?"},
]
inputs = tokenizer.apply_chat_template(
	messages,
	add_generation_prompt=True,
	tokenize=True,
	return_dict=True,
	return_tensors="pt",
).to(model.device)
outputs = model.generate(**inputs, max_new_tokens=256)
print(tokenizer.decode(outputs[0][inputs["input_ids"].shape[-1]:]))
- Inference
- HuggingChat
- Notebooks
- Google Colab
- Kaggle
- Local Apps Settings
-  vLLM  How to use Amazon-FMR/Ergo with vLLM: Install from pip and serve model# Install vLLM from pip:
pip install vllm
# Start the vLLM server:
vllm serve "Amazon-FMR/Ergo"
# Call the server using curl (OpenAI-compatible API):
curl -X POST "http://localhost:8000/v1/chat/completions" \
	-H "Content-Type: application/json" \
	--data '{
		"model": "Amazon-FMR/Ergo",
		"messages": [
			{
				"role": "user",
				"content": "What is the capital of France?"
			}
		]
	}' Use Docker docker model run hf.co/Amazon-FMR/Ergo
-  SGLang  How to use Amazon-FMR/Ergo with SGLang: Install from pip and serve model# Install SGLang from pip:
pip install sglang
# Start the SGLang server:
python3 -m sglang.launch_server \
    --model-path "Amazon-FMR/Ergo" \
    --host 0.0.0.0 \
    --port 30000
# Call the server using curl (OpenAI-compatible API):
curl -X POST "http://localhost:30000/v1/chat/completions" \
	-H "Content-Type: application/json" \
	--data '{
		"model": "Amazon-FMR/Ergo",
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
        --model-path "Amazon-FMR/Ergo" \
        --host 0.0.0.0 \
        --port 30000
# Call the server using curl (OpenAI-compatible API):
curl -X POST "http://localhost:30000/v1/chat/completions" \
	-H "Content-Type: application/json" \
	--data '{
		"model": "Amazon-FMR/Ergo",
		"messages": [
			{
				"role": "user",
				"content": "What is the capital of France?"
			}
		]
	}'
-  Docker Model Runner  How to use Amazon-FMR/Ergo with Docker Model Runner: docker model run hf.co/Amazon-FMR/Ergo
Amazon Ergo
Launch Blog | Try on Amazon Bedrock | MXFP4 | MXFP8 | BF16 | License
Amazon Ergo is a frontier open-weights model for software engineering and agentic workflows. Ergo is designed to tackle complex, long-running tasks while being fast and cost efficient. Ergo is a 1.1 trillion parameter mixture-of-experts model with 55 billion active parameters and a 1M-token context window.
Highlights
- Software engineering: 74.2% on DeepSWE, 31.5% on FrontierSWE v2, 46.2% on Terminal-Bench 4.0, and 65.4% on FMR-Bench AI SWE, our internal benchmark of real engineering tasks.
- Speed: Over 400 output tokens per second on Amazon Bedrock. Turbo mode reaches 2,200 and is available in limited preview, with pricing to be announced later.
- Safety: Evaluated for release under Amazon's Frontier Model Safety Framework. For more information, refer to the forthcoming Ergo Frontier Model Safety Report.
Get started
Amazon Bedrock. Ergo is available on Amazon Bedrock at $1 per million input tokens, $0.03 per million cached input tokens, and $3 per million output tokens, at over 400 output tokens per second. Zero data retention: Amazon does not store your prompts or outputs, and never uses them to train models. Ergo runs on the AWS Nitro System with zero operator access.
Your own hardware. SGLang and vLLM support Ergo from day one.
Recommended sampling parameters
Evaluations
Ergo compared with leading open-weights models. Higher scores are better. The metric is under each benchmark name. Bold: best open-weights score in each row. † Result from an independently run public leaderboard. Unmarked cells: our runs.
Full results and methodology are in the announcement.
Model details
Safety and Privacy
Ergo is built to work as a coding agent, and an agent that can run commands can also delete files or expose credentials. We evaluated Ergo before release in three areas: harmful content, agentic behavior, and privacy. In each area we tested both sides: that Ergo declines what it should, and that it still helps with legitimate requests.
In our tests, Ergo consistently declines requests for harmful content, including requests disguised as role-play, fiction, or claimed authority, while still answering legitimate questions on sensitive topics. In sandboxed agentic scenarios, we checked that it stops and asks before a dangerous action and simply does the work when a request is safe. Ergo is trained to be resistant to malicious instructions planted in the content it reads. We also checked that it avoids outputting private information about people. These behaviors are enabled by safety-focused scaling: data curation and processing in pretraining and safety post-training. In addition, we worked with specialized firms to evaluate Ergo under Amazon's Frontier Model Safety Framework, including on Offensive Cyberoperations, Chemical, Biological, Radiological and Nuclear (CBRN) capabilities, Loss of Control, and Harmful Manipulation. You can read more about our approach to evaluations in Ergo's AI Service Card and our upcoming Frontier Model Safety Report.
Privacy on Amazon Bedrock. On Bedrock, Ergo runs with zero data retention: Amazon does not store your prompts or outputs, and your data is never used to train models. It runs on infrastructure built on the AWS Nitro System, with zero operator access. Amazon Bedrock Guardrails add another optional layer of protection.
Self-hosted deployments. Because the weights are open, customers who fine-tune or self-host Ergo are responsible for evaluating and safeguarding their own deployments, including protecting their own runtime data, and applying appropriate runtime controls.
Bias, Risks and Limitations
- Text only: Amazon Ergo cannot read images, screenshots, or diagrams in this release.
- Fixed reasoning effort: Amazon Ergo always reasons, which helps on hard tasks but uses more output tokens on simple ones.
- First-attempt accuracy: Trails the strongest closed models, so for long-running agentic work we recommend letting the agent test and verify its own changes.
- Narrower focus: We focused this release on coding and agentic work, so expect lower relative scores on general knowledge and scientific reasoning benchmarks.
- Incorrect output: Like all language models, Amazon Ergo can produce confident but incorrect answers, including code that looks right and fails. Review its changes before you merge them, especially in production systems.
- Bias: Amazon Ergo may reflect demographic, cultural, or linguistic biases in its training data. It may also perform unevenly across programming languages, frameworks, and domains that were less represented in training. Test it with your own users and tasks before deployment.
License
Ergo's weights are available under the Amazon Ergo Open-Weights License. The license is free of charge. You can run, fine-tune, modify, and redistribute Ergo, and build it into commercial products, as long as you follow the acceptable use policy.
Regulatory Information
- Under the EU AI Act, Amazon Media EU S.à r.l. is the provider that placed the model on the market in the EU. The public summary of training content for Amazon Ergo is available here. If you are a rightsholder or authorized representative and have a complaint regarding our commitments under the Copyright Chapter of the Code of Practice for General-Purpose AI Models under the EU AI Act, you may contact us at gpai-models@amazon.com. Please be sure to include enough detail for us to investigate your complaint.
- This model card includes the information to be documented and made available to downstream providers as part of the Transparency Chapter of the Code of Practice.
- If a user is concerned that their private information has been included in an Amazon Ergo model output, the user should contact us here.
- Downloads last month
- 3,035
Model tree for Amazon-FMR/Ergo
Spaces using Amazon-FMR/Ergo 3
Collection including Amazon-FMR/Ergo
Evaluation results
- datacurve/deep-swe · Deep Swe View evaluation results    leaderboard   74.2 *
- harborframework/terminal-bench-science · Terminalbenchscience 0 1 View evaluation results    leaderboard   21.3 *
- harborframework/terminal-bench · Terminalbench 4 View evaluation results    leaderboard   46.2 *
