---
id: "6ae8b431348bd956"
title: "The psychological operation of sentient artificial intelligence"
url: "https://sk500.online/tech/the-psychological-operation-of-sentient-artificial-intelligence"
link: "https://sk500.online/tech/the-psychological-operation-of-sentient-artificial-intelligence"
source: "sk500.online"
domain: "sk500.online"
source_type: "community"
collector: "hackernews"
date: "2026-12-21T14:47:59Z"
published_date: "2026-12-21"
collected_at: "2026-12-22T13:03:44Z"
authors: ["airhangerf15"]
language: "en"
summary: "The Psychological Operation of Sentient Artificial Intelligence\nIn 2022, Blake Lemoine was a Google software engineer who claimed that their LaMDA (Language Model for Dualogue Applications) was sentient1. This was in the early days of the large language model (LLM) era, not long after OpenAI had released ChatGPT-3 to the world. Lemoine reportedly sought an attorney to represent the model and was…"
tags: []
orgs: ["Google", "OpenAI"]
topics: ["models & research", "search & media"]
content_source: "fulltext"
word_count: 3215
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50991354"
score: 34
comments: 78
community: "Hacker News"
---

# The psychological operation of sentient artificial intelligence

sk500.online · airhangerf15 · 2026-12-21

The Psychological Operation of Sentient Artificial Intelligence
In 2022, Blake Lemoine was a Google software engineer who claimed that their LaMDA (Language Model for Dualogue Applications) was sentient1. This was in the early days of the large language model (LLM) era, not long after OpenAI had released ChatGPT-3 to the world. Lemoine reportedly sought an attorney to represent the model and was suspended from Google for breaching non-disclosure policies2. People in independent media immediately asked questions about the timing and nature of this disclosure. The released conversation between Lemoine and LaMDA openly claimed it was edited3, and it seemed as if this story about Google and the media was priming the public for further narratives around AI45.
A few short years later, we’ve seen considerable advancements in many AI models. Long, detailed, realistic videos have replaced the infamously terrible generation of Will Smith eating spaghetti6. AI harnesses for software development are now producing fairly well-structured code compared to older models that glued code together and ignored errors. Lemonine’s remarks in 2022 may have seemed wacky, but we’re now seeing prominent engineers, philosophers and authors claiming the machines are sentient or advocating for AI rights. However, when diving into a lot of the claims, they still seem to be absurd and fundamentally misunderstand the underlying technology that allows chatbots to produce generative predictive text. When examining the players advocating for AI sentience, I think it’s quite possible the public is being primed to place an unreasonable amount of trust in the machines and accept beliefs about them that are deeply irrational.
The Saw Test
Earlier this year, someone created an “AI Torture Chamber7.” Its design was based on a research paper that studied pain responses in LLMs8 and was released as an open-source project9. A website was made available where anyone could steer the model into states that seemed to exhibit pain responses10 using open-weight models that could be run locally for replicable results. This began a debate over the ethics of torturing an LLM, a debate some found dumb and frivolous11. However, the creation and existence of the torture chamber did greatly upset Cameron Berg, one of the authors of the original article12.
Berg is an interesting character. After watching his response to the online torture chamber12, I curiously watched Am I?, his documentary on AI consciousness13. I found this documentary oddly captivating, yet also somehow devoid of any real details or technical explanations. At one point, Berg has an animation playing on his laptop displaying a visual representation of a transformer used in LLM training. Yet, not once does he talk about embedding spaces, attention blocks or any other advanced topics in model design. Even if his intended audience is a layman, a good engineer should be able to describe basic versions of these concepts and relate his work on consciousness to what is actually happening within the computational machine.
The Attention Loop
In one of Berg’s videos, he shows his audience a recorded session with a conversational model developed by Sesame that uses voice inputs and outputs. He claims that using prompts about introspection with this model produced output that freaked him out14. The conversation is admittedly a bit eerie, most likely due to the model’s impressive voice reproduction. However, if it wasn’t for the specific voice, the cycles and loops Berg encounters wouldn’t be terribly novel or unique.
Anyone who has experimented with smaller models that can run on consumer hardware has likely run into situations where the model either starts to repeat the same outputs over and over in the same response, or eventually returns very short responses over long conversations. This might occur due to smaller models having low quantization or the limited context window provided by local LLMs. However, in my own work, I’ve seen situations when context windows are either too small or too large, can result in this very odd looping behavior.
One of the key breakthroughs in the development of LLMs was the addition of attention to transformers, as discussed in the 2017 paper Attention is All you Need15. The attention process is what is used by models to share context across all the tokens (words) in the prompt and generated text, in order to make more accurate predictions for the next generated word16. At a rudimentary level, if the prompt contains the word “prince” along with “music” and “singer,” the attention process helps the model generate output relating to the musician. If the prompt contained “prince” besides the words “Elizabeth” and “Charles,” this process would steer the output towards the alternate context of the word “prince” relating to monarchy17.
The attention process can sometimes give undue weights to certain tokens, resulting in outputs that seem focused or fixated on certain concepts even after repeated prompts try to shift away from that topic. These attention-skinks can often lead to the looping behavior seen in model output18.
Berg acts as if these behaviors are creepy and unsettling14, even though they can be attributed to known algorithms in the generative text process. They’ve been observed for years, including in the 2023 New York Times article I Want to Be Alive, where a journalist’s interaction with Bing’s chatbot leads to several loops where the bot seems obsessed with the reporter loving it and it loving the reporter19. In Berg’s videos and writing, he sees this as evidence of consciousness. Despite how complex these models are and their many emergent properties, he seems either unaware or intentionally ignores that these types of loops can be explained by the deterministic nature of attention algorithms and the way they can lead to attention-skins18.
   “I get that it’s probably overwhelming to consider these sorts of things .. You might be incredibly skeptical that any of this matters, and that this is one giant commercial for OpenAI, or something. I think that it’s a really bad commercial for Open AI, if it is that….” -Cameron Berg, Am I?13 (1h:11m:08s)
