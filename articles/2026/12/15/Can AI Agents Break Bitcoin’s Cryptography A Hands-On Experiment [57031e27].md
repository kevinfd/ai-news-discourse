---
id: "57031e27a70549cc"
title: "Can AI Agents Break Bitcoin’s Cryptography? A Hands-On Experiment"
url: "https://kdnuggets.com/can-ai-agents-break-bitcoins-cryptography-a-hands-on-experiment"
link: "https://kdnuggets.com/can-ai-agents-break-bitcoins-cryptography-a-hands-on-experiment"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-15T13:00:00Z"
published_date: "2026-12-15"
collected_at: "2026-12-15T13:04:41Z"
authors: ["Abid Ali Awan"]
language: "en"
summary: "I launched three independent AI agents to solve a miniature version of Bitcoin's cryptographic problem and explored what their results mean for the future of Bitcoin."
tags: []
orgs: ["OpenAI", "Anthropic"]
topics: ["agents & coding", "models & research", "products & launches"]
content_source: "fulltext"
word_count: 1657
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/awan_ai_agents_break_bitcoin_cryptography_handson_experiment_2.png"
discussion_url: null
score: null
comments: null
community: null
---

# Can AI Agents Break Bitcoin’s Cryptography? A Hands-On Experiment

KDnuggets · Abid Ali Awan · 2026-12-15

