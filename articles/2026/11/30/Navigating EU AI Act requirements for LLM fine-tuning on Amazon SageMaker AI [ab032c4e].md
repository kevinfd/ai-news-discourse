---
id: "ab032c4e503745fa"
title: "Navigating EU AI Act requirements for LLM fine-tuning on Amazon SageMaker AI"
url: "https://aws.amazon.com/blogs/machine-learning/navigating-eu-ai-act-requirements-for-llm-fine-tuning-on-amazon-sagemaker-ai"
link: "https://aws.amazon.com/blogs/machine-learning/navigating-eu-ai-act-requirements-for-llm-fine-tuning-on-amazon-sagemaker-ai"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-11-30T18:55:54Z"
published_date: "2026-11-30"
collected_at: "2026-12-01T13:06:57Z"
authors: ["Shukhrat Khodjaev"]
language: "en"
summary: "November 2026: This post was reviewed and updated for accuracy. \n Under the EU AI Act, organizations that fine-tune large language models (LLMs) can in some cases become providers of the modified model, with obligations of their own. The European Commission’s guidelines use training compute, measured in floating-point operations (FLOPs), as an indicative criterion for when this happens. As…"
tags: ["Advanced (300)", "Amazon SageMaker", "Amazon SageMaker AI", "Europe", "Generative AI*", "Industries", "Responsible AI", "Technical How-to", "Fine Tuning", "Generative AI", "MLOps"]
orgs: ["EU", "Amazon", "Meta"]
topics: ["models & research", "chips & infrastructure", "policy & regulation", "jobs & society"]
content_source: "fulltext"
word_count: 2699
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Navigating EU AI Act requirements for LLM fine-tuning on Amazon SageMaker AI

AWS Machine Learning Blog · Shukhrat Khodjaev · 2026-11-30

Artificial Intelligence
Navigating EU AI Act requirements for LLM fine-tuning on Amazon SageMaker AI
November 2026: This post was reviewed and updated for accuracy.
Under the EU AI Act, organizations that fine-tune large language models (LLMs) can in some cases become providers of the modified model, with obligations of their own. The European Commission’s guidelines use training compute, measured in floating-point operations (FLOPs), as an indicative criterion for when this happens. As customers increasingly fine-tune LLMs for domain-specific use cases, we hear a common question: how do I know if my training job triggers new regulatory obligations?
Amazon SageMaker AI provides a managed machine learning (ML) service for building, training, and deploying models. This solution uses Amazon SageMaker Training jobs to run fine-tuning workloads on fully managed infrastructure. SageMaker Training jobs handle resource provisioning, scaling, and cluster management, with built-in support for distributed training, integration with AWS CloudTrail and Amazon CloudWatch for governance, and automatic decommissioning of compute resources after training completes. The Fine-Tuning FLOPs Meter extends these capabilities with purpose-built compliance tracking that integrates into your existing SageMaker AI pipelines.
In this post, we show you how to set up FLOPs tracking during LLM fine-tuning using the open source Fine-Tuning FLOPs Meter toolkit on Amazon SageMaker AI. You learn how to measure the training compute of a fine-tuning job with a single configuration flag, compare it with the thresholds in the Commission’s guidelines, and keep a JSON record of the results.
EU AI Act and FLOPs tracking requirements
The EU AI Act obligations for providers of general-purpose artificial intelligence (GPAI) models have applied since August 2, 2025. The European Commission can enforce them, including through fines, from August 2, 2026. Providers of models placed on the market before August 2, 2025 have until August 2, 2027 to comply. If you’re fine-tuning an LLM, consider whether your modifications could change your role from a downstream user (an organization that uses an existing model without substantial modification) to a GPAI model provider (an organization legally responsible for a model’s compliance). The Act itself doesn’t specify when this happens, but the European Commission’s guidelines on the scope of GPAI obligations, published in July 2025, give indicative criteria.
According to the guidelines, a modifier becomes the provider only if the modification significantly changes the model’s generality, capabilities, or systemic risk. As an indicative criterion, the guidelines use the compute spent on the modification: more than one-third of the compute used to train the original model, often called the one-third rule. The guidelines aren’t legally binding, but the Commission states that it will base its enforcement on them. The thresholds in this post come from these guidelines, not from the Act itself. The Commission has also assessed the voluntary General-Purpose AI Code of Practice, published in July 2025, as an adequate way for providers to demonstrate compliance. Most organizations use scenario 2 in the following table because model providers rarely publish exact training FLOPs. Unless you have documented pretraining compute from your model provider, the guidelines give a default threshold of 3.3×10²² FLOPs. The Commission’s guidelines describe three scenarios and thresholds:
The Fine-Tuning FLOPs Meter automatically determines which scenario applies based on whether you provide the PRETRAIN_FLOPS environment variable. To help you quickly determine which threshold path applies, use the following decision flow:
Step 1: Do you know your base model’s pretraining FLOPs?
- No: Proceed directly to the Default Threshold of 3.3×10²² FLOPs.
- Yes: Move to the next evaluation step.
Step 2: Evaluate pretraining compute scale
If you know your pretraining compute, compare it against the following orders of magnitude:
- Is pretraining compute ≥ 10²⁵ FLOPs? 
  - Yes: You fall under the Systemic Risk Threshold. Use a threshold of 3.3×10²⁴ FLOPs.
  - No: Move to the next question.
