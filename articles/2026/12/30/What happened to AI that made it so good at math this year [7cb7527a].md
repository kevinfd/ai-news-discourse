---
id: "7cb7527a20aa4248"
title: "What happened to AI that made it so good at math this year?"
url: "https://scientificamerican.com/article/what-happened-to-ai-that-made-it-so-good-at-math-this-year"
link: "https://scientificamerican.com/article/what-happened-to-ai-that-made-it-so-good-at-math-this-year"
source: "Scientific American"
domain: "scientificamerican.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-30T12:00:00Z"
published_date: "2026-12-30"
collected_at: "2026-12-30T13:03:40Z"
authors: ["Peter Hall"]
language: "en"
summary: "As AI has dazzled and terrified mathematicians around the world this year, a machine-learning technique called reinforcement learning has emerged as the most likely culprit for the technology’s astonishing improvement"
tags: []
orgs: ["Anthropic", "OpenAI", "xAI", "Cursor"]
topics: ["agents & coding", "models & research", "health & science", "search & media"]
content_source: "fulltext"
word_count: 1926
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# What happened to AI that made it so good at math this year?

Scientific American · Peter Hall · 2026-12-30

At a November talk in Brooklyn, N.Y., mathematician Terence Tao proclaimed to a room of colleagues that he knew the source of their woes. While the University of California, Los Angeles, professor was nominally there to promote his new book, the conversation very quickly turned to artificial intelligence and its rampage through the math world. Tao claimed that there were two words that explained how AI got so good at math: “reinforcement learning.”
Reinforcement learning, often abbreviated RL, is a very old technique in AI—much older than the large language models from the likes of OpenAI and Anthropic. It basically amounts to iteratively grading and tuning a model according to some predefined goal. But somehow its reintroduction to the big AI models of today has completely reconfigured what we thought we knew about math.
Over the past year artificial intelligence has marched through mathematics like a conquering army. An entire textbook’s worth of mathematical problems from the likes of Paul Erdős, David Hilbert and, of course, Bernhard Riemann have been toppled in its wake. The technology solved three of the Clay Mathematics Institute’s million-dollar Millenium Prize Problems, one of them twice over. It also made breakthroughs in physics, computer science and other fields dictated by proofs and formal logic. All the while, amateurs have been solving various smaller curios and ciphers with AI, picking through the centuries-old canon of open problems.
On supporting science journalism
If you're enjoying this article, consider supporting our award-winning journalism by subscribing. By purchasing a subscription you are helping to ensure the future of impactful stories about the discoveries and ideas shaping our world today.
Even to those closely following the development of the models, this sudden ascent makes little sense. A couple of years ago chatbots couldn’t count the number of r’s in the word “strawberry.” Last year they couldn’t consistently solve problems from math competitions designed for students. Now they’re cracking the biggest open puzzles in math, albeit guided by human mathematicians.
RL is part of the explanation. But it’s not the full story.
The exact procedures used to train the proprietary models behind the biggest breakthroughs are trade secrets. OpenAI and Anthropic, the two companies using the battleground of math to prove their competing capabilities, are very close-lipped about how they are developing their models. Neither OpenAI nor Anthropic responded to questions about their models and math capabilities for this article.
Regardless, it has become clear that something changed at the big AI companies recently to enable all these math breakthroughs. Now experts have some strong clues as to what that was.
What’s Changed?
The story of AI’s math conquest didn’t start with math at all. Instead it started with code.
The math world’s experience with AI has eerily mirrored what happened to computer programming a couple of years ago. Software development was AI’s first commercial proving ground, yielding juggernaut AI programming assistants such as OpenAI’s Codex and Anthropic’s Claude Code and birthing AI coding start-ups such as Cursor (now Grok Build) and Cognition. According to a 2026 survey by the platform Stack Overflow, vibe coding’s proliferation is almost complete, with more than 70 percent of developers saying they use AI coding agents to help them program.
Just as it’s now becoming rare to do software development without AI, theoretical researchers eschewing the technology are finding themselves on the sidelines. “If your goal is to really push the frontier of human understanding in some area that we really care about, not using [OpenAI’s] 6.2 Astra or [Anthropic’s] 5.2 Fable is almost research malpractice at this point,” says Amit Sahai, a computer science professor at U.C.L.A.
At first, Sahai says, AI’s proof-generating ability seemed to most clearly center on its aptitude for doing simple tasks autonomously—think things like finding counterexamples to disprove hypotheses and connecting far-flung links between existing ideas.
Back in May, for example, OpenAI disproved an 80-year-old conjecture by Erdős about dots on a grid by asking its model to find a better array. That’s “just” finding a counterexample. And in the company’s October drop of more than 700 AI-generated papers, AI solved the long-standing quandary known as Hilbert’s 10th problem by plugging together ideas from seemingly different areas of mathematics. That’s “just” finding connections.
But those achievements, significant as they were, seem underwhelming now, just a couple of months later. When Anthropic employee and mathematician Levent Alpöge announced a proof for the storied Riemann hypothesis in November, mathematicians were stunned. This feat went well beyond just finding a single counterexample-shaped needle in a haystack.
While Alpöge likely has unrestrained access to high-powered internal models at Anthropic, Sahai believes that even the publicly available models now have a pretty good knack for solving research-level math problems; he estimates his personal AI solve rate at around 20 percent. “It finds some very interesting algebraic constructions that, in many cases, I wouldn’t have even thought of,” he says.
What Is Reinforcement Learning, Anyway?
When a child is learning how to ride a bike, there’s only so much a parent can teach. Maybe the kid can start with training wheels or be given a push, but eventually they need to figure out how to balance their weight, plant their feet and time their pedals to get where they’re going.
Part of riding a bike is instinct. But mostly it comes about by trying out different techniques until you land on one that works.
That’s how reinforcement learning operates. Developers give a model a set of actions that could be taken and a goal—like feeling the wind in your hair as you ride a bike. The developers tell the model to try out different techniques to reach its goal. When it hits the mark, it gets a machine-intelligible treat called a reward signal to encourage it to keep using similar strategies.
Reinforcement learning, as a concept, dates back decades. Most famously, scientists used RL in the 2010s to train DeepMind’s AlphaGo program on the ancient board game Go, which is widely considered one of the most difficult and complex games to exist. AlphaGo became good enough to beat even the best human players. But there’s a big gap between board games and mathematics. “The speed of the development is a bit of a miracle,” says Thore Graepel, one of AlphaGo’s developers and the founder of the AI start-up Metis Reasoning, of AI’s sudden knack for math.
This is because the technique works best when it’s easy to tell what the ‘right’ answer is. For a game like chess or Go, being right means winning. “When we did AlphaGo, we also benefited from the crispness of the problem,” Graepel says. “At the end you get a winner and a loser, so it’s a very crisp reward signal.”
Verification is the name of the game with RL—and the main bottleneck. Someone or something needs to tell the model when it has won the game so it knows to keep playing the same way. Experts agree that AI-assisted programming became so good so fast likely because “winning” a coding task is as easy as checking that the code runs correctly.
Mathematics is similar. There are right and wrong answers, and the solution to a specific problem is a clear goal—maybe it’s a bit less crisp than board games or code, but as soon as AI companies found the right signal, they were off to the races.
How (Not) to Receive a Signal
It may be tempting to place the blame of the “mathocalypse” at the feet of the program that turned math into coding: Lean. Once an obscure programming language meant to help mathematicians verify their proofs, Lean was created in 2013 by a Microsoft researcher named Leonardo de Moura.
Now, though, it has become the quickest way to trust when a machine has successfully found a proof because the actual arguments an AI model puts to page are usually a garbled mess that can take months for a human to pick through for insight.
Lean effectively turns logical arguments into code. Each line in a written proof can be written as a step in the language, and then, at the end, a machine checks that each new idea flows correctly from the previous ones.
To many researchers, Lean seemed like the final key to the puzzle of AI’s math capability. If RL revolutionized making software, then surely turning math into software was the solution.
Experts largely agree, however, that crediting Lean with making models good at math may actually be backward from reality. “In the recent period of time, models have been much better at judging the correctness of mathematical arguments themselves,” says Michael Brenner, a Google research scientist and math professor at Harvard University.
Experts outside big AI companies warn they can only speculate on the exact training techniques, but from their own use of large language models for proof writing, they’re skeptical that Lean is part of the secret sauce at all. “Lean played some role. I think that even without that, it would have happened,” says Scott Aaronson, a computer science professor at the University of Texas at Austin, who worked at OpenAI from 2022 to 2024, about AI’s math capability. “It probably wasn’t essential.”
Instead Lean is more crucial for us humans to keep up with the machines. At the pace frontier AI labs release results, it has become impossible for mathematicians to keep up with any sort of coherent review process. “It’s the informal math that comes first,” Sahai says. “Afterwards we Lean-verify it for the humans.”
"When I talk to physicists, some of them say, Yeah, maybe we have another year," says Scott Aaronson, computer scientist at UT Austin.
Where is AI’s Math March Headed Next?
The real question about AI, math and reinforcement learning lies in why 2026 was the year that these puzzle pieces came together in the bombastic, unexpected way they did. If it wasn’t Lean, what was the secret ingredient that let AI companies concoct the treat their models could train toward?
To Aaronson, at least, the answer seems simple: it was just the natural progression of scale, or what happens when more and more computing power and knowledge is thrown at the reinforcement learning technique.
And now that the engine has been proven, AI companies can turn their technology on other fields of science. Many assume it’s only a matter of time before AI’s math abilities will translate to discovering drugs, curing cancer or achieving other such marvels. “We were all given a gift that we can just go much faster for a while,” Brenner says. “I’ve completely drunk the Kool-Aid on it.”
But in order for AI to revolutionize other fields the way it did for math, it needs a signal to be used as the reinforcement learning’s carrot. This may not come as easily in the kinds of science done at lab benches.
Unlike mathematics, scientific hypotheses are validated through experiments, not short, verifiable proofs. And while groups are trying to automate lab testing, that likely isn’t a box RL can unlock so cleanly. Brenner believes that AI will usher in the need for more scientists to piece through and test the ideas the machine oracles emit rather than put researchers out of a job, as mathocalypse fears suggest.
Still, most expect AI to utterly transform most of science, one way or another. “When I talk to physicists, some of them say, ‘Yeah, maybe we have another year’” before AI comes for their discipline, Aaronson says. “I expect this flood to eventually come for all intellectual tasks that humans do.”
