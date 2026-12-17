---
id: "fbce9278e9b0ce87"
title: "Google launches new Gemini Titanium cyber model – and a ‘stricter’ tier for access"
url: "https://zdnet.com/innovation/google-gemini-titanium-model-cybersecurity"
link: "https://zdnet.com/innovation/google-gemini-titanium-model-cybersecurity"
source: "ZDNet"
domain: "zdnet.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-16T16:04:42Z"
published_date: "2026-12-16"
collected_at: "2026-12-17T13:03:29Z"
authors: ["Radhika Rajkumar"]
language: "en"
summary: "DeepMind researchers also spoke a bit more to the companies use of recursive self-improvement."
tags: ["Artificial Intelligence"]
orgs: ["Google", "OpenAI", "Anthropic", "Microsoft", "Mistral"]
topics: ["models & research", "products & launches", "agents & coding"]
content_source: "fulltext"
word_count: 1485
paywalled: false
image: "https://www.zdnet.com/wp-content/uploads/sites/3/image-13.png"
discussion_url: null
score: null
comments: null
community: null
---

# Google launches new Gemini Titanium cyber model – and a ‘stricter’ tier for access

ZDNet · Radhika Rajkumar · 2026-12-16

ZDNET’s power user brief
- Gemini Titanium is a new restricted-access cybersecurity model.
- Google created a new partner tier in its Fairwind testing program for the model.
- DeepMind said its approach to RSI keeps agents “under complete human supervision.”
Google’s model release kick continued on Wednesday with Gemini Titanium, a new cybersecurity-specific frontier model that beats Gemini 4 Neon, released a month ago, on certain benchmarks. But you won’t get to try it, as it won’t be released to the public for general use.
Google said it’s using Titanium internally, and that the model helped its Chrome security team find “5x more verified vulnerabilities than competing models in its class.” Beyond securing software, the model is also designed to red-team AI systems.
The company also let some testers use Titanium over a two-day period.
More from ZDNET
“What was going to be a routine testing session resulted in them discovering and reporting more than 100 zero-days on critical systems across the internet using Titanium,” Google said in the release. “All findings are going through responsible disclosure.”
Only members of Fairwind Beacon, a new tier of Google DeepMind’s Fairwind early-access cybersecurity program also announced Wednesday, can access Titanium. It includes only “approved critical infrastructure operators, allied governments, and authorized red-team and security research providers” that meet new criteria, Google said.
Benchmarks (and how to read them)
Google said Titanium scored a 99.2% success rate on the Vals Index SRE Bench benchmark, which measures how well a model can reverse-engineer “real-world binaries,” or software that isn’t legible to analysts because they don’t have the source code for it. This matters because being able to recreate software lets cybersecurity experts inspect targeted systems and malicious code alike.
Also: 81 US agencies hit by AI hack exploiting Microsoft vulnerability – what we know
OpenAI’s GPT-6.3 Astra currently leads SRE Bench with a score of 82.06%, followed by GPT-6 Astra at 56.87% and GPT-6.1 Sol at 50.76%. Titanium’s 99.2% score would override the GPT-6 model family’s dominance entirely, and give Google models a more even edge in the benchmark’s top tier.
In a briefing, Raluca Ada Popa, who leads Gemini security at DeepMind, said Titanium “solves 40% more of the challenges than Neon does,” and that Google’s Chrome team produced higher-quality patches with Titanium in 97% of cases. The new model modestly outperforms Anthropic’s Claude Fable 5.2 on CWE-bench v2, specifically for patching vulnerabilities.
Take benchmark scores with a grain of salt. They’re often the result of testing environment conditions that don’t always hold up in practice, and they primarily serve a marketing purpose, especially in a model’s first few days. Plus, models are known for finding loopholes. Ultimately, cybersecurity professionals will determine in practice how well Titanium meets their needs.
Also: Anthropic vs. OpenAI: Which actually takes AI safety more seriously?
Still, the progress would build on Google’s recent sharp uptick in performance, thanks to the Gemini 4 model family. At the end of November, OpenRouter users spent more on Google models than Anthropic ones for the first time. The company also told the press on Tuesday that about a third of paid Gemini 4 developer projects use more than one model, suggesting Neon isn’t the only driver of growth.
What testers say
Early users cite strong performance. In the release, Menlo Security Field CTO Aviv Grafi said, “Titanium matched frontier security depth at a fraction of the latency” in their evaluations, “reliably completing complex autonomous agent loops end-to-end without fabricating technical claims.”
Chainguard CEO Dan Lorenc said, “Titanium is the best model we’ve tried with Chainguard Harness on every dimension from cost to speed to depth of results,” adding that “we all now have a lot more bugs to fix in everything we’ve scanned, even in the things the world has spent the last few months hammering with the best models.” Several security researchers and bug bounty hunters Google quoted agreed.
Also: Inside Google’s faster Chrome patch strategy to block AI attacks on your browser
Scan for Good, a security initiative Google DeepMind launched with Wiz in September, is using Titanium to scan code at no cost for under-resourced organizations.
“We’re prioritizing municipalities, hospitals, utilities, universities, non-profits, and open-source maintainers that operate vital systems, but may lack the large internal security teams to do this otherwise,” Ada Popa said in the briefing.
“With Titanium, in 10 hours, [Wiz] found a bunch more things that Neon didn’t manage to find,” Ada Popa added, noting testers had also reported efficiency gains with Titanium, saying the model made 40% fewer tool calls and used 16% fewer tokens.
Restricted access
“There are no plans right now for [Titanium] to launch as the mainstream Gemini model,” Ada Popa said in the briefing. Google said Fairwind Beacon has “stricter” standards for security partners. Ada Popa added that partners in the Beacon tier need “additional vetting and security controls beyond our core program.”
Fairwind partners currently include Crowdstrike, Palo Alto Networks, Snowflake, Accenture, and others.
Also: The NSA’s urgent post-quantum cryptography warning, explained – simply
“Broader enterprise reach will come through security agents built with Titanium: Wiz’s Red Agent (in Private Preview) and Wiz’s Scan for Good (which scans critical infrastructure at no cost), as well as CodeMender (available to approved Fairwind Beacon partners in the coming weeks and already used internally at Google),” the company said.
Since Anthropic released Mythos via Project Glasswing this spring, most frontier labs, including OpenAI, Mistral, and Microsoft have released new models to small groups of testers first, either before or in place of a wider public rollout. Parts of the US government, including the NSA, have reportedly been slowing model rollouts behind the scenes and working with AI companies directly due to mounting cybersecurity incidents and fears around how capable new models are.
An update on RSI
Recursive self-improvement (RSI) has been a central concern for AI safety advocates and leaders themselves, including Anthropic CEO Dario Amodei. In basic terms, RSI refers to the ability of certain AI models to update and improve themselves as well as build more advanced models on their own, without human intervention. But some experts fear a scenario in which RSI means humans lose control and oversight of AI systems and how they work.
Also: Anthropic vs. OpenAI: Which actually takes AI safety more seriously?
DeepMind’s new senior vice president, Koray Kavukcuoglu, recently attributed the success of the Gemini 4 models to RSI. Many labs and researchers have talked a big game about RSI’s eventual arrival, but few have actually claimed it’s at work in development yet. When OpenAI released its highly anticipated Astra model in September, it didn’t explicitly credit RSI with the model’s capabilities, though OpenAI VP of research Aidan Clark did say that Astra’s training was the first to be significantly supported by other models.
“When I hear the word RSI, there can be a connotation in which the agents are running completely independently without any human supervision. But that’s not actually what’s happening inside Gemini and in GDM,” Melvin Johnson, who oversees post-training at DeepMind, said during the briefing when asked about the RSI claims. “We have agents under complete human supervision, and the agents aid us in getting what we want much faster.”
He added that “there are examples where the agents are actually running the experiments and the jobs, but the humans are coming up with the ideas,” which lets DeepMind move faster, “because it gives the humans time to think about what experiments to run, how to orchestrate the agents, what loops to think about.” 
According to Johnson, that isn’t at the expense of safety.
Also: Agents used 24x more tokens than us in 2026 – and 9 other ‘State of AI’ findings
“We’re very careful. We think about RSI with our frontier safety framework in mind, where we specifically look for certain capability jumps in machine learning R&D and loss of control. So we’re doing it very intentionally,” he added.
Differing RSI claims and worries across the AI industry, then, might be definition-dependent. As another data point, Scale Labs recently released RSI Bench, a new benchmark measuring how much models could actually help develop their more advanced successors. The best models, led by OpenAI’s GPT-6.2 Astra, only advanced the baseline on the benchmark’s tasks by 29.7%. Anthropic’s Fable 5.2 did so by 27.4%.
The bottom line for power users
While you won’t be able to test Titanium for yourself, its abilities (according to Google) suggest the company will continue releasing impressive public models. In the meantime, the Gemini 4 model family appears to be popular among developers.
“It feels like with Gemini 4, we’re sort of in this new era of coding,” Logan Kilpatrick, who leads developer products for Google AI Studio, said during the briefing. “I think we used to treat coding as this specialized vertical, and I think we’re seeing it now sort of as this horizontal capability that’s accelerating everything.”
