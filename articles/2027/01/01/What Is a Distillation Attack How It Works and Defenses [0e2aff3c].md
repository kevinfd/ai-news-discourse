---
id: "0e2aff3c9c9fda1a"
title: "What Is a Distillation Attack? How It Works and Defenses"
url: "https://marktechpost.com/2027/01/01/what-is-a-distillation-attack"
link: "https://marktechpost.com/2027/01/01/what-is-a-distillation-attack"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2027-01-01T12:28:34Z"
published_date: "2027-01-01"
collected_at: "2027-01-01T13:03:21Z"
authors: ["Asif Razzaq"]
language: "en"
summary: "A distillation attack is when someone copies an AI model’s abilities without permission. They send it huge numbers of prompts, save the answers, and train a rival model on them. No file is stolen and no server is broken into. The model is copied through its front door. \n\n Key Takeaways \n\n Distillation is a normal training method. It becomes an attack when the teacher’s owner said no. \n\n…"
tags: ["AI Shorts", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Language Model", "Large Language Model", "Machine Learning", "Security", "Staff", "Tech News", "Technology"]
orgs: ["Anthropic", "Google", "OpenAI", "DeepSeek", "Microsoft", "Amazon", "China"]
topics: ["models & research", "jobs & society", "business & funding", "policy & regulation"]
content_source: "summary"
word_count: 3015
paywalled: false
image: "https://www.marktechpost.com/wp-content/uploads/2026/12/what-is-a-distillation-attack-01-meaning.png"
discussion_url: null
score: null
comments: null
community: null
---

# What Is a Distillation Attack? How It Works and Defenses

MarkTechPost · Asif Razzaq · 2027-01-01

A distillation attack is when someone copies an AI model’s abilities without permission. They send it huge numbers of prompts, save the answers, and train a rival model on them. No file is stolen and no server is broken into. The model is copied through its front door. 

 Key Takeaways 

 Distillation is a normal training method. It becomes an attack when the teacher’s owner said no. 

 Attackers want reasoning steps most, because they show how a model reaches an answer. 

 Anthropic reported 16 million linked exchanges in February 2026 and nearly 200 million in September. 

 Defenses help, but a September 2026 paper shows some fail once the copy gets more training. 

 Most attack counts come from the companies that were copied. Independent proof is thin. 

 What a distillation attack means 

 A distillation attack copies a model through its own answers. No files are stolen. 

 Start with plain distillation. A large model, the teacher, answers many questions. A smaller model, the student, trains on those answers. The student picks up part of the teacher’s skill at a lower cost. 

 Labs do this to their own models all the time. We cover the methods in our guide to LLM distillation techniques . 

 The word “attack” is about permission, not about the math. Google says it has legitimate distillation offerings of its own. Its complaint is about distilling Gemini without permission. 

 You will also see the name “model extraction attack”. Google uses the 2 terms for the same thing. Researchers use “extraction” more widely, for any way of pulling a model out through its API. 

 What it is not 

 Often confused with How it differs Code or weight theft Someone takes the files. Google says a hacker stole code from 2 Gemini models in December 2026. That is a breach, not distillation. Prompt injection Hidden text makes a model misbehave. Nothing is copied. See our 27 AI security terms . Data poisoning Someone corrupts the training data. In distillation, the attacker wants clean data. Licensed distillation The owner allows it, often through a paid product or an open license. 

 Where the term came from 

 The idea dates from 2016. The phrase became common in 2026. 

 The idea is 10 years old. The phrase became common in 2026. 

 2016: Researchers showed that query access alone was enough to copy models hosted by Amazon and BigML. 

 2023: A Berkeley study tested cheap copies of ChatGPT. It called them a “false promise” . 

 2024: A team pulled 1 full layer out of 2 OpenAI models for under $20. 

 January 2025: OpenAI and Microsoft reportedly looked into whether DeepSeek had trained on OpenAI outputs. 

 February 12, 2026: Google described a campaign of more than 100,000 prompts against Gemini. 

 February 23, 2026: Anthropic named DeepSeek, Moonshot AI and MiniMax . 

 September 8, 2026: The NSA, CISA and FBI named 6 China-based companies in a joint advisory. 

 December 21, 2026: The US House passed a bill with a section on distillation , 1 day after the Senate. 

 How a distillation attack works 

 Each request looks normal. The pattern shows only across many of them. 

 Here is an example we will use throughout. It is invented, but each step matches public reports. 

 A small company called Ledger sells an AI model that reads financial reports. It took 2 years of expert work to build. Customers use it through an API, which is a paid connection between programs. A rival called Carbon wants the same skill without the 2 years. 

 Get access. Carbon signs up like any customer, often under many names. Anthropic says 1 proxy network ran more than 20,000 fraudulent accounts at once. 

 Ask at scale. Carbon sends thousands of financial questions, chosen to cover the skill it wants. 

 Ask for the working, not just the answer. “Revenue fell 4%” teaches little. The steps behind it teach a method. 

 Collect and clean. Each question and answer becomes a training example. Weak answers are dropped. 

 Train the student. Carbon fine-tunes its own model on those examples. Fine-tuning means extra training on a narrow set of data. 

 Keep improving. Carbon adds reinforcement learning, where the model practices and is scored. We explain that stage in how LLMs are trained . 

 Ledger sees only paying customers asking finance questions. Each request looks normal. The pattern shows up only across many requests and accounts. 

 Why reasoning is the prize 

 A reasoning trace is the step-by-step thinking a model writes before it answers. Anthropic tested how much it is worth. It trained the same starting model on 2 versions of Claude Opus 4.8 transcripts. 

 With full reasoning, the student scored 80.4% on SWE-bench Verified , a coding test. With summaries only, it scored 71.8%. That gap of 8.6 points is Anthropic’s own measurement. 

 This is why many APIs now show a summary of the thinking instead of the real thing. 

 The main types 

 4 types copy what a model does. The last takes part of the model itself. 

 The reports describe 5 kinds of extraction. The first 4 copy behavior. The last copies part of the model itself. 

 Type What is taken Reported example Answer copying Final answers to many prompts The classic form, used in the 2023 ChatGPT imitation study Reasoning extraction The hidden thinking steps Google’s “reasoning trace coercion” case, over 100,000 prompts Judge extraction Grades that train another model Anthropic says DeepSeek used Claude as a grader for reinforcement learning Live relay Real customers’ requests, passed on in secret Anthropic says Moonshot AI and DeepSeek served some users Claude’s replies Parameter extraction Numbers from inside the model 1 layer of 2 OpenAI models , for under $20 

 Live relay is the one that touches ordinary users. A person thinks they are using model A. Their text goes to model B, and may be saved for training. 

 How big the reported campaigns are 

 Claimed campaign sizes, as reported by Anthropic. The time periods differ. 

 An exchange is 1 prompt plus 1 reply. These figures are claims by the company that was copied. No outside auditor has checked Anthropic’s totals . 

 In February 2026, Anthropic counted over 16 million exchanges and about 24,000 accounts . In September, it counted nearly 200 million across 5 campaigns . 

 Accused Period or report date Claimed size Claimed by Alibaba May to July 2026 Over 151 million exchanges, 3,500+ accounts Anthropic Moonshot AI May to July 2026 Over 23 million exchanges Anthropic MiniMax February 2026 Over 13 million exchanges Anthropic DeepSeek 14 days in July 2026 Over 12.1 million exchanges Anthropic Not named February 2026 Over 100,000 prompts Google 

 Alibaba’s share works out to about 43,000 exchanges per account. Across 92 days, that is about 470 a day for each one. That is our arithmetic, from Anthropic’s totals. 

 It is not only Chinese labs 

 The New York Times published a report on SpaceX on December 30, 2026. It says SpaceX engineers used Claude to help train Grok for more than a year. Elon Musk disputes the report. He did not deny that Claude’s answers were used, but called the amount “microscopic”. Anthropic declined to comment. 

 In April, Musk testified that xAI had “partly” distilled OpenAI’s models . Google says attempts on Gemini come from private companies all over the world . 

 Does it actually work? 

 1 estimate puts the gain at a few months. It rests on several assumptions. 

 Partly. The answer depends on what is copied and how strong the student already is. 

 Copies can look better than they are. In the 2023 Berkeley study , human raters found the imitations competitive with ChatGPT. Tests told another story. On tasks the copied data did not cover, the students closed little or none of the gap. They had learned the style, not the facts. 

 Reasoning data is stronger. Later work copies the thinking, not just the answer. That gives the student a method it can reuse. 

 The gain may be a few months, not years. A December 2026 paper compared accused Chinese labs with ByteDance, which reportedly bans distillation. It found the accused labs 2.6 to 4.5 months ahead of where their computing power would place them. 

 That is a ceiling built on assumptions, not a direct measurement. The authors admit they cannot fully separate distillation from other causes. They are least sure that ByteDance really avoided it. 

 For Carbon, this means the copy may pass a demo and still fail on unusual reports. Ledger’s hard cases are the part that copies worst. 

 How providers spot it 

 An extractor and an honest nightly job can look the same. Illustrative data. 

 No single request gives an attack away. Providers look for patterns across many of them. The US advisory and Anthropic’s February post list similar signs: 

 No quiet hours. Use runs around the clock without human variation . 

 Instant heavy use. A new account jumps straight to its limit. 

 Repeated shapes. Thousands of prompts share 1 structure. 

 Narrow focus. Nearly all traffic targets 1 valuable skill. 

 Linked accounts. Many accounts share payment details, timing or network addresses. 

 Ledger could start with its own API logs. This short script flags accounts that show at least 2 of 3 signs. It is our illustration, not a vendor tool, and the limits are examples. 

 from collections import defaultdict
from datetime import datetime, timezone

def review_queue(log, min_calls=5000, min_hours=22, min_repeat=0.6):
 """log: rows of (account, unix_time, template_id). Returns accounts to review."""
 hours, templates = defaultdict(set), defaultdict(lambda: defaultdict(int))
 for account, ts, template in log:
 hours[account].add(datetime.fromtimestamp(ts, timezone.utc).hour)
 templates[account][template] += 1

 queue = []
 for account, counts in templates.items():
 calls = sum(counts.values())
 repeat = max(counts.values()) / calls # share of the top template
 signals = [calls >= min_calls, # heavy volume
 len(hours[account]) >= min_hours, # no quiet hours
 repeat >= min_repeat] # same prompt shape
 if sum(signals) >= 2:
 queue.append((account, calls, len(hours[account]), round(repeat, 2)))
 return sorted(queue, key=lambda row: -row[1]) 

 We ran it on made-up logs with 3 accounts. It flagged the simulated extractor and ignored the office user. It also flagged an honest nightly batch job. 

 That mistake is the real lesson. Automated customers look a lot like attackers. Use a list like this to start a human review, never to ban accounts. 

 Defenses, and where they break 

 A poisoned teacher hurt the student, until the student was trained further. 

 Defense What it does Weak point Identity checks Makes fake accounts harder to open Adds friction for honest customers Rate limits Slows bulk collection Attackers spread the load across accounts Summarized reasoning Hides the full thinking Summaries can be expanded back into rough steps Extraction classifiers Block prompts that fish for hidden reasoning New tricks appear, and false alarms happen Altered answers Gives suspects weaker training data A wrong guess harms a real customer Watermarks Help trace copied text later Can suggest a link, but do not stop the copying 

 What the vendors report 

 In October 2026, Anthropic said new methods cut the reasoning data distillers collect by about 90% to 99% . It claims false alarms on fewer than 0.1% of requests. It also says it does not know how long the gains will last. 

 There is a cost to honest users. Some developers had to update their integrations. Blocked requests in certain areas are now billed. 

 What independent researchers found 

 A paper from September 2026 tested defenses in a tougher way. Most tests stop right after distillation. The authors kept training the student with reinforcement learning, as a real attacker would. 

 One defense poisons the teacher’s answers on purpose. At its strongest setting, it cut the student’s math score from 38.0% to 13.1% . After more training, the poisoned student climbed back to 34.3%. The clean one reached 40.6%. 

 So a gap of 24.9 points shrank to 6.3. The defense looked strong only because the test ended early. 

 The limits matter here too. The students had about 3 billion parameters or fewer, and the tests covered only math. The authors suggest looking for related requests across accounts, instead of changing single answers. 

 These 2 results do not clash. Anthropic measures how much data leaks out. The paper measures how good the copy gets. A provider needs to track both. 

 Is a distillation attack illegal? 

 The US bill covers a narrower set of cases than the everyday term. 

 It usually breaks a contract. Whether it breaks a law is not settled. This section is general information, not legal advice. 

 Contracts. Anthropic’s commercial terms bar customers from training competing models on Claude without approval. OpenAI and Google have similar rules. Breaking them can cost you your account. 

 Courts. No court ruling on a distillation claim had been found as of December 2026. Copyright is a weak fit, because AI outputs generally are not copyrightable . Fake accounts may raise separate computer fraud questions. 

 The new US bill. The Export Controls Modernization Act passed the House 331 to 0 on December 21, 2026. As of December 30 it was not yet law. Lawyers at Troutman expected it to take effect around January 1, 2027, without a signature. 

 Section 6 covers what it calls model extraction attacks. It is narrower than everyday use of the term: 

 It covers unauthorized, industrial-scale extraction from closed models. 

 The attacker must also get around access controls, use fake credentials or dodge a suspension. 

 Breaking terms of service alone is not enough . 

 Training that follows the owner’s terms is called a legitimate research method . 

 The Commerce Department would publish a list of attackers, who get notice and a chance to respond. 

 What people disagree about 

 The same act has 2 very different names, depending on who you ask. 

 Did it build the best Chinese models? In July 2026, White House adviser Michael Kratsios said Moonshot AI distilled Anthropic’s Fable to build Kimi K3. He shared no evidence. Outside experts doubted it , since Fable went public on July 1 and K3 arrived about 2 weeks later . 

 Is it theft or competition? Google calls it intellectual property theft . Nvidia, Microsoft, Meta and others have called distillation ordinary competition . China’s government calls the accusations groundless. 

 Is the complaint fair? Critics see irony in labs objecting after their own disputed use of other people’s work for training. 

 Should providers quietly alter answers? The US advisory suggests changing responses for suspected attackers . One analyst noted that its warning signs also describe a normal company’s AI agents . The advisory gives no false alarm rate. 

 What developers should do 

 Permission decides most cases. Get it in writing. 

 If you train models 

 Read the teacher’s terms first. Check both the license and the API terms. They can differ for the same model. 

 Prefer teachers that allow it. Use your own models, open models whose license permits it, or a vendor’s distillation product. 

 Get approval in writing if your model could compete with the teacher’s owner. 

 Record where each training example came from. You may need to prove it later. 

 Check bought datasets. They can contain another model’s answers without saying so. 

 If you sell a model 

 Google warns that the risk sits with model developers and service providers , not average users. Its example is a custom model for financial analysis. That is Ledger. 

 Write the rule down. State in your terms that outputs may not train competing models. 

 Return less. Don’t expose full reasoning or probability scores unless customers need them. 

 Set limits per customer, not per key. An agent gateway can do this. See our comparison of 13 gateways . 

 Look across accounts. Group traffic by payment, network and prompt shape. 

 Let a person decide. Contact the customer before you cut them off. 

 If you use AI through a reseller 

 Very cheap access to a top model is a warning sign. You may get a different model than the one you paid for. Your prompts may also be stored. Don’t send private data through a service you can’t identify. 

 FAQ 

 What is a distillation attack in simple words? 

 It is copying an AI model without permission. Someone asks it many questions, then trains another model on the answers. 

 Is all distillation an attack? 

 No. Labs distill their own models to make smaller, cheaper ones. It becomes an attack when it breaks the owner’s rules. 

 What is the difference between distillation and model extraction? 

 Many vendors use them as synonyms. Strictly, distillation trains a new model on outputs. Extraction can also mean recovering parts of the original model. 

 Can a distillation attack copy a model exactly? 

 Not from answers alone. The student is a different model that behaves in similar ways on the topics it saw. 

 How many prompts does it take? 

 There is no fixed number. Reported campaigns range from about 100,000 prompts to more than 151 million exchanges. 

 Does a distillation attack steal user data? 

 Usually not. Google says the risk typically falls on model developers, not average users. Live relay is the exception, because real users’ prompts are passed to another company. 

 Can I use ChatGPT, Claude or Gemini outputs to train my own model? 

 Check the current terms. They generally bar training models that compete with the provider. Ask for approval if you are unsure. 

 Sources 

 Pages were read on December 31, 2026. The advisory’s own page did not load, so we used search extracts and news coverage of it. 

 Google Threat Intelligence Group, AI Threat Tracker , February 12, 2026 

 Anthropic, Detecting and preventing distillation attacks , February 23, 2026 

 Anthropic, Distillation defenses , October 12, 2026 

 NSA, CISA and FBI, Advisory AA26-251A , September 8, 2026 

 Javaheri et al., Distillation Defenses Easily Break After Reinforcement Learning , September 2026 

 Distillation, Organizational Weakness, and the Lag of Chinese AI Developers , December 2026 

 Carlini et al., Stealing Part of a Production Language Model , March 2024 

 Gudibande et al., The False Promise of Imitating Proprietary LLMs , May 2023 

 Tramèr et al., Stealing Machine Learning Models via Prediction APIs , September 2016 

 The Next Web on SpaceX, Claude and Grok , December 30, 2026 

 Troutman Pepper Locke on the Export Controls Modernization Act , December 2026 
 
 The post What Is a Distillation Attack? How It Works and Defenses appeared first on MarkTechPost .
