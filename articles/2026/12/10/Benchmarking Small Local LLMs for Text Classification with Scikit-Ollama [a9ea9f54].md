---
id: "a9ea9f54bc892110"
title: "Benchmarking Small Local LLMs for Text Classification with Scikit-Ollama"
url: "https://kdnuggets.com/benchmarking-small-local-llms-for-text-classification-with-scikit-ollama"
link: "https://kdnuggets.com/benchmarking-small-local-llms-for-text-classification-with-scikit-ollama"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-10T15:00:00Z"
published_date: "2026-12-10"
collected_at: "2026-12-11T13:04:39Z"
authors: ["Iván Palomares Carrascosa"]
language: "en"
summary: "Learn how to benchmark three small local LLMs (Llama 3.2, Qwen 2.5, and Phi-3) with Scikit-Ollama on zero-shot and few-shot text classification, comparing accuracy, latency, and common failure modes."
tags: []
orgs: ["Meta", "Alibaba"]
topics: ["models & research", "safety & ethics", "products & launches"]
content_source: "fulltext"
word_count: 1534
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/kdn-which-small-local-llm-is-best-for-text-classification-feature.webp"
discussion_url: null
score: null
comments: null
community: null
---

# Benchmarking Small Local LLMs for Text Classification with Scikit-Ollama

KDnuggets · Iván Palomares Carrascosa · 2026-12-10

Benchmarking Small Local LLMs for Text Classification with Scikit-Ollama
Learn how to benchmark three small local LLMs (Llama 3.2, Qwen 2.5, and Phi-3) with Scikit-Ollama on zero-shot and few-shot text classification, comparing accuracy, latency, and common failure modes.
Introduction
Small, local large language models (LLMs) have recently gained popularity for cost and data privacy reasons. Python libraries like Scikit-Ollama, which provide wrappers for local Ollama LLMs in tasks like text classification, are designed so that we no longer need a massive GPU or TPU to interact with such models. But are all local, open-weight models equally fast and effective? Which "small model" should we select?
This article won't provide a comprehensive, exhaustive comparison of all available models. Instead, using a tutorial style, it will give you the knowledge and practical foundation to do so yourself, guiding you through two text classification scenarios and three different models to compare. Specifically, we will use three free Ollama models alongside Scikit-Ollama to run zero-shot and few-shot text classifiers. Along the way, we will learn how to calculate and compare their accuracy and latency, and identify common failure modes.
Prerequisites
The practical tutorial assumes the models are installed and run entirely on your local machine, which ensures total data privacy and avoids API costs. To set up the local LLM engine, you'll first need to install Ollama. Make sure you download the right Ollama distribution for your operating system. Once it is installed, open it so that Ollama runs in the background. Then, open your terminal and download the following three models using the ollama pull command, which installs pre-trained LLMs locally:
# Llama 3.2 (1B) - ~800MB
ollama pull llama3.2:1b
# Qwen 2.5 (1.5B) - ~1.1GB
ollama pull qwen2.5:1.5b
# Phi-3 (Mini/3.8B) - ~2.3GB
ollama pull phi3:mini
These are the three models — with varying sizes, but all comparatively small LLMs in broad terms — that I will show you how to benchmark today.
Comparing Models on Zero-Shot Classification
Now it's time to get into our Python development environment — just make sure Ollama is still running in the background, as we will use the three downloaded LLMs shortly.
You may need to install the following libraries — feel free to omit any you already have:
pip install scikit-ollama scikit-learn pandas
Time to start writing our Python code. The scenario I will show you consists of classifying a small text dataset of tech news headlines into three classes: security, AI, or hardware. These first lines of code import the tools needed throughout the tutorial and set up the dataset:
import time
import pandas as pd
from sklearn.metrics import accuracy_score
from skollama.models.ollama.classification.zero_shot import ZeroShotOllamaClassifier
from skollama.models.ollama.classification.few_shot import FewShotOllamaClassifier
# Our test dataset
X_test = [
    "New zero-day exploit found in popular web browser",
    "Company X releases a 1-billion parameter open-weight model",
    "Next-gen silicon promises 50% better battery life",
    "Ransomware gang demands $5M from healthcare provider",
    "New local runtime environment launched for offline inference"
]
y_test = ["Security", "AI", "Hardware", "Security", "AI"]
# The tiny models we pulled via Ollama
models_to_test = ["llama3.2:1b", "qwen2.5:1.5b", "phi3:mini"]
Note that the three model names must match the ones you downloaded previously exactly. If in doubt, you can always type ollama list in your terminal to check the names of your locally available Ollama models.
First, we will analyze how these three models perform in a zero-shot classification task, i.e. classifying texts without providing any ground-truth examples, relying solely on the knowledge each model learned during training. We just need to pass the label set that defines the specific classification use case through the fit() method:
results = []
quick_models = ["llama3.2:1b", "qwen2.5:1.5b"]
print("Running Zero-Shot Benchmarks for Quick Models...\n")
for model_name in quick_models:
    print(f"Testing {model_name}...")
    clf = ZeroShotOllamaClassifier(model=model_name, categories=["Security", "AI", "Hardware"])
    start_time = time.time()
    try:
        clf.fit(None, ["Security", "AI", "Hardware"])
        predictions = clf.predict(X_test)
        latency = time.time() - start_time
        accuracy = accuracy_score(y_test, predictions)
        failure_mode = "None"
    except Exception as e:
        latency = time.time() - start_time
        accuracy = 0.0
        failure_mode = "Parsing/Formatting Error"
    results.append({
        "Model": model_name,
        "Type": "Zero-Shot",
        "Accuracy": accuracy,
        "Latency (s)": round(latency, 2),
        "Failure Mode": failure_mode
    })
