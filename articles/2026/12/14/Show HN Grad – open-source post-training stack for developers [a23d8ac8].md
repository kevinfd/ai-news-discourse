---
id: "a23d8ac84e77d5f4"
title: "Show HN: Grad – open-source post-training stack for developers"
url: "https://github.com/gradiated/grad"
link: "https://github.com/gradiated/grad"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-14T17:25:06Z"
published_date: "2026-12-14"
collected_at: "2026-12-15T13:04:41Z"
authors: ["james_impliu"]
language: "en"
summary: "for the last six months we've been training small open-weight models on anonymized llm traces from production environments, and they've been beating astra and fable on most narrowly scoped tasks we worked with. we'd already been reviewing traces every week for the last 2 years to improve ai features that we built, but it felt odd that the models we were using in production weren't learning from…"
tags: []
orgs: ["Alibaba", "Hugging Face"]
topics: ["models & research", "chips & infrastructure", "jobs & society", "agents & coding"]
content_source: "fulltext"
word_count: 1243
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50893397"
score: 205
comments: 22
community: "Hacker News"
---

# Show HN: Grad – open-source post-training stack for developers

GitHub · james_impliu · 2026-12-14

Docs · Quickstart · Recipes · Trainers & RL · Self-hosting
grad is an open-source post-training stack for building task-specific models.
A small model (100M-27B parameters) trained on the right context outperforms Astra / Fable for a tiny fraction of the cost and latency, often being 100-1000x cheaper. This allows you to use them in production for use cases a frontier model would be prohibitively expensive or slow for - like model-routing, safety classifiers, decision models or embeddings.
grad makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and recipes you can apply to your production data to turn them into useful models.
You can run it locally (grad local up), self-host on Kubernetes, or use Gradiated. You keep your data and own your models, you can serve them yourself or let us serve them for you.
Beta: grad is in active development and currently in beta. APIs, CLI flags, and recipes may change between releases. If you hit a bug or have feedback, please open an issue.
This quickstart trains a small model with grad. Prefer to run locally? See local development - or self-hosting for setting up in your Kubernetes cluster.
brew install gradiated/tap/gradgrad login
Use grad login --device over SSH or in containers.
grad datasets import hf gradiated/yoda --split train
Let's pull in some Yoda conversations to train on. Much to learn, your model has. You can pull your own data in from integrations like Langfuse, Braintrust or PostHog.
grad train --plan \
  --dataset yoda --name yoda --recipe sft \
  --model qwen/qwen3.5-0.8b --batch-size 8 --epochs 2 --thinking off
This training run will use the SFT recipe, we'll train a 0.8B parameter Qwen 3.5 model to talk like Yoda.
The --plan flag gives you the configuration for the run (learning rate, training data size, estimated cost etc.). This run would cost about $0.02, covered from your free credits.
Run the training job in your terminal, and watch the loss go down:
grad train \
  --dataset yoda --name yoda --recipe sft \
  --model qwen/qwen3.5-0.8b --batch-size 8 --epochs 2 --thinking off \
  --max-cost-usd 1 --wait
