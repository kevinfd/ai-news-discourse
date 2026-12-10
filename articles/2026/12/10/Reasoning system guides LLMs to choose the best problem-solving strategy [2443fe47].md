---
id: "2443fe47d4ad4ffa"
title: "Reasoning system guides LLMs to choose the best problem-solving strategy"
url: "https://news.mit.edu/2026/reasoning-system-guides-llms-choose-best-problem-solving-strategy-1210"
link: "https://news.mit.edu/2026/reasoning-system-guides-llms-choose-best-problem-solving-strategy-1210"
source: "MIT News"
domain: "news.mit.edu"
source_type: "research"
collector: "rss"
date: "2026-12-10T05:00:00Z"
published_date: "2026-12-10"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Adam Zewe | MIT News"]
language: "en"
summary: "A new system enables large language models (LLMs) to more effectively solve complicated, real-world problems, by helping the model choose the right tool for the task at hand. For instance, while an LLM may use textual reasoning for some tasks, like generating document summaries, it could more effectively tackle others, like multistep robot planning tasks, using a specialized optimization…"
tags: ["Research", "Computer science and technology", "Artificial intelligence", "Machine learning", "Algorithms", "Laboratory for Information and Decision Systems (LIDS)", "Aeronautical and astronautical engineering", "School of Engineering", "MIT Schwarzman College of Computing", "MIT-IBM Watson AI Lab", "MIT-IBM Computing Research Lab"]
orgs: ["IBM"]
topics: ["models & research", "jobs & society", "robotics & autonomy"]
content_source: "fulltext"
word_count: 943
paywalled: false
image: "https://news.mit.edu/sites/default/files/styles/news_article__cover_image__original/public/images/202612/MIT-AlgoPilot-01-press.jpg?itok=1ZQNmnB0"
discussion_url: null
score: null
comments: null
community: null
---

# Reasoning system guides LLMs to choose the best problem-solving strategy

MIT News · Adam Zewe | MIT News · 2026-12-10

A new system enables large language models (LLMs) to more effectively solve complicated, real-world problems, by helping the model choose the right tool for the task at hand.
For instance, while an LLM may use textual reasoning for some tasks, like generating document summaries, it could more effectively tackle others, like multistep robot planning tasks, using a specialized optimization solver.
Developed by researchers at MIT, Harvard, and the MIT-IBM Computing Research Lab, this automatic reasoning system guides the LLM to select the right solving strategy, such as optimization, format the problem correctly for that method, and then, if necessary, use a solver to generate a solution.
“Rather than trying to build one all-powerful LLM that remembers everything and can answer every question, we think a better way is to ask foundation models to use the right mathematical and engineering tools for each domain,” says senior author Chuchu Fan, an associate professor in the MIT Department of Aeronautics and Astronautics (AeroAstro) and a principal investigator in the MIT Laboratory for Information and Decision Systems (LIDS).
The new system learns to adaptively select the best solving strategies based on problem descriptions, rather than relying on fixed templates that can constrain an LLM’s reasoning and hamper accuracy.
When tested using realistic problems from dozens of domains, the system improved the average accuracy of LLMs by more than 34 percent. It also enabled LLMs to better solve unseen problems in unfamiliar domains.
In the long run, this reasoning system would help LLMs utilize powerful engineering tools for intricate and elaborate problems, such as planning interdependent tasks for factory robots or coordinating deliveries across multiple locations.
Fan is joined on the paper by lead author Yilun Hao, an AeroAstro graduate student; Ruixiao Yang, an AeroAstro graduate student; Hudson Hilal, an MIT undergraduate; Yongchao Chen PhD ’26 (jointly at MIT and Harvard); and Kaizhi Qian, Yada Zhu, and Yang Zhang of the MIT-IBM Computing Research Lab. The research will be presented at the Conference on Neural Information Processing Systems.
Strategic solutions
While LLMs have demonstrated exceptional natural language reasoning capabilities, some challenging problems may require specialized mathematical solvers or planning software to find better solutions.
“These solution paradigms provide different computational capabilities. For LLMs to do this kind of reasoning, the challenge is to first choose an appropriate solving paradigm and then formulate the problem correctly within that solving paradigm,” Hao explains.
This is especially hard for LLMs because the right computational approach may not be obvious from the problem description, and the problem description may not provide enough explicit information. For instance, the objectives and constraints in an optimization problem could be muddled by implicit language.
In addition, there are many types of solution software, from planning frameworks to mathematical solvers, and some problems could be solved using multiple tools.
To help LLMs tackle challenging problems using the best solution strategy, the MIT researchers developed a multistep reasoning system called AlgoPilot.
The system’s first component, known as SteerLLM, reads the input problem and determines which of five solution paradigms to use, including natural language, code generation, and three types of engineering solvers. SteerLLM also decides whether additional guidance is needed to effectively formulate the problem, based on how complicated the formulation is.
“Guidance is often needed for more complex problems, but for simpler problems that could be easily solved with textual reasoning or simpler code writing, guidance can drive up the computational costs or even disrupt the model’s reasoning process,” Hao explains.
When guidance is needed, the second component, GuideLLM, generates step-by-step directions to formulate the problem using templates that include all the necessary information for that solution method.
In a sense, GuideLLM provides a “recipe” for how to summarize and encode the decision variables, objectives, and constraints from the problem’s description so it can be solved using a mathematical formula or engineering tool.
Then the third component, ExecuteLLM, takes the guidance and problem description, formulates it for the given solution method, and executes the solver to output the solution.
To keep the computational costs of their system low, the researchers used small models for SteerLLM and GuideLLM, which they finetuned for their respective tasks.
The biggest challenge came when finetuning GuideLLM. The researchers wanted the model to produce guidance that contained all useful information for problem formulation in each domain. This required them to carefully inspect training examples to eliminate useless information and filter for the most effective guidance.
Capturing the essentials
When tested on 13 benchmark datasets covering 66 unique problem domains, AlgoPilot improved the average accuracy of an LLM from about 38 percent to 72 percent. In addition, it outperformed a state-of-the-art LLM prompting method by nearly 12 percent.
They also tested its ability to generalize by paraphrasing the problem descriptions and evaluating AlgoPilot using unseen domains and benchmark datasets. Their method still outperformed baselines by a significant margin.
Importantly, AlgoPilot learns to select the best solution method despite how problems are originally categorized.
In addition, the researchers found they could transfer the SteerLLM and GuideLLM modules to different LLMs for execution and see significant gains in performance.
“That shows that AlgoPilot captures the underlying essentials of the problem-solving process. For real-world applications, this is useful because it could be easier to adapt the system to other types of tasks and models without another round of data collection or retraining from scratch,” Hao says.
Next, the researchers plan to enable AlgoPilot to perform multi-round problem-solving and use multiple solution paradigms to tackle especially thorny problems. They are also applying these techniques to visual reasoning and planning problems.
This research was supported, in part, by the MIT-IBM Watson AI Lab, now the MIT-IBM Computing Research Lab.