The above code iterates through the models to make classification predictions, measures latency and accuracy, and stores these metrics in a list, which we later convert into a pandas DataFrame. However, did you notice something? We have only tested two of the three models so far. This is because for the largest one, phi3:mini, we will add some safety limits via the options argument to help prevent memory exhaustion on your machine. This is a common guardrail when dealing with small language models that are not so small.
# Testing Phi-3 with safety limits
print("Testing Phi-3 with safety limits...")
safe_clf = ZeroShotOllamaClassifier(
    model="phi3:mini",
    categories=["Security", "AI", "Hardware"],
    options={"num_predict": 5, "num_ctx": 2048}
)
start_time = time.time()
try:
    safe_clf.fit(None, ["Security", "AI", "Hardware"])
    predictions = safe_clf.predict(X_test)
    latency = time.time() - start_time
    accuracy = accuracy_score(y_test, predictions)
    failure_mode = "None"
except Exception as e:
    latency = time.time() - start_time
    accuracy = 0.0
    failure_mode = "Parsing/Formatting Error"
results.append({
    "Model": "phi3:mini (Safe Mode)",
    "Type": "Zero-Shot",
    "Accuracy": accuracy,
    "Latency (s)": round(latency, 2),
    "Failure Mode": failure_mode
})
df_results = pd.DataFrame(results)
print("\nZero-Shot Results:")
print(df_results)
Now we show the results:
    Model	        Type	   Accuracy  Latency (s)    Failure Mode