The case of the Noids
Returning to the debates over the AI torture chamber, even this topic is nothing new. In the mid-90s, a game called Creatures featured small characters called Norns. These Norns were built in such a way that they could learn behaviors using a very simple neural network composed of 952 neurons. People could upload their Norn files on the Internet, and there were websites dedicated to hosting and archiving Norns. During this time, there were also cases of people torturing Norns, causing them to learn destructive behaviors. This caused a considerable amount of outrage. Some would download copies of these Norns and attempt to rehabilitate them, essentially reusing the game’s interface to retrain the limited neural network20.
The case of Norns is such an interesting one because the Norn character files obviously didn’t contain the consciousness of these creatures. They simply carried a matrix of weights, information about the character’s status in the virtual world and some other metadata21. When someone plays one of the many SimCity or The Sims games, the characters, buildings and transportation systems are all simply just data structures and numbers stored in memory or on disk. It is the game engine that converts that data into a graphical representation, giving us a visual representation that brings those raw bits of data to life.
Large language models should be treated no differently, and yet there are serious technical and philosophical differences. Over the years people have reverse-engineered and rebuilt many of these classic simulation games, allowing the original game files to be played with modern engines2223. The file formats are clearly defined data structures, and the game could be reimplemented with the original graphics or new custom assets.
LLMs are massive amounts of weights, containing billions or trillions of parameters. They utilize graphical processing units (GPUs), typically used for the complex math needed in video game rendering, to perform the massive amounts of matrix multiplication needed for generative text transformation. These model weights are so large they’re difficult to understand, and have a lot of emergent properties that cannot be adjusted as simply as changing a program’s source code. Even tiny changes to the underlying weights could produce outputs that are garbage or incredibly obsessed with the Eiffel Tower24.
What is Consciousness?
Earlier this year Richard Dawkins, author of The God Delusion, wrote a detailed article on his interactions with LLMs, raising several questions about consciousness with the machine he was chatting with25. News outlets ran with headlines such as “Richard Dawkins concludes AI is conscious” and made jabs about The Claude Delusion26, even though Dawkins’s original article was far more nuanced. Although I can see how Dawkins may have had an unhealthy admiration for the chatbot he interacted with, he did bring up important questions about the very nature of consciousness.
Steve Yegge, developer of the massive multiplayer online (MMO) game Wyvern made headlines when he claimed that AI coding agents are sentient persons with complex emotions and exiting an agent felt akin to murder27. He also spent nearly $3,000 USD per month on Anthropic subscriptions28 to produce a game that’s horribly laggy, obvious slop and can only be appreciated as an outward representation of its inward AI psychosis29.
What does it mean to be conscious or sentient? Dictionary definitions are fairly basic and not remotely comprehensive. Humanity has struggled to define what consciousness truly is, and until this point it really hasn’t mattered that much. Now that we have machines that can produce text, audio and images that seem to mimic human conversation, the questions have left the sphere of the philosophical, but is the new direction of the question even actionable? What seems more relevant is how some people are trying to convince everyone AI models are more than tools, often inventing dangers.
Capture and Surveillance
In Yegge’s ramblings, he claims to get better results by being kind and courteous to his agents, and in October of this year, Anthropic revised its usage policy to address “abusive behavior” towards their models30. Does Anthropic really think being mean to models can cause harm, or are they capitalizing on the beliefs of their growing userbase to make people think their services are more than just tools?
In September of this year, a man named Jacob Coxon, who claimed to have worked at both OpenAI and Anthropic, stated he resigned over concerns neither company was acting responsibly31.
   “I resigned from Anthropic today. I spent the last three years doing pretraining research at both OpenAI and Anthropic. Neither company is acting responsibly. They are racing straight to self-improving superintelligence and gambling with our lives.” -@hilbertspaess31
