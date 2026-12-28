---
id: "45e43d86287ec172"
title: "What Is a Decision Model? How It Works, Best Models and Limits"
url: "https://marktechpost.com/2026/12/28/what-is-a-decision-model"
link: "https://marktechpost.com/2026/12/28/what-is-a-decision-model"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-28T09:55:58Z"
published_date: "2026-12-28"
collected_at: "2026-12-28T13:04:42Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "A decision model is an AI model that picks from answers you define in advance. It returns a probability for each option instead of writing text. You supply the context, a question and the allowed answers. Your software then acts on the numbers. \n\n The category took shape in September 2026, when TypeSafe AI released Jev. OpenAI, Microsoft, Google, NVIDIA, Cloudflare and others followed within 3…"
tags: ["Agentic AI", "AI Agents", "AI Shorts", "Applications", "Artificial Intelligence", "Decision Models", "Editors Pick", "Enterprise AI", "For Devs", "Language Model", "Large Language Model", "Machine Learning"]
orgs: ["Google", "OpenAI", "Microsoft", "Nvidia", "Amazon", "Perplexity"]
topics: ["models & research", "products & launches", "chips & infrastructure", "agents & coding"]
content_source: "summary"
word_count: 3727
paywalled: false
image: "https://www.marktechpost.com/wp-content/uploads/2026/12/what-is-a-decision-model-01-meaning.png"
discussion_url: null
score: null
comments: null
community: null
---

# What Is a Decision Model? How It Works, Best Models and Limits

MarkTechPost · Asif Razzaq · 2026-12-28