0	llama3.2:1b	Zero-Shot	0.8	46.360000	None
1	qwen2.5:1.5b	Zero-Shot	0.8	32.040000	None
2	phi3:mini (Safe Mode)	Zero-Shot	0.2	84.092216	Parsing/Formatting Error
In our toy scenario, Qwen 2.5 was the "sweet spot," offering the best trade-off between accuracy and latency: roughly 6.4 seconds per inference, or 32 seconds in total. This model proved significantly faster than the other two while achieving the same accuracy as Llama 3.2. Even though Llama 3.2 is architecturally the most lightweight model of the three, it tends to generate highly conversational padding tokens in its output before reaching the classification decision it was prompted for, which explains its higher latency.
Meanwhile, Phi-3 is a model that suffers from high verbosity, defaulting to long explanations rather than single-word predictions unless a prompt template is provided. While we applied safety token cutoffs to avoid memory crashes, they introduced a side issue — truncation and parsing mistakes — that hurt classification accuracy, whereas unconstrained generation showed huge latency spikes. This teaches us a key lesson: the simpler the task, the more lightweight the model should generally be; bigger is not always better.
Comparing Models on Few-Shot Classification
We repeat the same procedure for a few-shot classification task, in which, instead of relying solely on the model's knowledge, we pass a few labeled example texts for the existing categories, not just the target labels.
X_train = [
    "Malware infects thousands of IoT devices",
    "Startup builds neural network for edge devices",
    "New GPU architecture revealed"
]
y_train = ["Security", "AI", "Hardware"]
few_shot_results = []
quick_models = ["llama3.2:1b", "qwen2.5:1.5b"]
print("Running Standard Few-Shot Benchmarks...\n")
for model_name in quick_models:
    print(f"Testing {model_name}...")
    clf = FewShotOllamaClassifier(
        model=model_name,
        options={"num_predict": 10, "num_ctx": 4096}
    )
    start_time = time.time()
    try:
        clf.fit(X_train, y_train)
        predictions = clf.predict(X_test)
        latency = time.time() - start_time
        accuracy = accuracy_score(y_test, predictions)
        failure_mode = "None"
    except Exception as e:
        latency = time.time() - start_time
        accuracy = 0.0
        failure_mode = "Context Limit or Parse Error"
    few_shot_results.append({
        "Model": model_name,
        "Type": "Few-Shot",
        "Accuracy": accuracy,
        "Latency (s)": round(latency, 2),
        "Failure Mode": failure_mode
    })
Once again, we run the third model separately with added safety guardrails:
print("Running Optimized Few-Shot for Phi-3 Mini...\n")
clf_phi3 = FewShotOllamaClassifier(
    model="phi3:mini",
    options={"num_predict": 10, "num_ctx": 4096}
)
start_time = time.time()
try:
    clf_phi3.fit(X_train, y_train)
    predictions = clf_phi3.predict(X_test)
    latency = time.time() - start_time
    accuracy = accuracy_score(y_test, predictions)
    failure_mode = "None"
except Exception as e:
    latency = time.time() - start_time
    accuracy = 0.0
    failure_mode = "Context Limit or Parse Error"
few_shot_results.append({
    "Model": "phi3:mini",
    "Type": "Few-Shot",
    "Accuracy": accuracy,
    "Latency (s)": round(latency, 2),
    "Failure Mode": failure_mode
})
df_few_shot = pd.DataFrame(few_shot_results)
print("\nFinal Few-Shot Results:")
print(df_few_shot)
Results:
Model	Type	Accuracy	Latency (s)	Failure Mode
0	llama3.2:1b	Few-Shot	0.6	36.92	None
1	qwen2.5:1.5b	Few-Shot	0.6	39.25	None
2	phi3:mini	Few-Shot	0.2	109.84	None
This time, the main novelty is that Llama3.2 slightly outperformed Qwen2.5 in terms of latency, while their accuracy remained on par. This occurs because the cost of processing the training examples injected into the prompt offset the speed advantage Qwen2.5 had on short, zero-shot prompts.
While few-shot classification might be expected to be faster, since providing labeled examples relieves the model from having to think as deeply to classify, what we get in a CPU setting is a bottleneck instead: even just a few labeled training examples force the models to process more tokens per instance.
Wrapping Up: Scaling the Experiment Up
If you are planning to build a Scikit-Ollama pipeline on a standard laptop that lacks a strong, dedicated GPU, Qwen 2.5 emerges as the sweet spot for zero-shot tasks, whereas Llama 3.2 takes the lead in few-shot scenarios.
Nonetheless, as stated earlier, this tutorial is a foundational starting point for a more thorough benchmark, whether by trying more models or by using larger sets of test examples (and of training examples, in the case of few-shot classification). We kept our experimental setup concise for the sake of clarity, quick local reproducibility, and minimal computational overhead.
 
Iván Palomares Carrascosa is a leader, writer, speaker, and adviser in AI, machine learning, deep learning & LLMs. He trains and guides others in harnessing AI in the real world.
