---
id: "e8a3a402c6ac52f2"
title: "Introducing GLM 5.4 on Amazon Bedrock"
url: "https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock"
link: "https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-18T19:10:24Z"
published_date: "2026-12-18"
collected_at: "2026-12-19T13:03:05Z"
authors: ["Alex Thewsey"]
language: "en"
summary: "GLM 5.4 , the latest flagship model from Z.ai, is now available on Amazon Bedrock . This new model builds on the GLM 5 family and is designed with a particular focus on coding and multi-step reasoning tasks. You can now use it through managed, pay-per-token inference APIs without operating model-serving infrastructure. \n In this post, we show you how to try out GLM 5.4 on the Amazon Bedrock…"
tags: ["Amazon Bedrock", "Announcements", "Intermediate (200)"]
orgs: ["Amazon", "OpenAI"]
topics: ["models & research", "agents & coding", "policy & regulation", "safety & ethics"]
content_source: "fulltext"
word_count: 1254
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Introducing GLM 5.4 on Amazon Bedrock

AWS Machine Learning Blog · Alex Thewsey · 2026-12-18

Artificial Intelligence
Introducing GLM 5.4 on Amazon Bedrock
GLM 5.4, the latest flagship model from Z.ai, is now available on Amazon Bedrock. This new model builds on the GLM 5 family and is designed with a particular focus on coding and multi-step reasoning tasks. You can now use it through managed, pay-per-token inference APIs without operating model-serving infrastructure.
In this post, we show you how to try out GLM 5.4 on the Amazon Bedrock console, invoke it through APIs from Python, and connect it to OpenCode for AI-assisted coding.
What’s new in GLM 5.4
Z.ai describes GLM 5.4 as its first flagship model built on a loop transformer architecture. The model runs a shared block of 28 layers twice so the second pass can refine the first pass’s result without duplicating those weights. Z.ai also describes a broader approach called “generalized coding”: using code generation beyond conventional software projects to produce artifacts such as designs, games, and videos. Across those tasks, a coding agent can use the model to plan changes, work with tools, and revise its output based on test results.
GLM 5.4 also accepts image and video inputs, which GLM 5.3 did not support.
Get started with GLM 5.4 on Amazon Bedrock
On Amazon Bedrock, GLM 5.4 inference stays entirely within the AWS data boundary. Amazon Bedrock uses a zero operator access (ZOA) data security model, subject to the model-specific abuse and CSAM detection detailed in the Amazon Bedrock documentation. Z.ai has no access to your prompts, completions, or logs, and your data is not used for model training. For more information, see the Data retention section of the Amazon Bedrock User Guide.
You can call the model through cross-Region inference profiles. The Global profile is available from a broad range of source AWS Regions and can route requests to supported commercial AWS Regions worldwide. Alternatively, use the US geographic profile if inference needs to stay within supported US AWS Regions.
To try the model without writing code:
- Open the Amazon Bedrock console in a supported source Region.
- Choose Test > Playground.
- Select provider Z.AI and model GLM 5.4.
From the workbench, you can send basic prompts, have multi-turn conversations, and compare responses across models.
From code, use the bedrock-runtime endpoint through the recommended OpenAI-compatible Chat Completions and Responses APIs. Alternatively, the Amazon Bedrock Converse and Invoke APIs are also supported.
Prerequisites
To follow the usage examples, you’ll need:
- An AWS account with access to GLM 5.4 on Amazon Bedrock through one of the supported source AWS Regions.
- The AWS Command Line Interface (AWS CLI) installed, for the Python and OpenCode examples.
- Python 3.11 or later for the Python examples, with access to install the PyPI packages listed in the following section.
- OpenCode v2 for the coding assistant demo.
- AWS credentials with AWS Identity and Access Management (IAM) permissions to invoke the selected inference profile and its underlying model resources in the applicable Regions.
The following example IAM policy grants limited permissions to invoke the global.zai.glm-5.4 inference profile from a particular source Region. Replace ${AWS_REGION} with your source Region code, such as us-west-2, and ${AWS_ACCOUNT_ID} with your 12-digit AWS account ID.
The foundation-model ARN without a Region or account ID is intentional and required for global cross-Region routing. The InvokeModelWithDefaultProject statement is only required if using the OpenAI-compatible Responses API, not for other APIs.
Security of your AWS environment is a shared responsibility. Review and grant IAM permissions according to the principle of least privilege, particularly for production environments. For additional tools to help prevent your AI agents themselves from taking unexpected or high-risk actions, explore Amazon Bedrock Guardrails, Policy in Amazon Bedrock AgentCore, and AWS Greenlight (currently in preview).
Call GLM 5.4 with the Chat Completions API
For applications and OpenAI-compatible integrations that need them, you can generate API keys for Amazon Bedrock. However, we strongly recommend preferring short-lived credentials where possible.
You can use official libraries such as Amazon Bedrock token generator (in Python), or @aws/bedrock-token-generator (in JavaScript/TypeScript) to generate short-lived bearer tokens directly from your AWS credentials:
- If you haven’t already, log in or set up credentials for the AWS CLI in your environment. If you use named CLI profiles to manage multiple profiles, set the AWS_PROFILE environment variable to the name of the profile you’d like to target.
- Create and activate a Python virtual environment.
- Install the OpenAI software development kit (SDK) for Python and Amazon Bedrock token generator:
- Save the following code as chat.py, and edit the region and model_id values if you need to target a different AWS Region or inference profile:
- Run python chat.py to print the model response.
The openai Python library also supports the Responses API, through chat.responses.create(...).
GLM 5.4 in practice: Coding with OpenCode
OpenCode is an open source, model-agnostic coding agent that can edit files and run commands in your project. Connect its native amazon-bedrock provider to the same inference profile you used for the Python example.
To connect OpenCode v2 to Amazon Bedrock with project-local settings:
- Create a new project directory.
- Save the following as opencode.jsonc in that directory. Replace <source-region> and <inference-profile-id> with your values. Either provide your AWS CLI named profile name if you have one, or remove the profile line entirely.
- Start OpenCode from the project directory.
- Enter /models and select your target GLM 5.4 if it isn’t already active. The model should connect automatically using your AWS CLI credentials, with no need to enter an API key.
Alternatively, you can edit your user-level OpenCode configuration file to make these settings general across projects.
With correct setup, OpenCode should successfully connect to GLM 5.4 on Amazon Bedrock and can tackle even complex coding tasks:
For this example, we enabled OpenCode’s Browse Chromium integration so the agent could test and refine the prototype in a local browser. The development environment had Node.js installed and internet access so the agent could install npm packages as needed. The AWS MCP Server, although not required for this example, is also compatible with OpenCode. Consider installing it to give your coding agents access to AWS documentation, service information, and optionally run AWS API calls.
As shown in the following short video, the model was able to independently build an engaging initial prototype with no manual coding required.
Video 1: Playing the “过龙门 / Goldfish Legend Mizuchi” prototype in the browser
Clean up
If you built a browser app in OpenCode and played it at a local address such as http://127.0.0.1:5175/, ask the agent to help you stop the local development server it started.
If you created an Amazon Bedrock API key for experimentation, see the User Guide for instructions to delete or invalidate it. If you attached additional IAM permissions to your user, or created a new user, delete them when you’re finished testing.
Model requests incur inference charges, but the walkthrough doesn’t require any other cloud infrastructure to delete.
Availability
GLM 5.4 is available on Amazon Bedrock through Global and US inference profiles at launch. For up-to-date details on supported Regions, features, and other usage considerations, refer to the GLM 5.4 model card. For pricing, refer to Amazon Bedrock pricing.
Try GLM 5.4 on the Amazon Bedrock console, call it from your application, or connect it to your coding agent. For more detailed guidance on using OpenCode with Amazon Bedrock, refer to Use open weight models as your AI coding agent with Amazon Bedrock. To discuss your use case, contact the Amazon Bedrock team.