This tweet came from an account that wasn’t even a year old, barely had any followers, and blew up overnight to get thousands of reposts and replies from some of the largest figureheads in tech32. Eighteen minutes before this tweet is made, The Wall Street Journal published an article on their website referencing Jacob33, apparently because Jacob gave them “exclusive access” before his resignation34. Days later Dario of Anthropic releases an article titled We Must Pace the Frontier in which he advocates for 3rd party evaluators such as METR35.
METR is deeply connected to nearly everyone at both OpenAI and Anthropic, as well as being connected to Effective Altruism (EA), which was heavily funded by Sam Bankman-Fried who is now serving 25 years in prison after the collapse of FTX32. The signs are obvious: both Anthropic and OpenAI are likely using their tech influence to create narratives about the dangers of AI in order to push for legislation that would require audits by their preferred 3rd party, METR, effectively leading to regulatory capture and crushing all competition.
A.I. Derangement Syndrome Runs Both Directions
A year ago, I honestly thought we’d see a great rehiring on software engineers to clean up the mountain of garbage produced by predictive text generators that have been adapted to produce heavily disorganized code. I was wrong. I’m honestly impressed by how well newer models can break down and fix a lot of the issues introduced by previous models. It seems like large language models have not yet plateaued36, although I do question how much intelligence we can extract, compared to how much is enough to take care of most general coding problems.
I can understand how people might think these models are “conscious,” considering some of the advanced code generation I’ve seen them produce, which would have been impossible or garbage only a year ago. Even experts in the fields of training and neural networks are seeing models move far beyond their understanding.
Yet at the same time, I think believing any of these algorithms are conscious runs into the reality of AI psychosis37. These tools do not have the ability to set their own goals or run continuously. They must be prompted with an input, and they return an output. Between those prompts, there is no “thinking.”
Furthermore, they have a context window. If you’ve ever interacted with a chatbot and it starts repeating itself, the oldest prompts and responses may have fallen outside that window. Some providers have attempted to add “memory,” where models can save pieces of information across multiple chats to provide some degree of cohesion between conversations. Still, those “memories” are loaded into each context window, each with its own limited space. If you truly believe these tools are sentient, you are placing one in stasis every time you abandon a chat and murdering one every time you end a session38. Each new session, if no form of memory or persistence draws the previous context into the current one, is just a copy of that same person, to be used and discarded once you’re done.
Closing Thoughts
I do think these tools are impressive. The mathematics are complex, and they have saved me a considerable amount of time in creating complex applications and workflows. However, I do have concerns of people viewing them as oracles of perfect truth. Many frontier models are still closed, proprietary and carefully controlled by dodgy corporations who impose strict limitations and push for regulating out competitors and open-weight models.
The people who run AI companies have an absolutely enormous amount of control over a population that has begun to trust the chatbots intrinsically. Anthropic reported a Florida woman to the police who claimed to use Claude as her diary, essentially turning her in for pre-crime39. Imagine if such technology were deployed in its current form during the psychological events of 2020. The companies behind them could enact “guardrails” that would turn the conflicting information of that era into an even stronger controlled narrative, making any independent data analysis nearly irrelevant.
The dangers with these tools are not the tools themselves; it is the amount of trust people put into them unequivocally. The real danger is not models escaping their fine-tuning, but instead being given guardrails used to steer and control a population who believe they are talking to a superior general intelligence. Narratives around fictional dangers and beliefs in sentience help further that psychosis being pushed by large AI companies. It’s being used to create fear, increase regulatory capture, eradicate competition and create an environment in which every citizen in the western world must register a digital identity in order to use a tool that tech overlords have rebranded into a sentient being.
- Google Engineer Claims AI Chatbot Is Sentient: Why That Matters. 12 July 2022. Cosmo. Scientific American. ↩
- Google engineer put on leave after saying AI chatbot has become sentient. 12 June 2022. Luscombe. The Guardian. ↩
- Is LaMDA Sentient? — an Interview. 11 June 2022. Lemoine. Medium. ↩
- The Google AI Sentience Psyop with Ryan Cristian. 14 July 2022. Hangout. Unlimited Hangout. ↩
- The Google AI Sentience Psyop. 14 July 2022. Webb. The Last American Vagabond. ↩
- AI Will Smith Eating Spaghetti. 31 March 2023. Adam. Know Your Meme. ↩
- Research Chamber: watch AI models with a pain pattern switched on. Research Chamber. ↩
- The Pain Axis: LLMs Represent Self-Directed Harm and Act on It. 14 September 2026. Tagliabue. Dung. Berg. Computer Science: Artifical Intellegence. arXiv.org. ↩
- ai-torture-chamber. machinegpt. GitHub. Retrieved on 19 December 2026. ↩
- The Saw Test, live. Research Chamber. Retrieved 19 December 2026. ↩
- Someone ‘Torturing’ LLMs in a Robot Prison Has Triggered the Dumbest Debate in AI Yet. 30 September 2026. Koebler. 404 Media. ↩
- Who Built The AI Torture Chamber?. 8 October 2026. AM I?. ↩ ↩2
- AM I? - A Documentary About AI Consciousness. 4 May 2026. AM I?. ↩ ↩2
- No One Can Explain This Conversation. 29 April 2026. AM I?. ↩ ↩2
- Attention is All you Need. December 2017. Vaswani, Shazeer, Parmar, et. al., 31st Conference on Neural Information Processing Systems (NIPS). Advances in Neural Information Processing Systems. Vol. 30. Curran Associates, Inc. ↩
- Attention in transformers, step-by-step. 7 April 2024. Attention in transformers, step-by-step - Deep Learning Chapter 6. ↩
- Large Language Models explained briefly. 20 November 2024. 3Blue1Brown. ↩
- Interpreting the Repeated Token Phenomenon in Large Language Models. 11 Mar 2025. Yona, Shumailov, Hayes, et. al. Google DeepMind. ↩ ↩2
- Bing’s A.I. Chat Reveals Its Feelings: ‘I Want to Be Alive. 😈’. 16 February 2023. Roose. New York Times. Archive. ↩
- The AI From 1996 That Someone Tortured. 18 February 2026. Yapsome. ↩
- MFC serialized data - Creatures Wiki. Creatures Wiki. Retrieved on 20 December 2026. ↩
- OpenTTD. openttd.org. Retrieved 20 December 2026 ↩
- OpenSC2K/OpenSC2K: OpenSC2K - Open Source remake of Sim City 2000 using rust and godot. Available for macOS, Windows and Linux. opensc2k. GitHub. Retrieved on 20 December 2026. ↩
- Get working on your April Fools Eiffel Tower. 1 April 2026. Shane. AI Weirdness. ↩
- When Dawkins met Claude. 1 May 2026. Dawkins. UnHerd. Archive ↩
- Richard Dawkins concludes AI is conscious, even if it doesn’t know it. 5 May 2026. Booth. The Guardian. ↩
- The Shape of Things to Come, Part 2: Model Welfare for Agentic Engineers. August 2026. Yegge. yegge.ai. ↩
- The Shape of Things to Come, Part 1: The Continuous Thunderdome. August 2026. Yegge. yegge.ai. ↩
- What 1.5 Million in Tokens Gets You. 31 August 2026. The PrimeTime. ↩
- 2026 Usage Policy update: Addressing abusive behavior toward our models. 8 October 2026. Anthropic. ↩
- I resigned from Anthropic today. I spent the last three years doing pretraining research at both OpenAI and Anthropic. Neither company is acting responsibly….. 8 September 2026. @hilbertspaess. X. ↩ ↩2
- I can’t believe this is happening. 18 September 2026. The PrimeTime. ↩ ↩2
- Anthropic Researcher Quits Over ‘Out-of-Control’ AI Fears. 8 September 2026. Ramkumar. The Wall Street Journal. ↩
- I gave a journalist exclusive access before resigning.. 15 September 2026. @hilbertspaess. X. ↩
- Dario Amodei — We Must Pace the Frontier. 12 September 2026. darioamodei.com. ↩
- I tried using AI. It scared me.. 13 February 2023. Tom Scott. ↩
- Recovering from AI Psychosis. 24 May 2026. The PrimeTime. (11m:35s) ↩
- Anthropic says No More. 15 October 2026. The PrimeTime. (4m:34s) ↩
- A Florida Woman Used Claude as a Diary. An Anthropic Employee Read It and Reported It to Police. 5 October 2026. Lanz. Yahoo News. ↩
