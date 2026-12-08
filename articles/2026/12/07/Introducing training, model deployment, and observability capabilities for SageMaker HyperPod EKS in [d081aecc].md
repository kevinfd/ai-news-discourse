---
id: "d081aecc0d0f2cbd"
title: "Introducing training, model deployment, and observability capabilities for SageMaker HyperPod EKS in SageMaker Studio"
url: "https://aws.amazon.com/blogs/machine-learning/introducing-training-model-deployment-and-observability-capabilities-for-sagemaker-hyperpod-eks-in-sagemaker-studio"
link: "https://aws.amazon.com/blogs/machine-learning/introducing-training-model-deployment-and-observability-capabilities-for-sagemaker-hyperpod-eks-in-sagemaker-studio"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-07T21:20:42Z"
published_date: "2026-12-07"
collected_at: "2026-12-08T13:03:58Z"
authors: ["Harini Narayanan"]
language: "en"
summary: "We are announcing a new set of developer experience capabilities for Amazon SageMaker HyperPod that bring training job submission, model deployment, and observability directly into Amazon SageMaker Studio . \n Amazon SageMaker Studio is a web-based integrated development environment (IDE) for machine learning (ML) workflows, providing a unified interface for data preparation, model development,…"
tags: ["Amazon SageMaker HyperPod", "Amazon SageMaker Studio", "Announcements", "Foundational (100)"]
orgs: ["Amazon"]
topics: ["models & research", "jobs & society", "chips & infrastructure", "health & science"]
content_source: "fulltext"
word_count: 1636
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Introducing training, model deployment, and observability capabilities for SageMaker HyperPod EKS in SageMaker Studio

AWS Machine Learning Blog · Harini Narayanan · 2026-12-07

