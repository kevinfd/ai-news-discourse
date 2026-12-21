---
id: "05758caf8dcb2c58"
title: "Nvidia Open Computer Agent (NOCA)"
url: "https://github.com/NVIDIA/NOCA"
link: "https://github.com/NVIDIA/NOCA"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-21T05:32:57Z"
published_date: "2026-12-21"
collected_at: "2026-12-21T13:04:54Z"
authors: ["diginova"]
language: "en"
summary: "Docs · Quick Start · CLI Reference · Examples · Paper · Blog · Security\nNOCA is an experimental toolkit for researchers studying secure computer use by AI agents across desktop applications, browsers and terminals. Use it to run a task on an isolated target machine, vary the models used for planning and execution, and inspect tool approvals, recorded actions and outcomes.\nNOCA provides the agent…"
tags: []
orgs: ["Nvidia", "OpenAI", "Google"]
topics: ["agents & coding", "models & research", "chips & infrastructure"]
content_source: "fulltext"
word_count: 1139
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50986171"
score: 11
comments: 0
community: "Hacker News"
---

# Nvidia Open Computer Agent (NOCA)

GitHub · diginova · 2026-12-21

Docs · Quick Start · CLI Reference · Examples · Paper · Blog · Security
NOCA is an experimental toolkit for researchers studying secure computer use by AI agents across desktop applications, browsers and terminals. Use it to run a task on an isolated target machine, vary the models used for planning and execution, and inspect tool approvals, recorded actions and outcomes.
NOCA provides the agent and tools to configure, run, and inspect experiments. NVIDIA OpenShell provides the sandbox the agent runs in, with runtime controls for filesystem and network access. The target machine is separate from the agent sandbox; its controllers act through the target user's session.
cli-demo.mp4
An example experiment with eight VMs, eight sandboxes and eight tasks running in parallel, scripted from one terminal.
Start with the quickstart to set up NOCA, run your first task, and inspect its answer and recorded actions. Then choose a task from the repeatable examples.
- Security controls: study how sandbox policies, credential separation and tool approvals constrain agent access and actions.
- Planning and execution: investigate how agents turn natural-language goals into actions across graphical applications, browsers and shells.
- Model configurations: compare models used for planning, execution and assessment.
- Task analysis: inspect recorded actions, intermediate state and outcomes to study agent behavior and failure cases.
The code, setup guides and example runs support experimentation and evaluation.
- You or your automation run CLI commands. The CLI provisions a target VM (Multipass, or your own machine over SSH) and starts the computer, browser and terminal services on it.
- The CLI creates an OpenShell sandbox from the agent image and links it to the VM.
- The agent in the sandbox calls the VM's services over HTTPS and asks the model endpoint you configured what to do next. The CLI's router keeps provider credentials out of the sandbox.
- Task state and execution events are saved for inspection. You can read logs, respond to input requests, review tool approvals and control task execution through the CLI.
See the architecture overview and the agent architecture for details.
Follow the quickstart to set up NOCA, run a desktop observation task and inspect the answer and event log.
After that, choose a task from the repeatable examples. The landing page explains what each example does and links to its task prompt, input files, setup, model settings, and expected result.
For example, the photo colour-grading task applies the style of an original/edited reference pair to another image.
The agent is a Python package in agent/, built on Pydantic AI. It is published as the container image ghcr.io/nvidia/noca, which the CLI pulls and verifies when it creates a sandbox.
- Agent roles: a planner proposes steps, executors act through computer, browser or terminal tools, and an assessor evaluates results against task requirements.
- Approvals and feedback: configurable tool approvals and input requests let a researcher inspect actions and provide feedback during a run.
- Model configuration: planning and execution roles can use different OpenAI-compatible endpoints. The assessor uses the planner model configuration. No model weights are bundled.
- Tool access: connect tools from MCP servers, or send direct controller requests without a model in Lite mode.
To run the agent on its own, follow the agent README.
A real OSWorld 2.1 run of the same colour-grading task is available in the NOCA traces dataset. Task 061 in run weekly-2.1-full-20261119T234636Z-c15bb5c used agent revision c15bb5c. This is a recorded benchmark run, not output from the quickstart or a run of the current release. Dataset access is currently restricted.
At prediction 7, the trajectory records a terminal action that saves the edited photo and checks the file. Selected output from that action, which returned code 0:
-rw-r--r-- 1 user user 8640099 Nov 20 17:14 IMG_7318_edited.jpg
JPEG (6048, 8064) RGB 596
Selected fields from the same run's summary:
{
  "score": 1.0,
  "predictions": 25,
  "agent_status": "succeeded",
  "terminal_commands": 7,
  "used_requests": 27
}
The summary reports task completion and the benchmark score. This run used terminal operations as well as desktop interactions. For your own runs, inspect task events, the result and saved artifacts.
Each recording shows an individual NOCA run, sped up to about three minutes with the steps captioned on screen. Results depend on the configured model, task and target environment.
From a single street photo, the agent reads the signs, matches the scene in Google Street View and returns the coordinates.
champaign.mp4
It plans a multi-leg rail journey on a booking site while following the traveler's constraints on dates, transfers and cost.
train.mp4
It watches a reference video of a CAD session, then reproduces the part in SolveSpace and saves it.
3d-part.mp4
It works through review comments in a shared LaTeX project while other authors are editing.
overleaf.mp4
In KiCad, it adds the missing analog front-end chip, wires it into the schematic and routes the copper on the board.
circuit-board.mp4
If you use NOCA in your research, please cite our paper.
@article{li2026noca,
  title = {{NVIDIA-Labs Open Computer Agent (NOCA)}: Secure, Scalable Computer Use},
  author = {Li, Xuelin and Pillai, Abhishek and Nayak, Samir Kumar and Chen, Yuan and
            Shrimali, Samyak and Somayajula, Sanjana and Fu, Michael and Murphy, Kris and Sessions, Nicola},
  journal = {arXiv preprint arXiv:2612.29645},
  year = {2026},
  url = {https://arxiv.org/abs/2612.29645}
}
- Bugs and feature requests: GitHub Issues. See SUPPORT.md for what we can help with.
- Security vulnerabilities: follow SECURITY.md. Do not open a public issue.
- Contributing, conduct and governance: CONTRIBUTING.md, CODE_OF_CONDUCT.md, GOVERNANCE.md and MAINTAINERS.md.
Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
NVIDIA-authored project code is licensed under the Apache License 2.0; see LICENSE. Third-party components retain their own license terms.
See THIRD_PARTY_NOTICES.md for attribution and distribution scope, third_party/licenses/README.md for the retained-license index, and THIRD_PARTY_NPM_DEPENDENCIES.csv for the complete documentation dependency inventory. Public-release preparation is tracked in OPEN_SOURCE_CHECKLIST.md.
NOTICE AND DISCLAIMER: This software automatically retrieves, accesses or interacts with external materials. Those retrieved materials are not distributed with this software and are governed solely by separate terms, conditions and licenses. You are solely responsible for finding, reviewing and complying with all applicable terms, conditions, and licenses, and for verifying the security, integrity and suitability of any retrieved materials for your specific use case. This software is provided "AS IS", without warranty of any kind. The author makes no representations or warranties regarding any retrieved materials, and assumes no liability for any losses, damages, liabilities or legal consequences from your use or inability to use this software or any retrieved materials. Use this software and the retrieved materials at your own risk.
Automatic NVIDIA retrievals include OpenShell releases,
NOCA agent images,
and NOCA services release archives.
The agent image build uses nvcr.io/nvidia/base/ubuntu:24.04 from NVIDIA's registry.
Configured model providers, MCP servers, and remote services retain their own
terms. See agent container publishing evidence
for the image's base, source delivery, and attribution locations.
