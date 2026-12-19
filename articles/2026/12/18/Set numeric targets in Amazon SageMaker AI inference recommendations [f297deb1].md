---
id: "f297deb1ca68aec8"
title: "Set numeric targets in Amazon SageMaker AI inference recommendations"
url: "https://aws.amazon.com/blogs/machine-learning/set-numeric-targets-in-amazon-sagemaker-ai-inference-recommendations"
link: "https://aws.amazon.com/blogs/machine-learning/set-numeric-targets-in-amazon-sagemaker-ai-inference-recommendations"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-18T18:44:55Z"
published_date: "2026-12-18"
collected_at: "2026-12-19T13:03:05Z"
authors: ["Mona Mona"]
language: "en"
summary: "Production generative AI workloads usually have a specific requirement: a latency limit for 90 percent of responses, a minimum throughput at peak, or a cost ceiling per million tokens. Amazon SageMaker AI inference recommendations already benchmarks candidate configurations on real GPU instances and returns deployment-ready recommendations with measured performance. Until now, though, it could…"
tags: ["Advanced (300)", "Amazon SageMaker AI", "Announcements"]
orgs: ["Amazon"]
topics: ["models & research", "jobs & society", "chips & infrastructure", "business & funding"]
content_source: "fulltext"
word_count: 2434
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Set numeric targets in Amazon SageMaker AI inference recommendations

AWS Machine Learning Blog · Mona Mona · 2026-12-18