A decision model is an AI model that picks from answers you define in advance. It returns a probability for each option instead of writing text. You supply the context, a question and the allowed answers. Your software then acts on the numbers. 

 The category took shape in September 2026, when TypeSafe AI released Jev. OpenAI, Microsoft, Google, NVIDIA, Cloudflare and others followed within 3 months. 

 Key Takeaways 

 A decision model scores fixed options; it does not generate text. 

 It fits routing, triage, moderation, verification and agent control. 

 Most vendors offer 3 question types: yes/no, choice and score. 

 It cannot invent an option, but it can pick the wrong one. 

 Its probabilities need testing on your own labeled data before you trust them. 

 What does “decision model” mean? 

 In current AI usage, it means a model that maps an input to a bounded, structured answer. A survey by Haggai Roitman uses a similar definition for what it calls System 1 decision models. The answer can be a label, a bounded score or a probability. 

 Decision models: they pick from answers you define. 

 The survey makes a useful distinction. Speed, low cost and good calibration are qualities to measure, not entry requirements. A poorly calibrated single-pass model is still a decision model. 

 The name “System One model” refers to much the same thing. TypeSafe chose it after the psychology term for fast, intuitive thinking. The survey treats that as an analogy for how the computation runs, not a claim about human thought. 

 Older meanings of the same phrase 

 The phrase existed long before 2026. Check which one a source means. 

 Field What “decision model” means there AI, since late 2026 A trained model that returns probabilities over fixed options Business rules A diagram and rule tables describing a business decision, often in DMN , an Object Management Group standard Decision theory and operations research A mathematical model of choices, uncertainty and payoffs Psychology and management A description of how people or groups decide 

 A decision tree is different again. It is 1 specific machine learning algorithm, trained for 1 task. The rest of this article covers the AI meaning. 

 Where did decision models come from? 

 The product category is new, but the technique is not. Text classifiers have scored fixed labels for decades. The survey traces one line of today’s models to BERT-style classifiers from 2018. 

 Origins: from 1 launch to a crowded field in 3 months. 

 The change in 2026 was generality. A classic classifier learns 1 fixed label set. A decision model accepts new questions and new options at request time, with no retraining. 

 Date (2026) Event September 15 TypeSafe AI releases Jev , its first System One model September 29 OpenAI announces its Decisions API at DevDay October 1 We cover the launches of Cloudflare’s Clef and AWS’s Strands Decider 2B October 6 OpenAI’s API enters public beta ; it is now generally available October 9 Microsoft releases Microsoft-Decision-1 October 13 Artificial Analysis publishes Decision Index v1.0 November 11 Google launches Gemini Decision 1 December 15 Google releases Gemini Decision 2 ; NVIDIA releases Nemotron 3.5 Decision 

 How does a decision model work? 

 It reads the input, scores each allowed answer and converts the scores to probabilities. No text is written at any point. 

 A standard large language model (LLM) builds its reply step by step. Each new token depends on the ones before it. Longer answers therefore take longer and cost more. 

 A decision model skips that loop. The process has 4 steps: 

 Read the state. The state is the evidence: a ticket, a transcript, a JSON record or an image. 

 Read the questions. Each question arrives with its allowed answers. 

 Score the options. Each option gets a raw score, called a logit. 

 Normalize. For a choice, a softmax function turns the logits into probabilities that add up to 1. 

 How they work: score the options instead of writing a reply. 

 Your code makes the final call. It might auto-approve at 0.97 and send 0.61 to a person. 

 “One call” does not always mean one pass through the network. By default, NVIDIA’s model reads the evidence once per question. Its faster mode shares one reading across questions, which can lower accuracy. 

 What questions can it answer? 

 Most current APIs share 3 question types. The names differ slightly between vendors. 

 Question types: 3 building blocks that most APIs share. 

 Type Use it to Returns Example Yes/no (OpenAI: predicate ; TypeSafe and Google: noul ) Test 1 condition 1 probability from 0 to 1 Does the customer ask for a refund? choice Pick 1 option from a list The pick, plus a probability per option Which team owns this ticket? score Rate on an ordered scale A weighted score, plus a probability per level How severe is this incident? 

 “Noul” is short for Bernoulli, the statistical distribution for yes/no outcomes. 

 Some models add types. Jev 1.14 added Box, which returns a bounding box. Perplexity’s Decider v1.3 added Locate, which finds a span of text. 

 A sample request 

 This body follows the fields in OpenAI’s Decisions guide . It goes to POST /v1/decisions . 

 {
 "model": "gpt-6-luna",
 "input": "My order arrived broken. I want my money back today.",
 "questions": [
 {
 "name": "wants_refund",
 "type": "predicate",
 "instructions": "Does the customer ask for a refund?"
 },
 {
 "name": "team",
 "type": "choice",
 "instructions": "Which team should handle this message?",
 "choices": [
 { "value": "billing", "description": "Refunds and payments" },
 { "value": "shipping", "description": "Late or lost parcels" },
 { "value": "other", "description": "Anything else" }
 ]
 },
 {
 "name": "urgency",
 "type": "score",
 "instructions": "How urgent is this message?",
 "levels": [
 { "label": "low", "description": "No time pressure" },
 { "label": "medium", "description": "Needs a reply this week" },
 { "label": "high", "description": "Needs a reply today" }
 ]
 }
 ]
} 

 Suppose the 3 urgency levels come back at 0.05, 0.15 and 0.80. Levels count from 0, so the score is (0 × 0.05) + (1 × 0.15) + (2 × 0.80) = 1.75. A score of 1.75 out of 2 means “mostly high”. These numbers are illustrative, not real model output. 

 OpenAI recommends a catch-all option such as “other”. Without one, the model must force every odd case into a wrong bucket. 

 Limits differ by vendor 

 OpenAI: 1 to 400 questions per request, with 2 to 10 levels per score. 

 Google: hundreds of questions on 1 shared input, with up to 256K tokens. 

 NVIDIA: up to 131,072 tokens per read and 256 options per choice. Serving software can set lower limits. 

 What is inside a decision model? 

 There is no single architecture. “Decision model” describes what goes in and what comes out. Published designs fall into 4 broad groups. 

 What is inside: 4 broad designs, 1 kind of output. 

 Design How it scores Example Adapted LLM A text model is post-trained to score options in a single pass Microsoft-Decision-1 , built on Qwen3.5-9B Backbone plus decision head A small added network reads the backbone’s internal states and scores options jointly Cloudflare Clef , built on Qwen3.8-27B Encoder A compact model reads the full input in both directions Laya , with 421M parameters Diffusion-derived A diffusion language model is retrained to score at a readout position Nemotron 3.5 Decision , with 8.49B parameters 

 Jev does not fit neatly here. TypeSafe describes a new architecture and a parallel sampler. Researchers note that its full training recipe is unpublished . 

 How are they trained? 

 Most published recipes start from an existing model, then train it on labeled decisions. NVIDIA used supervised fine-tuning on more than 19 million rows. Those rows mix public, NVIDIA and synthetic data. 

 The training goal also differs from a normal classifier. Accuracy alone is not enough, because the probability must be honest too. Many recipes therefore use a proper scoring rule, which gives its best expected result for truthful probabilities. 

 The Brier score is a common one. For a yes/no question, it is the squared gap between the probability and the outcome: 

 Say 0.90 and be right: (1 − 0.90)² = 0.01, a tiny penalty. 

 Say 0.90 and be wrong: (0 − 0.90)² = 0.81, a large penalty. 

 TypeSafe calls its method Reinforcement Learning for Calibrated Decisions (RLCD). Open projects use the same name for several different recipes . Cloudflare’s version combines cross-entropy, a Brier loss and an RLCD objective. 

 What does the probability actually mean? 

 It means something useful only if the model is calibrated. Calibration means stated confidence matches real accuracy. Take 100 answers given at 0.80 probability. A calibrated model gets about 80 of them right. 

 Calibration: confidence helps only when it matches accuracy. 

 Accuracy and calibration are separate properties. A model can be accurate yet overconfident. It can also be mediocre yet honest about its doubts. 

 How is calibration measured? 

 Reliability diagram: plots stated probability against actual accuracy. 

 Expected calibration error (ECE): the average gap between the two. Lower is better, and 0 is perfect. 

 Brier score: rewards accuracy and honest confidence together. 

 Are current models calibrated? 

 Partly, and it depends on the task. The evidence is mixed: 

 A University of Bonn-led study ran Jev 1.13 on 37 datasets. ECE was 0.028 for choice questions, but 0.168 for multi-label yes/no questions. 

 Artificial Analysis found every decision model overconfident at most probability levels in October. 

 TypedBench found Jev underconfident on every question in its Suite A tests. The direction of error is not fixed. 

 NVIDIA’s model card says its confidence values are not calibrated probabilities of correctness. 

 The fix is often simple. One audit of 7 open models found that temperature or Platt scaling repaired most calibration error. Both methods adjust the probabilities after training, using labeled examples. 

 Is “confidence” the same as probability? 

 Not necessarily. Many APIs return a separate confidence field, and its formula varies. The same audit found that 1 runtime changed its definition between versions. Read the documentation, and prefer the raw option probabilities. 

 How do you set a threshold? 

 Base it on what mistakes cost. For a yes/no approval with calibrated probabilities, approve when: 

 p > cost of a wrong approval ÷ (cost of a wrong approval + cost of a wrong rejection) 

 Here, p is the probability that approving is correct. Say a wrong approval costs $50 and a wrong rejection costs $5. The threshold is 50 ÷ 55, or about 0.91. The default of 0.50 would be far too loose. 

 Thresholds matter in practice. In the Bonn study, tuned thresholds raised F1 on a contract-terms dataset from 0.499 to 0.748. 

 How is it different from an LLM, a classifier or rules? 

 A decision model sits between a fixed classifier and a general LLM. It keeps the classifier’s bounded output and gains much of the LLM’s flexibility. 

 Comparison: more flexible than a classifier, narrower than an LLM. 

 Rules engine Trained classifier Decision model LLM Output Fixed result Fixed labels with scores Your options with probabilities Free text or structured text New task Write new rules Usually retrain Write a new question Write a new prompt Handles messy language Poorly Yes, within its training Yes Yes Explains itself Yes, by its rules Rarely No written reasons Can write reasons, not always faithful ones Best for Exact, stable policy 1 high-volume task with labels Many bounded judgments Writing, planning and open-ended reasoning 

 Is it just an LLM with structured output? 

 No, although the two overlap. Structured output forces an LLM’s text into a valid format. The model still writes tokens, and you get no reliable probability by default. 

 The line is blurry in 1 case. You can limit an LLM to a single answer token and read that token’s probability. The survey covers this approach under the name LLM-as-Jev. It offers a migration path, but gives up some of the speed advantage. 

 How big is the speed and cost gap? 

 It is large when the LLM reasons at length. These Artificial Analysis figures were read in mid-December 2026: 

 Model Type Decision Index v2.1 Time per task Cost per 1M tasks Gemini Decision 2 Decision model 78.6 123 ms $341 Claude Haiku 5.5, max effort LLM 76.5 32.3 s $6,218 GPT-6 Luna, max effort LLM 75.7 11.4 s $1,548 

 Max effort is the least flattering setting for LLM speed. At low effort, October’s v1.0 test timed Claude Haiku 5.5 at 1.4 s and $184 per 1M tasks. That was about 11 times slower than Jev 1.13, not hundreds of times. 

 Which decision models are available? 

 Models to know: the leaders are close on score. 

 This table lists 10 models, sorted by independent benchmark score. Scores and times are Artificial Analysis figures, as compiled in our decision model ranking from readings on December 14 and 16, 2026. 

 Model Maker Index v2.1 Time per task Input price per 1M tokens Inputs Open weights GLiDE v1.3 Fastino 79.1 351 ms $0.04 Text, images No (earlier versions only) Gemini Decision 2 Google 78.6 123 ms $0.10 Text, images, audio, video, PDF No SubQ Snap 1.3 Subquadratic 76.9 138 ms $0.04 Text, images None found d1.3-ultra Liquid AI 76.4 191 ms $0.042 Text, images, audio No (smaller d1 models only) Bison-1 Baseten 75.9 154 ms $0.10 Text, images Yes Decider v1.3 Perplexity 70.4 289 ms $0.02 Text, images Yes, Apache 2.0 Microsoft-Decision-1.1 Microsoft 67.8 123 ms $0.042 Text, images No Nemotron 3.5 Decision NVIDIA 66.4 98 ms Self-hosted Text, JSON Yes, OpenMDW 1.1 Jev 1.14 TypeSafe AI 66.2 92 ms $0.042 Text, images No Celeris-1.1 Decision Celeris 62.0 61 ms Not verified Not verified Not verified 

 Jev: version 1.16 has since replaced 1.14 as the newest release. It carries support through at least December 16, 2028. 

 OpenAI: its Decisions API runs only on GPT-6 Luna. It costs $0.10 per 1M uncached input tokens, with no output charge. 

 Cloudflare: Clef 2 is an Apache 2.0 model at $0.24 per 1M input tokens. 

 Prices and versions in this market change monthly. Check the vendor’s page before you commit. 

 Why is output free? 

 There are no generated tokens to bill. You pay for input only. At $0.04 per 1M tokens, 1M requests of 500 tokens cost $20. 

 A low token price does not guarantee a low bill, though. GLiDE v1.2 and v1.3 list the same price. Artificial Analysis measured $780 and $142 per 1M tasks for them. 

 How are decision models benchmarked? 

 The most cited independent test is the Artificial Analysis Decision Index , now at v2.1. It combines 6 tests: 

 What it measures Test Weight Decision-making and extraction AA-Paperclip 30% Decision-making and judgment EvalSafe-O*NET-AA 15% Knowledge and hallucination AA-Omniscience-Decision v1.1 15% Reasoning HLE-MultiChoice v1.1 15% Consistency when a question is restated AA-Symmetry v1.1 15% Tool calling When2Call 10% 

 Benchmarks: 6 tests make up Decision Index v2.1. 

 Its scoring rewards accuracy and penalizes overconfidence with a Brier-style term. Version 1.0 used only 4 tests, weighted equally. Scores from v1.0 and v2.1 are therefore not comparable. 

 A separate Hugging Face benchmark is also called the Decision Index. Nemotron 3.5 Decision scores 66 on the Artificial Analysis version and 56.53 on the other. Always check which index a claim refers to. 

 Vendor benchmarks deserve extra caution. They often use the vendor’s own tasks and prompts. 

 What are decision models used for? 

 They suit judgments that repeat often and have a short list of valid answers. 

 Use cases: frequent judgments with a short list of answers. 

 Ticket and email triage: pick a team, detect a refund request, rate urgency. 

 Model routing: send easy prompts to a cheap model and hard ones to a stronger one. 

 Agent control: choose the next tool, check progress, or decide whether to stop. 

 Moderation: test content against each policy, 1 question per rule. 

 Verification: check whether a source supports a claim. 

 Search and retrieval: score passages for relevance and rerank them. 

 Evaluation: grade LLM outputs against a rubric. 

 Media checks: judge images, audio or video, where the model supports them. 

 Google says YouTube uses its model for content quality signals. It says Shopping uses it for offer selection. 

 The escalation pattern 

 The most common design pairs a decision model with a slower fallback. 

 Here is a worked estimate using the mid-December figures. Suppose Jev 1.14 handles every task at $156 per 1M. Suppose 10% also go to Claude Haiku 5.5 at max effort, at $6,218 per 1M. 

 The total is $156 + $622 = $778 per 1M tasks. Sending everything to the LLM would cost $6,218, so the saving is about 87%. This assumes escalated tasks cost the average amount. Hard cases often cost more. 

 Example: a support inbox 

 Ask 3 questions in 1 request: refund request, team and urgency. 

 Route automatically when the team probability is above your threshold. 

 Send everything else to a person. 

 Log the person’s answer, and use it to adjust the threshold. 

 Where do decision models fail? 

 They fail quietly. A wrong answer has the same valid format as a right one. Published tests show 7 recurring problems. 

 Failure modes: a wrong answer looks just like a right one. 

 1. Wrong answers still happen. Vendors sometimes say these models cannot hallucinate. That is true only in a narrow sense: they cannot return an option you did not list. In October’s index, Jev 1.13 answered 35% of the knowledge questions correctly. 

 2. Wording changes results. TypedBench reworded 1 ticket-priority question many ways. Jev’s accuracy ranged from 0.708 to 0.946. A reworded negation cost it 23 points on a phishing task. 

 3. Option order can matter. In the 7-model audit , shuffling options flipped 9.8% of choice answers on Tev1-0.8B. Tev1-4B flipped 2.9%, and the rest flipped 1.3% or less. 

 4. Questions can affect each other. The same audit bundled questions into 1 request. Up to 15.2% of choice answers changed on 1 model. The author advises sending safety-critical questions separately. 

 5. Some task types are weak. The Bonn-led study praised Jev on short, clear decisions. It found weak results on low-resource languages, noisy labels and rubric judgments. One legal dataset scored an F1 of just 0.204. 

 6. They are not a complete security control. In a Latent Space test , 3 models judged agent tool calls. All 3 got 99.7% right on the main set when tool results were visible. On the hard set, at default thresholds, they missed 13.8% to 43.1% of attacks. NVIDIA says its model does not replace dedicated safety models. 

 7. The surrounding system can be attacked. Researchers showed that a correct answer can still trigger a wrong action. For example, an attacker can flip a question so that “yes” means “deny”. Their tests were small and synthetic, so they show the mechanism, not how common it is. 

 There is also no written reasoning to review. If a regulator, customer or auditor needs reasons, you must supply them another way. 

 When should you use one? 

 When to use one: 4 conditions should all be true. 

 Use a decision model when all of these are true: 

 You can list every valid answer in advance. 

 The input contains the evidence needed to decide. 

 The decision repeats often enough for speed or cost to matter. 

 You can catch or absorb some errors. 

 Choose something else in these cases: 

 Exact logic: use ordinary code for date checks, totals and hard limits. 

 Open-ended work: use an LLM for writing, planning or multi-step reasoning. 

 1 stable task with many labels: test a fine-tuned classifier first. It may be cheaper and more accurate. 

 High-stakes calls about people: keep a qualified person responsible for the outcome. 

 How do you test one before launch? 

 Testing: prove it on your own data before launch. 

 Collect real cases. Label a few hundred, and include rare and awkward ones. 

 Write clear questions. Ask about 1 observable thing at a time. State what does not count. 

 Add an exit. Include “other” or “cannot tell” as an option. 

 Measure accuracy by class. An average can hide a failing category. 

 Check calibration. Compare stated probabilities with actual accuracy. 

 Set thresholds by cost. Use a separate data split for the final test. 

 Stress the wording. Reword questions, shuffle options and bundle questions differently. 

 Compare baselines. Include your current rules, a small classifier and an LLM. 

 Pin the version. A moving alias can change behavior without warning. 

 Run in shadow mode. Log decisions without acting on them, then compare. 

 Monitor after launch. Track escalation rate, overrides and drift. 

 TypedBench’s authors suggest reporting accuracy as a range across rewordings. They also suggest judging probabilities by the cost of the decisions they lead to. 

 FAQ 

 Is a decision model the same as a System One model? 

 Mostly, yes. “System One” is TypeSafe’s name, and “decision model” is the term most other vendors use. 

 Is a decision model an LLM? 

 It can be built from one. Many reuse an LLM’s backbone but replace text generation with option scoring. Others use encoders or different designs. 

 Can a decision model hallucinate? 

 It cannot return an answer outside your list. It can still choose a wrong answer with high probability. 

 Can a decision model explain its answer? 

 Not in words. Pair it with an LLM if you need an explanation. That explanation is a separate output, not the model’s actual reasoning. 

 Do decision models replace LLMs? 

 No. They take over the small, bounded choices around an LLM. Writing, planning and open-ended reasoning still need a generative model. 

 Can I run one on my own hardware? 

 Yes, if it has open weights. Nemotron 3.5 Decision needs about 17 GB for its BF16 weights, plus overhead. Decider v1.3 and Bison-1 also publish weights. 

 Are decision models deterministic? 

 Do not assume so. Reading probabilities avoids random token sampling. Hardware, batching, runtime and version changes can still shift results. 

 Sources 

 Vendor and standards pages 

 OpenAI: Decisions guide 

 Google: Gemini Decision 2 

 NVIDIA: Nemotron 3.5 Decision 8B model card 

 Object Management Group: DMN overview 

 Independent benchmarks 

 Artificial Analysis: Decision Index v1.0 article 

 Artificial Analysis: Decision Index v2.1 

 Marktechpost: Best AI decision models in 2026 

 Research papers (arXiv preprints) 

 Roitman: The Hitchhiker’s Guide to System 1 Models 

 Deußer et al.: Evaluating and Benchmarking the System One Model Jev 

 Sharma et al.: TypedBench 

 Delaunay: Can the Confidence and Decisions of System 1 Models Be Trusted? 

 Dong et al.: DICE 

 UniJev 

 Vendor speed and accuracy claims are the vendors’ own unless an independent source is named. Benchmark scores reflect mid-December 2026 readings. 
 The post What Is a Decision Model? How It Works, Best Models and Limits appeared first on MarkTechPost .