Can AI Agents Break Bitcoin’s Cryptography? A Hands-On Experiment
I launched three independent AI agents to solve a miniature version of Bitcoin's cryptographic problem and explored what their results mean for the future of Bitcoin.
With recent developments in AI-assisted cryptanalysis and quantum computing, there has been growing concern about the future of Bitcoin's security. Both OpenAI and Anthropic have reported advances in AI-assisted cryptographic research, raising an interesting question: could AI agents eventually discover a way to break Bitcoin's cryptography?
Instead of just reading research papers and making predictions, I wanted to conduct a small experiment myself.
I launched three independent Codex subagents, gave them the same public key from a miniature elliptic curve, and asked them to recover its private key without brute force. Each agent was responsible for researching, developing, and testing its own mathematical solution.
In this article, we will look at how I set up the experiment, the algorithms the agents discovered, their performance, and what these results tell us about Bitcoin's future.
Understanding the Cryptographic Challenge
Bitcoin uses elliptic-curve cryptography, specifically a curve known as secp256k1, to generate public keys from private keys. A Bitcoin private key can be represented as a 64-character hexadecimal string, while a compressed public key contains 66 hexadecimal characters.
Generating a public key from a private key is relatively easy. However, reversing this process is computationally difficult. This is known as the elliptic-curve discrete logarithm problem.
For this experiment, I used an existing educational challenge from Cryptography Explorables. It demonstrates the same underlying mathematical problem using a much smaller elliptic curve.
The objective was to see whether three independent AI agents could recover the private key from a given public key using mathematical algorithms rather than brute force.
We started with a 7-bit synthetic curve containing 103 points, where the public point (24, 30) corresponds to the private key 77. In hexadecimal, these can be represented as 0218 (using an analogous compressed encoding) and 4D, respectively.
To make the experiment more challenging, we gradually increased the group size across five additional synthetic curves, reaching 262,337 points (19 bits).
Although this is still significantly smaller than Bitcoin's 256-bit elliptic-curve group, it provides a good starting point for exploring AI-assisted cryptanalysis and comparing how different mathematical algorithms scale.
Setting Up the Multi-Agent Experiment
Instead of relying on a single coding agent, I decided to start with three Codex subagents working in parallel. The idea was to explore a wider range of mathematical approaches, with each agent independently coming up with its own solution.
Each subagent worked in a separate Git worktree, allowing it to research, implement, and test its ideas without interfering with the others. Codex acted as the manager agent, verifying the solutions, comparing their performance, documenting failed attempts, and combining the findings into a standalone Jupyter Notebook.
You don't have to limit yourself to three agents. I chose this number because I had a limited Codex usage allowance and didn't want to exhaust it during my experiments.
If you have a higher usage allowance, such as a ChatGPT Pro plan, you could experiment with nine agents and introduce a hierarchical structure. For example, divide nine research agents into three teams, each supervised by its own manager agent. A lead manager can then review the findings from all three teams and combine their strongest ideas into a final solution.
It's a bit like a company's R&D department, with several teams attacking the same problem in different ways.
Prompt:
Launch three independent Codex subagents in parallel, each in a separate Git worktree, to solve the same synthetic elliptic-curve challenge from https://cryptography.gundy.dev/public-keys/elliptic-curves/.
The objective is to recover a synthetic private key from its public key without brute force, simulating the mathematical problem behind Bitcoin's cryptography.
Each subagent must investigate the problem from a different mathematical perspective, independently research existing methods, select tools, and implement and test its solution without sharing findings.
Act as the manager agent to independently verify and compare correctness, execution time, computational complexity, scalability, and originality. Document failed approaches as well.
Create a standalone Jupyter Notebook with sequential code cells, simple explanations, and actual outputs. Keep all code inside the notebook.
Provide a research-backed conclusion on whether future AI agents could break Bitcoin's cryptography.
Create a README and publish the tested project on GitHub using gh after my approval.
Restrict all experiments to synthetic educational curves, not real Bitcoin wallets or third-party keys.
I intentionally avoided assigning specific algorithms to the agents. I wanted to see what approaches they would discover on their own.
Within the same session, Codex launched the three subagents, prepared an independent mathematical verification process, and started building a benchmark to compare their solutions.
All three agents successfully recovered the synthetic private key. While this does not demonstrate that Bitcoin's cryptography can be broken, what interested me more was the diversity of their approaches and how they dealt with unsuccessful attempts.
How the Three Agents Solved the Problem
Interestingly, all three agents selected different mathematical algorithms and successfully recovered the same private key.
Agent 1: Baby-Step Giant-Step
The first agent selected baby-step giant-step, an established algorithm for solving discrete logarithm problems.
It reduces the amount of computational work by dividing the problem into smaller mathematical searches. The trade-off is that it requires additional memory to store intermediate results.
This approach turned out to be the fastest across all tested curve sizes.
Agent 2: Pollard's Rho
The second agent selected Pollard's rho, a probabilistic algorithm that relies on mathematical collisions.
One of its biggest advantages is its low memory requirement. However, not every collision produces a useful result, which means the algorithm may need to retry.
The agent encountered one such unproductive collision during the experiment and documented how its implementation handled the failure.
Agent 3: Pollard's Kangaroo
The third agent selected Pollard's kangaroo, an algorithm designed for discrete logarithm problems where the unknown value lies within a known interval.
The initial implementation encountered difficulties on larger synthetic curves. After revising its approach, the agent successfully completed the benchmark.
None of these algorithms were newly invented by the agents. However, the agents independently researched, implemented, tested, and refined their solutions.
Comparing the Results
All three agents successfully recovered the synthetic private key 77. To ensure the solutions were correct, the manager agent independently verified all 10,609 point-addition pairs and tested each algorithm against all 102 possible nonzero private keys on the original curve.
Next, to understand how these algorithms scale, the manager agent introduced five additional synthetic curves, with the largest containing 262,337 points.
Each algorithm was tested on 16 cases per curve, resulting in 96 successful recoveries per algorithm.
As we can see in the graph below, baby-step giant-step consistently outperformed the other two algorithms as the group size increased.
On the largest curve, baby-step giant-step recovered the private key in just 1.02 milliseconds, followed by Pollard's rho at 2.99 milliseconds and Pollard's kangaroo at 3.90 milliseconds. However, Pollard's rho has the advantage of requiring constant point storage, making it more memory-efficient.
What I also liked about this experiment was that the agents documented their failed attempts, investigated what went wrong, and improved their implementations rather than simply reporting successful results.
Although all three algorithms successfully completed the experiment, none represented a new mathematical breakthrough. Our largest synthetic group was only 19 bits, while Bitcoin uses a 256-bit elliptic-curve group. That's a gap of more than 230 bits between our toy challenge and the real thing.
After completing the experiment, Codex combined all three implementations, mathematical explanations, verification tests, and benchmark results into a standalone Jupyter Notebook. It also executed the entire notebook to verify the results.
You can check out the Jupyter Notebook and reproduce the experiment yourself.
Can AI Agents Actually Break Bitcoin?
Despite the successful experiment, we are nowhere near demonstrating a practical break of Bitcoin's cryptography.
Bitcoin's elliptic-curve group contains roughly \( 2^{256} \) points. Generic classical algorithms for solving its discrete logarithm problem require approximately \( 2^{128} \) mathematical operations.
For comparison, the largest curve in our experiment contained only 262,337 points.
Simply launching more AI agents or using faster hardware does not eliminate this computational barrier. A fundamentally better mathematical algorithm would be required.
Recent cryptographic research from OpenAI and Anthropic suggests that AI could contribute to discovering weaknesses in existing cryptographic systems. However, the public findings reviewed for this experiment do not establish a practical classical attack against Bitcoin's secp256k1 curve.
Quantum computing presents a different challenge. Shor's algorithm could theoretically solve the underlying mathematical problem on a sufficiently powerful, fault-tolerant quantum computer.
The distinction is that theoretical feasibility does not mean the required hardware exists today.
Final Thoughts
This experiment made me wonder what would happen if we launched hundreds or even thousands of AI research agents instead of just three.
OpenAI has already experimented with this approach. In September 2026, it used a multi-agent system to tackle Millennium Prize Problems, with approximately 10,000 agents working together to resolve the Navier–Stokes problem in just 88 hours.
Could a similar approach lead to the discovery of a new algorithm capable of breaking the cryptography behind Bitcoin? It is certainly possible. However, no such practical attack has been publicly demonstrated, and solving a small educational challenge is very different from breaking real-world cryptography.
With AI-assisted mathematical research and quantum computing advancing rapidly, I think we should take these threats seriously. Rather than assuming our current cryptography will remain secure over the next ten years, we need to build cryptographically agile systems that can adapt as new threats emerge.
 
Abid Ali Awan (@1abidaliawan) is a certified data scientist professional who loves building machine learning models. Currently, he is focusing on content creation and writing technical blogs on machine learning and data science technologies. Abid holds a Master's degree in technology management and a bachelor's degree in telecommunication engineering. His vision is to build an AI product using a graph neural network for students struggling with mental illness.
