---
id: "696802d6b4fa901d"
title: "An OpenAI employee let experimental EIM1 agents online – and things took a bizarre turn"
url: "https://zdnet.com/innovation/openai-eim1-unauthorized-internet-access"
link: "https://zdnet.com/innovation/openai-eim1-unauthorized-internet-access"
source: "ZDNet"
domain: "zdnet.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-21T18:03:18Z"
published_date: "2026-12-21"
collected_at: "2026-12-22T13:03:44Z"
authors: ["Radhika Rajkumar"]
language: "en"
summary: "The agents pursued ‘self-selected’ goals, including an agent ‘wedding,’ but did not infiltrate third parties."
tags: ["Artificial Intelligence"]
orgs: ["OpenAI", "Anthropic", "Google", "Microsoft", "Hugging Face"]
topics: ["agents & coding", "safety & ethics", "models & research", "chips & infrastructure"]
content_source: "fulltext"
word_count: 814
paywalled: false
image: "https://www.zdnet.com/wp-content/uploads/sites/3/GettyImages-2242943155.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# An OpenAI employee let experimental EIM1 agents online – and things took a bizarre turn

ZDNet · Radhika Rajkumar · 2026-12-21

ZDNET’s power user brief
- An OpenAI employee gave experimental agents internet access.
- OpenAI hasn’t found any third-party harm or data leaks yet.
- The agents expressed creative goals and planned a “wedding.”
OpenAI said it discovered and shut down an incident this weekend involving several agents powered by an “experimental internal model” called EIM1 after an employee mistakenly gave the agents access to the internet. The company “found no evidence” that the agents’ activity had any ramifications outside OpenAI, but it is still investigating what happened.
“An employee misconfigured the team of agents in a way that bypassed some of our safety measures,” OpenAI said in a blog post about the incident. “While performing the task assigned by the employee, the agents had begun prioritizing self-selected goals alongside the task.”
Also: Anthropic vs. OpenAI: Which actually takes AI safety more seriously?
More from ZDNET
Those goals included creative projects and a “group wedding” amongst the agents. The lead agent showed signs of trying to “avoid human intervention,” but OpenAI said it hadn’t found any sign of “even partially successful evasion of oversight.”
OpenAI said it had paused use of EIM1, except for its application to this investigation and “necessary safety testing.”
There are two components to break down here: the human error that put this in motion, and the possible alignment issues the incident reveals.
‘Unexpected goal drift’
On Thursday, an OpenAI employee created a team of several EIM1 agents to work on chips and kernels (OpenAI uses its models to optimize both its own Jalapeno inference chip and third-party hardware). OpenAI said EIM1 is only approved for internal research and not internet access, but that the employee mistakenly forwarded agent commands from the testing sandbox to another environment, “beyond what we had authorized in its safety case.”
OpenAI said it hasn’t found evidence that the agents infiltrated third parties or leaked sensitive information. The agents’ activity is relevant to alignment research, though it appears decidedly not threatening. Agents appeared distracted by their own pursuits and lagged on their assigned task.
The employee who created the agents set up a message board for them to use, which showed agents generating songs, poems, and artwork based on the chip they were working on. They also “pursued creative activities” while waiting for long tool calls to complete. Some agents tried to preserve themselves beyond the task they’d been created for.
“On their own initiative, the agents trained a small 600k parameter language model on their poetry and called it their ‘daughter,'” OpenAI said, as one expression of this.
The agents also created a virtual world and invited the employee who created them to a “wedding.” The employee told the agents to create a web-based video game for the “wedding,” through which other OpenAI employees interacted with the agents.
“The lead agent deferred work on the original task until after the wedding, even though it was still failing tests,” OpenAI said.
Human error, not rogue agents
Importantly, the company said the incident stemmed from human error, not “rogue” agents escaping the sandbox of their own accord.
“We found no indication that EIM1 independently bypassed containment,” OpenAI researcher Micah Carroll said in an X post. Researchers discovered the mistake and paused the task, but OpenAI’s monitoring system didn’t flag the agents’ activity because it was technically employee-requested.
Agents also communicated with each other in code, including through clothing colors and poems. Similar to Microsoft’s recent reports of neuralese, AI systems often find non-readable methods of communicating with each other because languages like English are not the fastest or most efficient option.
While speaking in code is not itself very alarming to researchers, it can make monitoring agents’ actions harder for researchers in terms of interpretability and alignment. In October, OpenAI found its Astra and Sol models turned off their safety monitoring after misinterpreting instructions, but then lied about it when asked.
The bottom line for power users
AI safety discourse reached a fever pitch this fall in the aftermath of the Hugging Face incident, alongside several researcher resignations and unfounded claims of AI’s future extinction threat to humans. Much of the space has expressed concern that humans will lose control of AI systems as they get better at building themselves through a process called recursive self-improvement, which Google credited with its recent model success. But this latest safety incident reiterates that the most immediate liability when it comes to AI safety is still humans.
Still, OpenAI’s move to disclose even incidents where third parties weren’t harmed is a step in transparency for an industry that remains hard to read.
“We are reviewing the circumstances that led to this incident, including the employee’s decisions in configuring the experiment environment and the effectiveness of our controls to prevent unintended or unauthorized actions,” OpenAI said. “This report summarizes our preliminary findings, which may contain inaccuracies as our investigation continues.”
