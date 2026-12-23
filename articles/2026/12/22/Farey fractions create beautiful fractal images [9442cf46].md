---
id: "9442cf469d208d4d"
title: "Farey fractions create beautiful fractal images"
url: "https://scientificamerican.com/article/farey-fractions-create-beautiful-fractal-images"
link: "https://scientificamerican.com/article/farey-fractions-create-beautiful-fractal-images"
source: "Scientific American"
domain: "scientificamerican.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-22T19:00:00Z"
published_date: "2026-12-22"
collected_at: "2026-12-23T13:03:53Z"
authors: ["Manon Bischoff"]
language: "en"
summary: "The surprising consequences of a set of Farey fractions, or “freshman sums”"
tags: []
orgs: []
topics: []
content_source: "fulltext"
word_count: 1050
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Farey fractions create beautiful fractal images

Scientific American · Manon Bischoff · 2026-12-22

This article is from Proof Positive, our friendly newsletter that explores the joys and peculiarities of math. Sign up today for a weekly math essay and puzzle in your email inbox.
In last week’s newsletter, I introduced Farey sequences. Each sequence Fn is an ordered list of all the simplified fractions with denominators of, at most, n. For example, F5 = {0, 1/5, 1/4, 1/3, 2/5, 1/2, 3/5, 2/3, 3/4, 4/5}.
On supporting science journalism
We also learned an interesting relationship between terms in a Farey sequence: for any three terms, the middle term is the “freshman sum,” or “Farey sum,” of the first and last terms. Instead of finding a common denominator and adding fractions the traditional way, “Farey addition” adds the numerators and denominators of both fractions, simplifying the resulting fraction if necessary. For example, the Farey sum of 1/5 and 1/3 is (1 + 1)/(5 + 3) = 2/8, which simplifies to 1/4.
A Simple Algorithm for Farey Sequences
How can we determine the lengths of the Farey sequences (especially the length of F99, sought by the The Ladies’ Diary in 1747)? We can proceed systematically and consider how the sequence Fn is constructed. In fact, the whole process is based on a rather simple algorithm:
1. Start with F1 = {0/1 ,1/1}.
2. Form the Farey sum from consecutive sequence terms: (0 + 1)/(1 + 1) = 1/2.
3. Insert the result into the sequence by placing it between the two original sequence terms to obtain F2 = {0/1, 1/2, 1/1}.
4. Repeat the process for all Fn. If the Farey sum yields a fraction whose denominator is larger than n + 1, however, do not include it in Fn + 1. This is the case, for example, for F4, which is formed from F3: the consecutive terms 1/3 and 1/2 from F3 yield the Farey sum 2/5, which does not appear in a Farey sequence until F5.
The set Fn always contains all elements of Fn – 1. Moving from Fn – 1 to Fn only adds fully reduced fractions of the form k/n for the new denominator n. The difference in length between the sequences Fn and Fn – 1 therefore corresponds to the number of whole numbers between 1 and n that have no common divisor with n.
Leonhard Euler defined a function called Euler’s phi function, or Euler’s totient function, to count the number of whole numbers less than a given integer that are relatively prime. If n is prime, φ(n) is simply n – 1. The phi function is multiplicative, meaning that if n is a composite number, pq, then φ(n) = φ(p)φ(q). Using those two facts, it is possible to recursively determine how many terms F99 has, although the process is a bit laborious.
In the 1751 edition of The Ladies’ Diary, a reader going by the name Flitcon did provide essentially this solution to the question, although they did not use Euler’s work on the totient function because Euler had not yet done it! Flitcon wrote a table of the numbers 2 through 99 and their prime factorizations and then computed the number of new terms that would be added at each step. Flitcon’s final result of 3,003 does not include 0 or 1. If you add those two terms, there are 3,005 reduced fractions between 0 and 1 with denominators less than 100. Thus, the problem from The Ladies’ Diary is solved.
Approximating with Farey Sums
Farey sequences and Farey sums have some interesting applications. The fact that the Farey sum of two fractions a/b and c/d always yields a result that lies between the two original fractions can be used, for example, to approximate an irrational number using a fraction.
Suppose we want to find a number, k/n, with n < 100, that is as close as possible to 1/π (approximately 0.3183...). To do this, we first select an interval we know contains 1/π, such as [0, 1]. Then, using Farey addition, we divide the interval into two parts: [0, 1/2] and [1/2, 1]. The number 1/π is located in the first part, [0, 1/2]. This region can be further split by Farey addition into [0, 1/3] and [1/3, 1/2], and so on. Again, 1/π is in the first part of this interval. The next Farey sum is 1/4, splitting [0, 1/3] into [0, 1/4] and [1/4, 1/3]. This time, 1/π is in the second subinterval, [1/4, 1/3]. At each stage we have lower and upper bounds that are both rational approximations. Continuing until the denominators are greater than 100, we find that 1/π is between 7/22 and 29/91. (The next Farey sum would have a denominator of 113, which is too large.)
Circles
Another application of Farey sums can be found in the drawing of certain fractals called Ford circles.
The fractal pattern emerges when, for each fraction a/b, a circle with radius 1 / (2b2) is drawn around the center point (a/b, 1 / (2b2)) in the plane. As it turns out, the circles will never intersect—at most, they will touch. And two circles only touch if the underlying fractions are adjacent in a Farey sequence. That is to say, by forming the Farey sum of two fractions with touching circles, a new circle is created that is precisely sandwiched between the other two.
The Ford circles are a special case of the fractals known as Apollonian gaskets, named after the ancient mathematician and astronomer Apollonius of Perga. He investigated the problem of how to draw a circle in the plane that is tangent to three given circles. In general, an Apollonian gasket is the fractal formed by starting with three pair-wise tangent circles and filling in two circles that are tangent to all three given circles. This process continues, adding circles that are tangent to all triples of circles that are already in the figure.
The special case where the two largest starting circles are replaced by parallel horizontal lines that are two units apart.
Who would have thought that something so beautiful could arise from an apparently flawed method of calculation?
This article originally appeared in Spektrum der Wissenschaft and was reproduced with permission. It was translated from the original German version with the assistance of artificial intelligence and reviewed by our editors.