- Is pretraining compute ≥ 10²³ FLOPs? 
  - Yes: Use a Relative Threshold of 30% of actual pretraining compute.
  - No: Proceed to the Default Threshold of 3.3×10²² FLOPs.
For example, fine-tuning Llama-3-70B (pretrained with an estimated minimum of 1.5×10²⁴ FLOPs) sets the threshold at 4.5×10²³ FLOPs. Under the Commission’s guidelines, exceeding this threshold is an indication that you may become the provider of the modified model. For what to consider in that case, see What if you exceed the threshold? later in this post.
The AI Act sets fines in two places. Article 99 sets tiered maximum fines for operators of AI systems. Each tier is the higher of a fixed amount and a share of worldwide annual turnover: up to €35 million or 7% for prohibited AI practices, up to €15 million or 3% for most other obligations, and up to €7.5 million or 1% for supplying incorrect, incomplete, or misleading information to notified bodies or national authorities. Lower caps apply to small and medium-sized enterprises (SMEs) and small mid-cap enterprises. Fines for providers of GPAI models are set separately in Article 101: the European Commission can impose fines of up to €15 million or 3% of worldwide annual turnover, whichever is higher, from August 2, 2026.
The challenge of manual FLOPs tracking
These thresholds present three compliance challenges:
- FLOPs formulas are complex and differ depending on whether you’re doing full fine-tuning or using parameter-efficient methods (training approaches like Low-Rank Adaptation (LoRA) that update only a small subset of model parameters).
- The applicable threshold is hard to determine because pretraining compute figures are rarely published.
- Maintaining an audit trail (a permanent record of compliance metrics for regulatory review) across multiple training jobs adds operational overhead.
Incorrect calculations can lead to the wrong conclusion about whether your job exceeds the threshold. The Fine-Tuning FLOPs Meter automates the tracking process, addressing these challenges.
Solution overview
The Fine-Tuning FLOPs Meter is an open source toolkit, available in the Amazon SageMaker Generative AI recipes repository, that integrates into Hugging Face training workflows on Amazon SageMaker AI. It tracks computational resources across the entire fine-tuning lifecycle. The following diagram illustrates the compliance workflow.
The toolkit covers three stages of the fine-tuning lifecycle, with runtime tracking as the core capability.
First stage: an optional pre-training estimation utility that you can run to compare expected FLOPs across training methods (LoRA, Spectrum, Full) before you launch a job.
Second stage: runtime tracking, the main feature, uses a Hugging Face TrainerCallback to calculate FLOPs in real time during training using both architecture-based analytics and hardware-based GPU monitoring through NVIDIA Management Library (NVML).
Third stage: a post-training audit trail automatically stores complete compliance metrics in JSON format. You can persist results to Amazon Simple Storage Service (Amazon S3) or Amazon DynamoDB.
You can opt in with a single configuration line (compute_flops: true). The FLOPs Meter includes parameter-efficient awareness using an enhanced formula to accurately estimate for full, LoRA, and Spectrum fine-tuning approaches. It writes the compute metrics to a JSON file, and it performs automated threshold comparison that helps determine the applicable threshold and flags whether your fine-tuning job exceeds it.
Technical implementation
The following subsections cover how FLOPs are calculated and how the tracking integrates with your training workflow on Amazon SageMaker AI.
Prerequisites
You must complete the following prerequisites before you can run the FLOPs Meter walkthrough:
- Make the following quota increase request for SageMaker AI. For this use case, you need a minimum of 1 ml.g5.4xlarge instance (with 1 x NVIDIA A10G GPU). On the Service Quotas console, request the SageMaker AI quota G5 instances (ml.g5.4xlarge) for training job usage: 1.
- Create an AWS Identity and Access Management (IAM) [role](https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-roles.html#:~:text=the%20following%20procedures.-%5B%E2%80%A6%5Dxecution%20role,-Use%20the%20following%20() with managed policies AmazonSageMakerFullAccess and AmazonS3FullAccess to give required access to SageMaker AI to run the examples.
- Assign the following policy as a trust relationship to your IAM role:
- (Optional) Create an Amazon SageMaker Studio domain (refer to Use quick setup for Amazon SageMaker AI) to access Jupyter notebooks with the preceding role. You can also use JupyterLab in your local setup.
These permissions grant broad access and are not recommended for use in production environments. For guidance on defining more fine-grained permissions, refer to the SageMaker AI Developer Guide.
FLOPs calculation formulas
For compliance reporting, use the analytical method (Flops_architecture) as your primary metric. The toolkit also calculates a hardware-based upper bound for conservative reporting. Both methods run automatically. The following sections describe the implementation details.
The Commission’s guidelines (Section A.2.1) describe two approaches for estimating training compute:
- Architecture-based approach (analytical):
The Commission’s guidelines give the following approximation for dense transformers:
C ≈ 6 × P × D
Where P is the number of parameters and D is the number of training tokens. This assumes full fine-tuning, where all parameters are trainable.
An enhanced formula accounts for parameter-efficient methods:
F_ft = (4 × N_total + 2 × N_trainable) × tokens_processed
Here’s the breakdown:
- 4 × N_total — forward pass (2×) plus backward pass gradient computation through each layer (2×), including frozen ones.
- 2 × N_trainable — gradient computation with respect to trainable weights only.
For full fine-tuning where N_total = N_trainable, this reduces to 6 × N × D, which is equivalent to the formula in the guidelines. For LoRA or Spectrum, it provides a more accurate (and lower) estimate, reflecting that fewer parameters receive gradient updates.
- Hardware-based approach (upper bound):
This approach uses the following formula:
C = N_gpus × L × H × U
Where N_gpus is the number of GPUs, L is training duration in seconds, H is peak theoretical performance (FLOPs), and U is utilization. The FLOPs Meter uses U = 1.0 (100% utilization) to produce a conservative upper bound through NVML GPU monitoring.
Threshold logic
The toolkit implements the threshold logic from the Commission’s guidelines in determine_compliance_threshold():
Integration with SageMaker Training jobs
The FLOPs Meter works as a Hugging Face TrainerCallback. To activate tracking, add a single line in the recipe YAML:
At training launch, the training script (sft.py) checks this flag and, if activated, initializes the FlopsMeterCallback with model parameter counts and an optional PRETRAIN_FLOPS environment variable. A custom TokenCountingSFTTrainer replaces the standard SFTTrainer to count non-padding tokens at each training step.
At training completion, the callback computes both analytical and hardware FLOPs, determines the applicable threshold, and writes a flops_meter.json file to /opt/ml/output/. The pipeline’s ProcessTrainingOutputs step then uploads the results to Amazon S3 and persists them to Amazon DynamoDB for audit trail purposes.
Walkthrough
The following walkthrough uses meta-llama/Llama-3.2-3B-Instruct (3.21 billion parameters). Because Meta has not published exact pretraining FLOPs for this model, the walkthrough doesn’t set PRETRAIN_FLOPS, and the tool uses the default threshold from the Commission’s guidelines: 3.3×10²² FLOPs.
Pre-training estimation (optional)
A standalone estimation utility (estimate_flops.py) compares expected FLOPs across training methods (LoRA, Spectrum, and full fine-tuning) before you launch a job. This is useful for planning: it shows in advance whether a planned job’s compute would exceed the threshold from the Commission’s guidelines. The estimation utility is separate from the core runtime tracking and you can run it independently in a notebook.
Runtime tracking
During training, the FlopsMeterCallback tracks FLOPs in real time. This is where the actual compliance measurement happens. When training begins (on_train_begin), the callback captures model parameter counts (N_total, N_trainable), starts an NVML GPU monitoring thread, and records the start timestamp. As training progresses, the callback counts non-padding tokens per batch at each substep (on_substep_end) and aggregates them across GPUs in distributed training. When training completes (on_train_end), the callback computes architecture-based FLOPs from the accumulated token count. It then stops NVML monitoring to calculate the hardware upper bound, determines the applicable threshold, and writes the complete metrics to flops_meter.json.
A recipe configuration for Llama-3.2-3B with LoRA and FLOPs tracking activated:
In your Amazon SageMaker AI notebook or Python script, use the ModelTrainer class from the SageMaker Python SDK v3 to launch the training job as a SageMaker Training job:
Because pretraining FLOPs are not known for this model, the PRETRAIN_FLOPS environment variable is omitted. The default threshold is applied automatically.
Compliance documentation
At training completion, the callback generates a flops_meter.json file containing the training compute metrics:
Use Flops_architecture as your primary compliance metric. It accurately reflects your actual training configuration. Flops_hardware provides a conservative upper bound and can serve as a safety margin for extra-cautious reporting.
Other key fields include threshold_type, which indicates which threshold rule was applied (default_3.3e22 since pretraining FLOPs are unknown), exceeds_30pct as a boolean flag that shows whether the job’s compute exceeds the threshold, and Flops_original, which is null when pretraining FLOPs are not provided.
The pipeline automatically uploads this file to Amazon S3 and stores it in Amazon DynamoDB, creating a persistent audit trail across training runs.
What if you exceed the threshold?
If exceeds_30pct is true, your job’s compute is above the threshold that the Commission’s guidelines use as an indicative criterion. This alone doesn’t determine whether you become the provider of a GPAI model. The guidelines state that a case-by-case assessment is always necessary. Considerations for that assessment may include the obligations for GPAI model providers in Article 53(1) of the AI Act (technical documentation, information for downstream providers, a copyright policy, and a public summary of training content), and the additional obligations for GPAI models with systemic risk. We recommend consulting legal counsel familiar with EU AI regulation.
Scaling to production workloads
This example used a small dataset for demonstration purposes (2,150 tokens). In production, you typically process millions of tokens. For example, fine-tuning Llama-3.2-3B on 1 million tokens with LoRA results in approximately 6.7×10¹⁸ FLOPs, still well below the 3.3×10²² threshold. However, full fine-tuning on the same dataset consumes approximately 1.9×10¹⁹ FLOPs, bringing you closer to the threshold.
For most LoRA fine-tuning jobs on models under 10B parameters, you remain well below the threshold even with millions of training tokens.
Getting started
The FLOPs Meter is available as part of the Amazon SageMaker Generative AI recipes repository.
What you need
Before you begin, make sure you have:
- An AWS account with Amazon SageMaker AI access.
- AWS Command Line Interface (AWS CLI) configured with appropriate credentials.
- Python 3.11 or later installed.
- Familiarity with Hugging Face Transformers and PyTorch.
Enable FLOPs tracking
To start FLOPs tracking:
- Clone the repository:
- Open your recipe configuration file (for example, hf_recipes/meta-llama/Llama-3.2-3B-Instruct--vanilla-peft-qlora.yaml) and add the following line:
- (Optional) If you know the pretraining FLOPs for your base model, set the environment variable:
- Launch your training job on Amazon SageMaker AI: 
  - Open your SageMaker AI notebook or Python script.
  - Configure the PyTorch Estimator (see the code example in the Walkthrough section).
  - Run estimator.fit() to start the training job.
- After training completes, review the generated flops_meter.json file in your Amazon S3 output location. You should see a JSON file containing FLOPs metrics and the threshold comparison.
For a deeper look at the implementation, see the source code for flops_meter.py.
Clean up
To avoid ongoing charges, delete the resources you created:
- Stop running SageMaker AI training jobs: 
  - Open the Amazon SageMaker AI console.
  - Navigate to Training and go to Training jobs.
  - Select Running Jobs and choose Stop.
- Delete Amazon S3 outputs: 
  - Open the Amazon S3 console.
  - Navigate to your training output bucket.
  - Select the flops_meter.json files and choose Delete.
  - Or delete the entire bucket if you created it specifically for this walkthrough.
- Delete the Amazon DynamoDB table if you created one specifically for this walkthrough: 
  - Open the Amazon DynamoDB console.
  - Select the table and choose Delete.
- Remove SageMaker AI endpoints if you deployed your fine-tuned model.
Conclusion
In this post, we showed you how to implement FLOPs tracking during LLM fine-tuning on Amazon SageMaker AI. You learned how the Fine-Tuning FLOPs Meter calculates computational resources using both analytical and hardware-based methods, how it applies the one-third rule from the Commission’s guidelines to compare your job’s compute with the applicable threshold, and how to record the results in a JSON file with a single configuration flag.
With this tooling, you can focus on building models while maintaining full transparency into your computational footprint.
To get started, clone the repository and run the pre-training estimation tool with your planned model and dataset. For more information about building compliance-aligned AI systems on AWS, see the Amazon SageMaker AI documentation.