Artificial Intelligence
Set numeric targets in Amazon SageMaker AI inference recommendations
Production generative AI workloads usually have a specific requirement: a latency limit for 90 percent of responses, a minimum throughput at peak, or a cost ceiling per million tokens. Amazon SageMaker AI inference recommendations already benchmarks candidate configurations on real GPU instances and returns deployment-ready recommendations with measured performance. Until now, though, it could only optimize toward a direction: lowest cost, lowest latency, or highest throughput. It couldn’t tell you which configuration meets your requirement at the lowest cost.
Today, we’re announcing numeric performance targets for SageMaker AI inference recommendations. Instead of a direction, you state the number your application needs: a latency, throughput, or cost target, such as a 90th-percentile (p90) latency of at most 8,500 milliseconds. For each configuration, SageMaker AI reports the measured value, whether the target was MET or NOT_MET, and an estimated cost. Configurations that meet your target are ranked by cost. If none does, you see the closest options and how far each fell short.
Figure 1 shows the difference for a model of about 120 billion parameters serving 48 concurrent requests, with a service level objective (SLO) of 8.5 seconds at p90. Optimizing for lowest cost returns an option that misses the SLO. Optimizing for lowest latency returns the fastest option, at about four times the price of the option you need. A numeric target returns the cheapest option that meets the SLO.
In this post, we show how to translate an SLO into a numeric target. We then walk through a recommendation job with the AWS SDK for Python (Boto3), including what to do when nothing meets your target.
Solution overview
A recommendation job with a numeric target takes your model, a workload configuration that describes your traffic and the load to carry, one target, and up to three instance types. It returns ranked recommendations, each marked MET or NOT_MET against your target. Figure 2 shows the flow.
- You state the goal – In the job’s PerformanceTarget, you add one constraint with a Metric, a Target value, and, for latency, a Stat (p50 or p90). In the workload configuration, you state the load as concurrency and describe your prompt and output lengths. You also name up to three instance types.
- The job builds candidates – A configuration is an instance type plus a tensor-parallel layout, which is how many GPUs one model copy uses. The job works out which configurations fit your model on each instance type, within a GPU budget that you set. When OptimizeModel is true, the job can also optimize a configuration before it benchmarks it, as described later in this post.
- The job benchmarks them – It runs your traffic shape against real endpoints at several loads for each model copy, and checks that enough requests completed for the percentile you asked for.
- The job judges each measurement – Latency targets are judged on one model copy. Throughput and cost targets are judged on the whole deployment, projected from one measured copy times the number of copies. A measurement with more than 1 percent failed requests doesn’t count as MET.
- The job ranks the results – Every recommendation that meets your target comes first, ranked by increasing cost. If none meets it, the closest configuration that carries your load comes first, and, when the job can tell, what limited the result.
Unlike a custom benchmark script, the job automatically handles the details that often skew results. It creates and removes the benchmark endpoints, checks that enough requests completed, sizes the deployment to your load, and prices every option from the AWS Price List.
Most SLOs map to one of four targets (Figure 3): a latency budget for the first token or for the whole response, a throughput floor, or a cost budget.
Prerequisites
To follow the walkthrough, you need the following prerequisites:
- An AWS account with access to SageMaker AI in a supported AWS Region.
- An AWS Identity and Access Management (IAM) execution role with read access to your model in Amazon Simple Storage Service (Amazon S3) and write access to the output location.
- IAM permissions for AI workload configurations and AI recommendation jobs, as listed in Actions, resources, and condition keys for Amazon SageMaker, and iam:PassRole for the execution role.
- Your model artifacts in Amazon S3.
- The AWS SDK for Python (Boto3) or the AWS Command Line Interface (AWS CLI).
- Quota for endpoint usage on the instance types you want to compare, and for training job usage if you use a latency target with OptimizeModel set to true. Many GPU instance types, including ml.g7e.12xlarge, default to 0 (see Amazon SageMaker AI endpoints and quotas). To raise a quota, see Requesting a quota increase.
Benchmarks run on real instances and incur standard SageMaker AI charges, with no additional charge for numeric targets. Each latency job in this post ran for about 62 minutes on a single ml.g7e.12xlarge, about $11 at On-Demand prices.
Define the workload and targets
The running example. Serve a mixture-of-experts (MoE) model with about 120 billion parameters in 8-bit floating point (FP8, about 120 GB). The model serves chat traffic of about 512 input tokens and 256 output tokens for each request. The p90 end-to-end latency must stay at or under 8.5 seconds while the deployment carries 48 requests at once. You want to deploy on ml.g7e.12xlarge, which has 2 GPUs, and you start with a budget of 2 GPUs.
Describe your traffic and the load to carry
A workload configuration says what a request looks like and how much load the deployment must handle. Setting concurrency to 48 tells the job to size every recommendation that meets your target to carry 48 requests at once. Setting concurrency_min to 16 also measures lower loads for each model copy, so that 1, 2, or 3 copies could share the load (Figure 4). For a p90 target, set request_count, the number of requests sent at each load level, to at least 100 and at least 5 times your concurrency. aiperf is the open source benchmark client that the job runs.
Translate your SLO into a target
Pick the one number you care most about and the value it must not cross. Every configuration that meets it is then ranked by cost.
- Choose the latency metric. Use ttft-ms when users watch tokens stream and the wait for the first token matters most. Use request-latency-ms when the whole response matters, such as for an agent step or an API call. This target depends on output length, so set the output length to what you see in production (Figure 5).
- Choose the percentile. p90 protects most users from slow responses. p50 describes the typical request. Targets take p50 or p90. Figure 6 shows what a p90 target checks.
- State the load. The load isn’t a target: set it as concurrency in the workload configuration. Without it (and without a concurrency_min above 1), the job measures several loads and ranks by cost per million output tokens. With it, every recommendation that meets your target is sized to carry that load and ranked by price per hour.
- Use one target for each job. Run a second job for a second goal.
Choose candidate instance types
Name up to three instance types, each once. To cap the GPUs that a deployment can use, set ComputeSpec.ResourceLimits.AcceleratorLimits. The budget applies to each instance type across the whole deployment (its instances and model copies), not to each model copy (Figure 7).
Create the job
The target is one constraint. ResourceLimits caps the GPUs a deployment on each instance type can use. OptimizeModel (true by default) is set to false here, which measures every layout that fits, as explained in the next section.
The following AWS CLI command sends the same request and reads the compute specification from a file:
Let the job optimize
With OptimizeModel set to true, the job tries to make your model faster on each instance type before it measures it. For a latency target on an MoE model, it tunes the GPU kernels that the model’s expert layers run on, for one layout per instance type. For a throughput target, it can instead train a small draft model (EAGLE) for speculative decoding, where the Region and the model’s architecture support it.
If your model has its own multi-token prediction (MTP) head, the job uses it for speculative decoding whether OptimizeModel is true or false (Figure 8). Tuning doesn’t change the price per hour, so a tuned layout that gets faster can meet your target with fewer copies (Figure 9). The recommendation’s optimization details say what was applied to each option.
Kernel tuning runs in your account as a SageMaker optimization job. It’s billed like other jobs, needs training job quota, and adds minutes to a few hours, depending on the GPU. Setting OptimizeModel to false, as in this walkthrough, measures every layout that fits without tuning, which can find a lower-cost layout that tuning would skip. The walkthrough’s model has an MTP head, so its measurements already include speculative decoding.
Monitor the job
Runtime depends on the model size, the number of instance types and configurations, the loads measured, and the capacity available. Figure 10, after the code, shows where the time goes. Poll DescribeAIRecommendationJob until it ends:
Review recommendations
Important: A job status of Completed doesn’t mean that your target was met. A recommendation meets your goal only when every entry in its TargetEvaluations is MET.
With a budget of 2 GPUs, the job returns two recommendations, and neither meets every target evaluation:
A 2-GPU budget allows exactly 1 model copy, and 1 copy can’t carry 48 requests fast enough. The second row shows that 1 copy does meet the latency at 16 requests, so 3 copies could carry the 48. The job says so in the recommendation’s RecommendationDescription: “ml.g7e.12xlarge needs at least 6 accelerator devices to carry the stated concurrency; MaxAcceleratorDevices is 2.” The job doesn’t exceed your budget to meet the target. Figure 11 shows the job’s results.
Change one thing
Raise the budget to the 6 GPUs the job asked for, and keep everything else the same:
This time, the first recommendation meets every target evaluation. Each model copy measured a p90 of 7,161 ms at its share of 16 requests. As a result, 3 ml.g7e.12xlarge instances, each with 1 copy on 2 GPUs, are sized to carry all 48 requests for $31.07 per hour. The second recommendation is the same layout on the other serving image, also MET. At the same price, the newer serving image is listed first. Figure 12 shows the results.
Figure 13 shows why the job asked for 6 GPUs. It measured each copy at 16, 32, and 48 requests, and only 16 meets the target, so carrying 48 takes 3 copies.
The latency holds in production only if requests are spread evenly across the three copies. That’s why each recommendation reports the routing to use in DeploymentConfiguration.RoutingConfig, with RoutingStrategy set to LEAST_OUTSTANDING_REQUESTS.
What each recommendation reports
The following table describes the main fields in each recommendation.
When nothing meets the target
The list starts with the closest configuration that can carry your load, then the others. You can relax the target to a value the closest configuration reaches, add or change an instance type, raise a GPU budget, or measure lower loads for each model copy. When a latency target was already missed at the lowest load measured, the description of the job’s model package (DescribeModelPackage) names the setting to lower.
In the API response, a nothing-met result looks like the following example. It’s the 2-GPU job from the walkthrough, trimmed and renamed as in Figure 11. Most fields are left out, including the serving image, where the two recommendations differ.
Results come from your stated traffic shape on benchmark endpoints. Your production latency matches them when your real traffic matches that shape and you deploy with the reported routing. EstimatedCost uses public On-Demand list prices: it’s an estimate, not a bill.
Throughput and cost targets
The same pattern works for a throughput floor or a cost ceiling. For both, we used a small model (Qwen3-0.6B) and a workload configuration of 128 input and 64 output tokens, concurrency 8, and request_count 200, with OptimizeModel set to false.
- At least 20 requests per second: {"Constraints": [{"Metric": "requests-per-second", "Target": 20}]}. On a single ml.g6e.xlarge, the first recommendation measured 36.77 requests per second, MET, for $2.61 per hour. With OptimizeModel set to true, a requests-per-second target needs a workload configuration with a dataset.
- At most $1 per million output tokens: {"Constraints": [{"Metric": "cost-per-million-tokens", "Target": 1.0}]}, comparing ml.g6e.xlarge and ml.g6e.2xlarge. All four recommendations met it, at $0.30 to $0.33 per million output tokens. Because the workload states a load, they’re ranked by hourly price: ml.g6e.xlarge ($2.61) before ml.g6e.2xlarge ($2.80). Figure 14 shows both jobs’ recommendations.
Deploy the recommendation
Each recommendation carries what you need to deploy it: the serving image, its environment variables, the model’s data channels, the instance type and count, and the routing. To deploy it to a SageMaker AI real-time endpoint, see Deploy a generative AI inference recommendation in the Amazon SageMaker AI Developer Guide. Then set the reported RoutingConfig on the production variant.
Clean up
A recommendation job removes the endpoints that it creates for benchmarking. If you deployed a recommendation, delete its endpoint, endpoint configuration, and model when you no longer need them. After both jobs end, delete the workload configuration that you created:
A recommendation job also creates a workload configuration for each load level it benchmarks, named ai-rec-wl-<first-20-characters-of-job-name>-bmk-<suffix>. They stay after the job ends, and deleting them doesn’t change its results. Collect the names first, then delete them:
The jobs’ results, their model packages, and their output in Amazon S3 are kept. If you don’t need them, delete the jobs with sm.delete_ai_recommendation_job(AIRecommendationJobName="moe-p90-cap2"), the same for moe-p90-cap6, and the job output under your S3 output location.
Conclusion
With numeric performance targets, you start from the number your application must meet instead of from an instance type. In our walkthrough, two jobs and one changed setting were enough. The first showed that a 2-GPU budget can’t carry 48 concurrent requests within 8.5 seconds. The second, with 6 GPUs, returned 3 ml.g7e.12xlarge instances for about $31 per hour at On-Demand prices. The same approach works for TTFT, throughput, and cost per million output tokens. To get started, see Amazon SageMaker AI inference recommendations in the Amazon SageMaker AI Developer Guide, or visit the Amazon SageMaker AI product page.
