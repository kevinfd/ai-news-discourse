---
id: "5a6880507b02096b"
title: "OpenAI’s new math breakthrough might yield better AI—someday"
url: "https://scientificamerican.com/article/openais-new-math-breakthrough-might-yield-better-ai-someday"
link: "https://scientificamerican.com/article/openais-new-math-breakthrough-might-yield-better-ai-someday"
source: "Scientific American"
domain: "scientificamerican.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-01T17:15:00Z"
published_date: "2026-12-01"
collected_at: "2026-12-02T13:06:29Z"
authors: ["Anil Ananthaswamy"]
language: "en"
summary: "Mathematicians have struggled for generations to set bounds on a fundamental operation called matrix multiplication. Artificial intelligence has now delivered a surprisingly elegant answer"
tags: []
orgs: ["OpenAI", "Google", "China", "Anthropic"]
topics: ["models & research", "health & science", "business & funding", "chips & infrastructure"]
content_source: "fulltext"
word_count: 1583
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# OpenAI’s new math breakthrough might yield better AI—someday

Scientific American · Anil Ananthaswamy · 2026-12-01

Amid all the recent buzz about artificial intelligence’s mathematical abilities and an Anthropic employee’s use of the technology to prove the Riemann hypothesis, on November 24 OpenAI quietly dropped an unglamorous proof that has astounded mathematicians. It involves multiplying two matrices—a seemingly simple calculation on which researchers have long struggled to set theoretical speed limits. OpenAI showed that a number representing that speed limit has an unexpectedly exact value. This is more important than it sounds: matrix multiplication is central to numerical simulations used in everything from climate modeling to astrophysics and quantum chemistry. It’s also central to AI itself.
Since the 1960s mathematicians have strived to reduce a number called the matrix multiplication exponent down from a trivially known upper bound of 3. The smaller the exponent is, the slower the computations will grow as the matrices grow in size. OpenAI’s proof, which is yet to be fully understood and verified by mathematicians, shows that the exponent is 9⁄4, or 2.25, and cannot go any lower. Until recently, for matrix multiplication, “the exponents we were dealing with were disgusting numbers. They were irrational numbers. There was no reason to expect it would just come out to be 9⁄4,” says applied mathematician Alex Townsend of Cornell University. “I'm very shocked. I just cannot get my head around why it’s such a nice fraction.”
Theoretical computer scientist Pravesh Kothari of Princeton University agrees. “It’s kind of insane,” he says. “Even more insane to me is that we can prove it.”
On supporting science journalism
Matrices are rectangular arrays of numbers that trace their mathematical roots back to 2,500 years ago. “It goes back to the ancient Chinese that were trying to solve systems of linear equations,” Townsend says. For example, if you have three linear equations containing three unknown variables, simple techniques can be used to calculate the values of those unknowns. (The ancient Chinese approach involved moving around sticks of bamboo.)
But “if I give you 30 equations, 30 unknowns, it’s already very, very painful [to do] by hand,” Townsend says. So mathematicians developed algorithms involving matrix multiplications to solve such equations. “We're interested to know how much it costs as the problem size gets bigger,” Townsend says.
Giant matrix multiplications are the beating heart of AI. Each time you consult ChatGPT or another chatbot powered by a large language model (LLM), your prompt triggers a slew of such operations. The speed of the model’s response depends on how fast the underlying hardware (central processing units, or CPUs, and graphics processing units, or GPUs) can compute them. As these models get bigger (growing from, say, 100 billion parameters to two trillion parameters), so do the sizes of these matrices. Hence understanding how those computations scale could, in principle, lead to better, more efficient LLMs.
There’s a simple, textbook method for multiplying, say, two n × n square matrices, where n refers to the size of a matrix’s rows and columns. The resulting matrix has the same size. The standard algorithm has, in computer science lingo, a “time complexity” of the order of n3; this essentially means that as n increases, the time taken to multiply the matrices grows as the cube of n. In our n × n example, the matrix multiplication exponent, also called omega, is 3. So omega started off with an obvious upper bound of 3 because we have an algorithm that can always achieve this limit.
But could omega be lower?
In 1969 German mathematician Volker Strassen showed that you can multiply two 2 × 2 matrices using seven multiplications instead of the eight required by the naive, standard method. Strassen’s algorithm takes larger matrices and recursively breaks them into 2 × 2 blocks. In this case, the time complexity to multiply two n × n matrices grows as n is raised to 2.807 rather than to 3. But his algorithm required more additions per matrix multiplication step compared with the naive approach. So the time complexity is some constant times n3 for the standard algorithm versus a larger constant times n2.807 for Strassen’s algorithm. Given that, Strassen’s algorithm isn’t advantageous for small matrices. But once you get to 512 × 512 matrices (modern matrices in AI and other applications are vastly larger), the smaller omega starts to pay off.
“That was Strassen's amazing observation,” Kothari says. “That began the whole race for [determining] what the matrix multiplication complexity should really be.”
The race has been for establishing the upper bound for omega. But there’s also a trivial lower bound to this complexity, meaning it can’t get any smaller. The n × n matrix that you get by multiplying two similar-sized matrices has n2 elements. So the time complexity has to be at least of the order of n2—or omega has to be at least 2.
Strassen’s omega of 2.807, however, was a long way off from this naive lower bound.
Over the years, mathematicians worked diligently to reduce Strassen’s bound to a little more than 2.5 before he designed a new technique, called the laser method, to further trim omega down to 2.479 in 1986. Then, in 1987, two computer scientists—Don Coppersmith and Shmuel Winograd—used the laser method to push omega down even more: to 2.3755. Further progress was slow, requiring more sophisticated math just to shave off a few points in omega’s fourth or fifth decimal place. At the end of August 2026 the record-setting lowest omega was from researchers at Google DeepMind and their colleagues. The team established the upper bound for omega as 2.371177, a tad better than the previous value of 2.371301 (a record that Townsend held for a mere 9 days, having bested the earlier upper bound of 2.371339).
So when OpenAI proved that omega had to be less than or equal to 2.25 (a new upper bound) the following October, the jump was a big deal. OpenAI’s new algorithm to do so was “a major improvement over Coppersmith-Winograd,” Kothari says.
Still, upper bounds are somewhat easier to establish than lower bounds: you only need to come up with some algorithm—any algorithm—with complexity equal to that bound. Any new algorithms would have to do better by having lower complexity. On the other hand, lower bounds are very difficult to prove because this involves showing that no algorithm can ever do any better. “The only lower bound [for omega] that we ever had was a very trivial lower bound,” Townsend says, meaning 2.
That’s why last week’s proof that showed omega has a lower bound of 2.25 is so momentous. “It was out of the realm of possibility for me to think that, within the space of a month, we will not only have a signal that this algorithm is optimal, but we will also unconditionally prove it,” Kothari says.
Incidentally, the lower-bound proof involved first addressing another difficult open question in computational complexity theory. It’s called the element distinctness problem. Imagine you have a list of n items. The task is to determine if all the elements in the list are distinct—or, more precisely, to establish the lower bound of the complexity of the algorithm. In the paper on the matrix multiplication exponent, OpenAI’s team first proved a theoretical lower bound for element distinctness, a result that could stand on its own. “It's really a major advance,” says Ryan Williams, a computational complexity theorist at the Massachusetts Institute of Technology.
Then OpenAI showed that if the matrix multiplication exponent were lower than 2.25, this would allow something so nonsensical as to be impossible: constructing algorithms to solve the element distinctness problem with a computational complexity lower than the aforementioned lower bound. This was a proof by contradiction that omega must be 2.25 (because both its upper and lower bounds converge to the same value). “It's really mind-blowing,” Williams says.
Even so, these theoretical results are unlikely to have an immediate practical impact. That’s because the constants in these algorithms (including for the Coppersmith-Winograd method and those that followed) are “galactic,” meaning that the size of the matrices needs to be astronomically, impractically large before these algorithms start outperforming Strassen’s. “It's a weird example of mathematics being rigorous and yet failing to fully touch what we really care about,” says applied mathematician Nick Trefethen, a professor of applied mathematics in residence at Harvard University.
Trefethen has had a running $100 bet, renewed every 10 years, with Peter Alfeld, a professor emeritus of mathematics at the University of Utah, on how fast one could invert a matrix (multiplying a matrix with its inverse gives you an identity matrix, the matrix equivalent of 1). The complexity of algorithms for inverting matrices is intimately tied to that of matrix multiplication. “It’s been known forever that the exponents are the same for all these problems,” Trefethen says. “If you can multiply a matrix in a certain speed, you can invert a matrix in the same speed.” Trefethen had bet that the exponents would get down to 2.
“But now, of course, [the bet] has come to an end, assuming that the proof is valid, because I have comprehensively lost it,” Trefethen concludes.
Meanwhile others are holding out hope that these lower bounds will eventually translate to usable algorithms. “I really hope that, over the next few years, we can squeeze down the constants that are implicit in this discussion and get this to be an algorithm we could actually use,” Townsend says, “in which case, this is AI really improving itself; this is AI improving its fundamental instructions.”