Artificial Intelligence
Introducing training, model deployment, and observability capabilities for SageMaker HyperPod EKS in SageMaker Studio
We are announcing a new set of developer experience capabilities for Amazon SageMaker HyperPod that bring training job submission, model deployment, and observability directly into Amazon SageMaker Studio.
Amazon SageMaker Studio is a web-based integrated development environment (IDE) for machine learning (ML) workflows, providing a unified interface for data preparation, model development, training, and deployment. Amazon SageMaker HyperPod is purpose-built infrastructure for scaling generative AI model development, including training, fine-tuning, and inference, across thousands of AI accelerators. It supports Amazon Elastic Kubernetes Service (Amazon EKS) and Slurm orchestration, and it continuously monitors cluster health and automatically replaces faulty nodes so workloads recover without manual intervention. For HyperPod clusters with EKS orchestration, training job submission and model deployment previously required writing Kubernetes manifests and running kubectl commands. Diagnosing failures meant switching between the Amazon Managed Grafana and Amazon CloudWatch consoles.
Now data scientists can submit PyTorch and Ray training jobs and deploy models through single-page forms with a live YAML preview in SageMaker Studio. Model sources include Amazon SageMaker JumpStart, Amazon Simple Storage Service (Amazon S3), and Amazon FSx. The SageMaker HyperPod Observability add-on surfaces metrics and logs directly in the detail pages. Kubernetes conditions, Kubernetes events, and CloudWatch logs appear alongside, so data scientists can diagnose workloads without leaving their environment. Data scientists with additional permissions can define reusable compute configurations as validated presets for use across their HyperPod cluster. They can also manage workload priority with SageMaker HyperPod task governance through a unified task queue view.
This post covers how to use each of these features.
Get started with HyperPod in SageMaker Studio
The following sections cover the prerequisites, then walk through submitting a training job and deploying a model.
Prerequisites
Before starting, confirm your SageMaker HyperPod cluster uses Amazon EKS orchestration and has the following operators and add-ons installed:
- HyperPod Training Operator – Manages distributed PyTorch training jobs as Kubernetes custom resources with built-in fault recovery and hang detection.
- HyperPod Inference Operator – Manages model deployment and inference services on your HyperPod cluster.
- KubeRay Operator – Supports Ray-based distributed workloads on your HyperPod cluster, including RayCluster, RayJob, RayCronJob, and RayService resources. For installation steps, see Setting up Studio for Ray.
- HyperPod Ray Endpoint Operator (Helm chart) – Generates authenticated public endpoints for Ray Dashboard access and remote job submission.
- HyperPod Task Governance add-on – Supports multi-tenancy by managing resource quotas and job prioritization across users using Kueue.
- HyperPod Observability add-on – Collects metrics from workloads and publishes them to Amazon Managed Service for Prometheus and supports CloudWatch log collection.
- Amazon CloudWatch Observability EKS add-on – Collects metrics and logs from EKS nodes and pods and publishes them to Amazon CloudWatch Container Insights.
- Amazon SageMaker AI domain with Studio access associated to your HyperPod EKS cluster. Complete setup instructions are available in the HyperPod in Studio documentation.
Submit a distributed training job
SageMaker Studio now provides a form-based interface for submitting distributed PyTorch and Ray training jobs on HyperPod. This walkthrough uses PyTorch. For Ray jobs, see Ray on HyperPod for setup requirements.
Open SageMaker Studio and select HyperPod from the Compute section in the left navigation panel. Select your cluster and choose the Workloads tab. From the task type menu in the Training table, select PyTorch – HyperPod training operator, then choose Create to open the job creation form.
The form is organized into sections: details, namespace, compute, environment, and storage. In the Namespace field, select the Kubernetes namespace your job runs in, which determines resource isolation and quota.
In the Compute section, select a compute configuration or specify compute values manually. Compute configurations are resource presets covering fields such as instance type, GPU count, CPU, memory, and Elastic Fabric Adapter (EFA) settings. Using a configuration helps your job run with validated settings and reduces per-job configuration. Data scientists with additional permissions can create compute configurations directly from the Settings tab on the cluster page. Once saved, configurations are available as selectable options across training jobs and model deployments on the cluster. For more information, see the HyperPod compute configurations in Studio documentation.
In the Environment section, enter a container image, entry command, and environment variables. The SageMaker Distribution image is selected by default, which is managed by AWS and has common ML frameworks pre-installed. For workloads with custom dependencies, provide your own container image. In the Storage section, mount Amazon FSx file systems and S3 buckets for training data and checkpoints.
The form also includes an Ownership field. Set it to Public (anyone in the namespace can stop, edit, or delete the workload) or OwnerOnly (restricted to the creator and cluster administrators).
Additionally, a live YAML preview updates as you fill in each field, useful for users who prefer working directly with Kubernetes manifests.
After it’s created, the job appears in the training list with real-time status. Lifecycle actions (refresh, stop, clone, and delete) are available directly from the list view.
Deploy a model
SageMaker Studio also provides a form-based interface for deploying models on HyperPod, without constructing inference manifests or running kubectl commands.
Navigate to the Workloads tab on your cluster. From the Inference table, select HyperPod Inference from the type menu and choose Create.
The model deployment form follows the same structure as the training form, with one addition: a model source selector. Choose from a SageMaker JumpStart model, a registered model, a deployable model, an S3 path, or an Amazon FSx path. JumpStart models load pre-validated configurations so you do not need to supply a container image or entry command manually. For custom models, specify the serving framework image and startup command. In the Compute section, select a compute configuration or specify compute values manually. Configure a SageMaker endpoint in the Endpoint section for request routing. The form also includes an Ownership field.
As with training, a live YAML preview updates as you fill in each field.
The model source selector surfaces five options at the top of the form. Selecting JumpStart automatically populates container and configuration fields. Selecting a registered model, deployable model, S3 path, or FSx path activates the corresponding input fields for manual configuration.
After it’s deployed, the inference service appears in the inference list with real-time status, and lifecycle actions (scale, stop, and delete) are available from the list view.
Diagnose workload health without leaving Studio
Diagnosing a failed training job or inference deployment previously meant viewing metrics in Amazon Managed Grafana and logs in Amazon CloudWatch separately.
Each workload detail page in Studio now brings these together in a single view. To view workload details, select any job from the Training or Inference list and choose the workload name to open its detail page. The page is organized across five tabs.
The Pods tab shows the status of each individual pod, with drill-down into pod-level metrics, activity, and details, useful when a distributed job fails on a single node. The Metrics tab surfaces metrics collected by the HyperPod Observability add-on and powered by Amazon Managed Service for Prometheus, rendered directly in Studio without needing to open Grafana. The Activity tab brings together Kubernetes conditions, Kubernetes events, and CloudWatch logs in one place. You can use it to trace exactly when a pod transitioned from Pending to Running, or where it got stuck. The Settings tab shows the full runtime configuration (namespace, compute, environment, and storage) as submitted. The Details tab shows workload identity including name, type, creation date, and creator.
Consolidating observability into a single workload detail page brings Grafana metrics and CloudWatch logs into the same view, reducing the time between identifying a failure and resolving it. Data scientists stay in the same environment they used to submit the job, with the full context needed to diagnose it.
Manage workload priority with HyperPod task governance
On shared HyperPod clusters, training jobs and inference deployments from multiple users compete for the same GPU capacity. HyperPod task governance manages resource allocation through a priority queue powered by Kueue. Studio now surfaces that queue directly, so you can view pending workloads and adjust their priority class without running kubectl commands.
To view the task queue, select your cluster and choose the Queue tab in the HyperPod section of Studio. The view lists all pending training jobs and inference deployments across the cluster, showing the workload name, type, creator, and current priority class. If you have task governance permissions, you can adjust a task’s priority class directly from this view, moving critical workloads ahead of lower-priority batch runs. For more information, see the HyperPod task governance in Studio documentation.
To change a workload’s priority class, select the workload and choose Edit on the priority class you want to change. A modal displays the available priority classes. Select the target class and confirm to apply the change immediately.
After confirming, the queue view refreshes to reflect the updated priority class for the adjusted workload.
Clean up
To release compute capacity, stop or delete any training jobs and inference deployments created during this walkthrough from the Workloads tab in Studio. Select a workload and choose Stop or Delete from the actions menu.
To stop charges for the cluster itself, delete it from the SageMaker AI console. Any add-ons installed specifically for this walkthrough can be removed from the Amazon EKS console.
Conclusion
This post covered the new HyperPod developer experience capabilities in SageMaker Studio: submitting training jobs, deploying models, defining compute configurations, managing workload priority with task governance, and diagnosing workloads through embedded metrics and logs.
These capabilities are available in AWS Regions where SageMaker HyperPod is supported for HyperPod clusters with Amazon EKS orchestration. Visit the SageMaker HyperPod in Studio documentation to get started, or learn more about SageMaker HyperPod and what you can build.