Deploy the model:
grad deploy yoda@latest
or download the LoRA adapter weights to serve on your own GPUs using vLLM or SGLang:
grad artifacts download yoda@latest --output ./yoda
vllm serve Qwen/Qwen3.5-0.8B --enable-lora --lora-modules yoda=./yoda
Use an SDK to automate training in CI or run it in a background job:
SDK examples (Python, TypeScript, Go, Rust)
import os
from grad import Grad
from grad.recipes import SFTRecipe
client = Grad(api_key=os.environ["GRADIATED_API_KEY"])
dataset = client.datasets.from_hf(
    "gradiated/yoda",
    split="train",
)
recipe = SFTRecipe(model="qwen/qwen3.5-0.8b", batch_size=8, epochs=2, thinking="off")
print(client.runs.plan(dataset=dataset, name="yoda", recipe=recipe))
run = client.runs.create(dataset=dataset, name="yoda", recipe=recipe, max_cost_usd=0.05).wait()
run.download("./yoda", format="files")import { Grad, recipes } from "@gradiated/grad";
const grad = new Grad({ apiKey: process.env.GRADIATED_API_KEY });
const dataset = await grad.datasets.fromHf("gradiated/yoda", {
  split: "train",
});
const params = {
  dataset,
  name: "yoda",
  recipe: recipes.sft({ model: "qwen/qwen3.5-0.8b", batchSize: 8, epochs: 2, thinking: "off" }),
  maxCostUsd: 0.05,
};
console.log(await grad.runs.plan(params));
const run = await grad.runs.create(params).wait();
await run.download("./yoda", { extract: true });client := grad.NewClient(grad.WithAPIKey(os.Getenv("GRADIATED_API_KEY")))
dataset, _ := client.Datasets.FromHF(ctx, "gradiated/yoda", grad.HFOptions{
	Split: "train",
})
params := grad.RunParams{
	Dataset:    dataset,
	Name:       "yoda",
	Recipe:     grad.SFTRecipe{Common: grad.Common{Model: "qwen/qwen3.5-0.8b", BatchSize: 8, Epochs: 2}},
	MaxCostUSD: 0.05,
}
plan, _ := client.Runs.Plan(ctx, params)
fmt.Println(plan)
run, _ := client.Runs.Create(ctx, params).Wait(ctx)
_, _ = run.Download(ctx, "./yoda", grad.Extract())use grad::{Client, CreateOptions, DownloadOptions, PlanRunRequest, RecipeKind, RecipeSpec, WaitOptions};
let client = Client::builder().api_key(std::env::var("GRADIATED_API_KEY")?).build()?;
let recipe = RecipeSpec::new(RecipeKind::Sft).model("qwen/qwen3.5-0.8b");
let req = PlanRunRequest::new("yoda", "yoda", recipe).max_cost_usd(0.05);
println!("~${:.2}", client.runs().plan(&req).await?.estimated_cost_usd);
let run = client.runs().create(&req, &CreateOptions::default()).await?;
client.runs().wait(&run.id, &WaitOptions::default()).await?;
client.artifacts().download("yoda@latest", &DownloadOptions::extract("./yoda")).await?;
Recipes allow you to use pre-defined training setups for common use cases, like training a router, decision model or running RL.
We sweat over the defaults of these recipes a lot, and make sure they are sensible across different datasets, but everything is configurable by you or an agent.
You can import data from .jsonl/.parquet, Hugging Face, or live trace sources (Langfuse, LangSmith, Braintrust, PostHog).
When a managed recipe isn't flexible enough, you can drive a custom training loop with the Trainer API.
This splits the work into two: the training loop, data loading and any environment code run on your laptop or compute, and weight updates run on a cloud GPU - so you can do training runs without needing to manage your own training infrastructure.
Here is a simple training loop with the Python SDK:
import os
from grad import Grad, losses, optim
client = Grad(api_key=os.environ["GRADIATED_API_KEY"])
with client.trainers.create(model="qwen/qwen3.5-0.8b", max_cost_usd=20) as trainer:
    fb = trainer.forward_backward(batch, loss=losses.CrossEntropy())
    trainer.optim_step(optim.AdamW(lr="auto"))
    print(fb.result().loss)
    artifact = trainer.export("my-lora").result().artifact
All the SDKs support this, so you can run training loops in your own backend or in CI in the language you use.
We've implemented popular training methods for you using the Trainer API:
- GRPO: Generate several answers to the same question and reinforce the ones that score above the group average.
- DAPO: Trains on questions with mixed outcomes and gives promising rare tokens more room to gain probability.
- Dr. GRPO: Keeps long mistakes from getting a lighter penalty per token.
- GKD: The student writes its own answer and learns what the teacher would predict next at each step.
- SDFT: Helps a model learn to answer on its own by using a version of itself that sees a worked example as its teacher.
See more in the paper library.
Self-hosted grad keeps all prompts, traces, checkpoints, and weights inside your own infrastructure.
We try to keep the external infrastructure dependencies to a minimum to keep things simple - the grad stack depends on Postgres, S3 and Redis.
Read through the self-hosting guide to get grad set up in your Kubernetes cluster. We want to make this as easy as possible to do, so if you run into any problems please file an issue in the repo.
grad local up                    # start the stack in mprocs (one pane per service)
grad local up -d                 # start core services in the background (for CI, scripts or agents)
export GRADIATED_PROFILE=local   # only needed if you already have a Cloud profile
grad doctor                      # verify the local stack and auth
Core services (API, CPU trainer, eval worker, Postgres, S3, Valkey) start automatically, with optional panes for extra services. If no default profile exists yet, grad local up sets local as your default profile automatically.
Every local stack includes tiny CPU test models (test/tiny-qwen3, test/tiny-bert) and a Web UI and Playground (grad ui). To run the quickstart locally without a GPU, run grad local up instead of grad login, pass --model test/tiny-qwen3 to grad train, and download the adapter with grad artifacts download (larger models also run on CPU when no GPU is available, but will be slow).
The CLI is designed to be agent friendly, all commands support --json for scripts and running --help on any command will explain how to use it. The docs are also built in at grad docs list.
If you're a fan, the number one way you contribute is to give us feedback! What was good, what was bad, what was missing, and what was broken. See community section below.
Else PRs (and issues) are welcome - see CONTRIBUTING.md for local setup, codegen, and test commands.
Release history is in CHANGELOG.md.
PRs and issues are welcome - just raise one on the repo. If you want to ship a huge PR then it may be worth you talking to us first.
Community discord - to chat to us informally, give us feedback, feature requests or just to meet others using the platform
MIT. See LICENSE.
