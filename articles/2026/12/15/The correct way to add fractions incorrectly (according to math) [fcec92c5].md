---
id: "fcec92c5b2b0aa2d"
title: "The correct way to add fractions incorrectly (according to math)"
url: "https://scientificamerican.com/article/the-correct-way-to-add-fractions-incorrectly-according-to-math"
link: "https://scientificamerican.com/article/the-correct-way-to-add-fractions-incorrectly-according-to-math"
source: "Scientific American"
domain: "scientificamerican.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-15T19:00:00Z"
published_date: "2026-12-15"
collected_at: "2026-12-16T13:03:53Z"
authors: ["Manon Bischoff"]
language: "en"
summary: "Sure, you could find a common denominator like you’re supposed to, but adding straight across instead has some interesting mathematical applications"
tags: []
orgs: ["UK"]
topics: ["health & science"]
content_source: "fulltext"
word_count: 1213
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# The correct way to add fractions incorrectly (according to math)

Scientific American · Manon Bischoff · 2026-12-15

This article is from Proof Positive, our friendly newsletter that explores the joys and peculiarities of math. Sign up today for a weekly math essay and puzzle in your email inbox.
What is 1⁄2 + 1⁄7? Personally I am not the best at mental arithmetic, so I always need a moment to figure these fractions out. We learn in school to find a common denominator for both fractions—in this case, 14—then multiply each fraction’s numerator and denominator by the amount needed to reach that common denominator—7 and 2, respectively—and finally add the resulting fractions: 7⁄14 + 2⁄14 = 9⁄14.
On supporting science journalism
What you definitely can’t do is simply add the numerators and denominators separately: 2⁄9 is definitely wrong—an error some call a “freshman sum” because it’s such a common mistake when people first learn about fractions. But incorrect fraction arithmetic can actually be helpful in some cases, such as when switching from one system of units to another or using a fraction to approximate an irrational number such as pi.
The utility of the freshman sum became clear around the mid-18th century. At that time, a magazine aimed at women called The Ladies' Diary was published annually in London. Perhaps surprisingly to modern audiences, it was an almanac that focused on mathematical puzzles and scientific content. The 1747 issue posed the following question: How many reduced fractions are there between 0 and 1 whose denominators are one- or two-digit numbers?
The task, therefore, is to select a region on the number line and, in a sense, count all the numbers on it—albeit with limited resolution. If all real numbers were included, one would have to count infinitely many points; every tiny snippet of the number line contains infinitely many real values. If one considers only reduced fractions of the form k⁄n, where k is an integer greater than or equal to 0 and n has a maximum value, however, a finite number of points remains. As it turns out, this sequence of points is related to the freshman sum.
If you want to count all fractions between 0 and 1 whose denominator is, at most, n = 99, you can first examine smaller denominators for patterns: there are two fractions with denominator n = 1 (0⁄1, 1⁄1), three fractions with denominator 2 (0⁄2, 1⁄2, 2⁄2), four fractions with denominator 3 (0⁄3, 1⁄3, 2⁄3,3⁄3), and so on. We see from this pattern that there are generally n + 1 fractions with denominator n. If you add them all up for n ranging between 1 and 99, you get 2 + 3 + 4 + ... + 100 = 5,049.
This is not the correct solution to the given problem, however. This method counts some fractions multiple times: 1⁄1 is the same as 2⁄2 and 3⁄3, just like 1⁄2 is the same as 2⁄4 and 3⁄6. As written in The Ladies’ Diary, the question explicitly asked for the number of fractions “of different values”—i.e., completely simplified expressions.
To approach the problem, it helps to look at fractions more closely. Suppose you list all fractions between 0 and 1 whose denominator is, at most, 4: {0⁄1, 1⁄1, 0⁄2, 1⁄2, 2⁄2, 0⁄3, 1⁄3, 2⁄3, 3⁄3, 0⁄4, 1⁄4, 2⁄4, 3⁄4, 4⁄4}. Now you have to simplify all the fractions in the set as much as possible and order the numbers in sequence. This results in a set called F4: F4 = {0, 1⁄4, 1⁄3, 1⁄2, 2⁄3, 3⁄4, 1}. Of the original 14 values, seven remain. What happens if we increase the permissible denominator n to 5? The list then reads: F5 = {0, 1⁄5, 1⁄4, 1⁄3, 2⁄5, 1⁄2, 3⁄5, 2⁄3, 3⁄4, 4⁄5}.
If you look at the numbers more closely, you might notice an interesting pattern. If you pick three consecutive numbers from one of the lists—such as 1⁄2, 3⁄5 and 2⁄3 from the list F5—then the middle number, 3⁄5, is always the freshman sum of the other two fractions: (1 + 2)⁄(2 + 3) = 3⁄5. In some cases this relationship is not immediately obvious because the result needs to be simplified, such as in the case of 1⁄4, 1⁄3 and 2⁄5: (1 + 2)⁄(4 + 5) = 3⁄9 = 1⁄3.
A Faulty Calculation Provides the Answer
To understand how the freshman sum relates to the sequences Fn, it’s helpful to represent the calculation of the freshman sum graphically. You can, for example, mark fraction a⁄b as point (a, b) in a Cartesian coordinate system. If you connect this point to the origin, (0, 0), then the slope of the line corresponds to the fraction a⁄b. If you also plot the point (c, d) and the freshman sum of a⁄b and c⁄d as the point (a + c, b + d), you can see that the freshman sum corresponds to vector addition. The slope of the new point (a + c, b + d) will inevitably lie between a⁄b and c⁄d. In other words, if you calculate the freshman sum of two fractions, you get a new fraction that lies between the two values.
The Convoluted History of the “Farey Sum”
The discovery of this property dates back to the French Revolution. At that time, the state decided to adopt the metric system in order to replace its convoluted and less regulated measurement standards. This led to some rethinking; converting most units used premetrication required proficiency in fractions. In the metric system, however, calculations are done with decimals: 100 centimeters are one meter, 1,000 meters are one kilometer, and so on. Therefore, a practical way to express the previously used fractions as decimals was sought. Because there were neither calculators nor computers, French mathematician Charles Haros was tasked with creating a conversion table listing fractions and their approximate decimal values. In 1801 he published a list of all fractions between 0 and 1 with a two-digit denominator. With this, he had discovered the sequence F99 for the first time. Haros had realized that the freshman sum would prove extremely helpful in this regard.
As so often happens in the history of science, this publication went unnoticed. Fifteen years later British brewer Henry Goodwyn had a similar inspiration: in his spare time, he enjoyed playing with numbers and also created conversion tables. He didn't limit himself to fractions with a two-digit denominator, however. Rather he considered all fractions k⁄n with n = 1, 2,... up to 1,024.
English geologist John Farey noticed a peculiarity in Goodwyn’s list: namely, the freshman sum that appears in the trios of consecutive entries. He published this observation in a letter to the Philosophical Magazine without further explanation, and it subsequently appeared in a French journal. When the renowned French mathematician Augustin-Louis Cauchy read about this, he finally succeeded in proving the connection: in the sequences Fn, adjacent trios are always connected by the freshman sum. This erroneous fraction calculation was henceforth called “Farey addition,” and the lists of all fractions up to a denominator n are now called Farey sequences, Fn.
In next week’s newsletter, we'll dive deeper into the Farey sequence and some of its surprising applications.
This article originally appeared in Spektrum der Wissenschaft and was reproduced with permission. It was translated from the original German version with the assistance of artificial intelligence and reviewed by our editors.
