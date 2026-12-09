---
id: "18698d8eb9686967"
title: "Tomb Raider’s status as an all-time classic video game owes itself to this equation"
url: "https://scientificamerican.com/article/tomb-raiders-status-as-an-all-time-classic-video-game-owes-itself-to-this-equation"
link: "https://scientificamerican.com/article/tomb-raiders-status-as-an-all-time-classic-video-game-owes-itself-to-this-equation"
source: "Scientific American"
domain: "scientificamerican.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-08T19:00:00Z"
published_date: "2026-12-08"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Manon Bischoff"]
language: "en"
summary: "In 1843, a mathematician etched an equation on the side of a bridge. More than 100 years later, it helped create Tomb Raider"
tags: []
orgs: []
topics: []
content_source: "fulltext"
word_count: 1363
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Tomb Raider’s status as an all-time classic video game owes itself to this equation

Scientific American · Manon Bischoff · 2026-12-08

This article is from Proof Positive, our friendly newsletter that explores the joys and peculiarities of math. Sign up today for a weekly math essay and puzzle in your email inbox.
Tomb Raider was one of the first video games I played as a child. First released in 1996, the game revolves around the adventures of self-assured archaeologist Lara Croft. By today’s standards, the graphics are quite poor; objects appear pixelated, and the movements seem a bit jerky in some places.
On supporting science journalism
But in the 1990s it was considered a high-end game because you could move the main character around a three-dimensional world instead of just on a flat surface. From a technological perspective, this was quite a feat: Tomb Raider was, in fact, one of the first games to include “quaternions,” which form a number system discovered by the renowned mathematician and physicist William Rowan Hamilton.
Hamilton was a child prodigy and a respected researcher during his lifetime. He worked as Royal Astronomer of Ireland but was passionately devoted to problems in mathematical physics. He was particularly fascinated by complex numbers, which represent a kind of extension of the ordinary number line.
We learn as children that the square of any positive or negative number is positive, so the square root operation is typically limited to positive inputs. But we can expand our number system to a new one that includes complex numbers, which allows square roots of negative numbers as well. The French scholar René Descartes described these roots of negative numbers as “imaginary” in 1637 because he considered them merely an abstract aid to calculation. A little more than 100 years later, Swiss mathematician Leonhard Euler introduced the notation √( –1) = i, which is still used today. The unit iallows a complex number, z, to be written as the sum a + ib, where a and b are real values.
The Math of Imaginary Numbers
A real number can be represented by a point on the one-dimensional number line. But complex numbers need to be visualized in a different way, such as by a point on a two-dimensional plane. One aspect of this approach intrigued Hamilton.
To unpack it, imagine two complex values, v and w. In this case, v = a + ib and w = c + id, and we can plot them at points (a, b) and (c, d) in the two-dimensional plane. You can add them much like vectors in linear algebra: (v + w = a + c + i(b + d)), which corresponds to the point (a + c, b + d).
Two complex numbers can also be multiplied: vw = ac + i(ad + bc) + i2bd. Because i2 = –1, the result is: vw = (ac – bd) + i(ad+ bc). The product of the numbers thus has the coordinates (ac– bd, ad + bc). Multiplication by a complex number can be understood as a rotation and a stretching. This means that such a transformation in the plane does not have to be represented by a 2 × 2 matrix, as is usually the case; complex numbers can be used, too.
This simplification fascinated Hamilton. He wondered whether it would be possible to introduce another number, j, to represent points and rotations in three dimensions. The new number system would therefore consist of triplets: u = a + ib + jc. If c = 0, we have an ordinary complex number that describes a point in the plane. If b = 0, we are also in a plane, therefore, jmust satisfy the same properties as i—that is, j2 = –1. The new numbers can be added and subtracted as usual. But when he wanted to multiply the triplets, Hamilton encountered a problem: if you take the product of two three-dimensional numbers, u = a + ib + jc and v = d + ie + jf, you get uv = ad – be − fc + i(bd + ea) + j(cd + fa) + ijbf + jice. Hamilton could not assign values to the mixed terms ij and ji that were also compatible with the rest of the mathematical properties he wanted the numbers to satisfy.
Hamilton racked his brains over this for years. As he recalled, his sons asked him every morning at breakfast, “Well, Papa, can you multiply triplets?” to which he always replied, “No, I can only add and subtract them.”
Quadruples Are the Solution
What if ij doesn’t yield the same result as ji? Hamilton realized that if ij = k and ji = –k, the problem disappeared. But what would k be?
While strolling through Dublin with his wife in 1843, Hamilton suddenly had a crucial insight: k is another imaginary number! To represent rotations in three dimensions using complex numbers, quadruples were needed instead of triplets: u = a + bi + cj + dk. Hamilton excitedly ran to the nearest bridge—the present-day Broom Bridge—and carved the following line into it: i² = j² = k² = ijk = –1. This marked the birth of quaternions. Visitors to Dublin today can see a plaque at Broom Bridge commemorating this discovery.
With this discovery, Hamilton had found a new number system in which all four basic arithmetic operations—addition, subtraction, multiplication and division—are well-defined. And it was the first such system that is not commutative—that is, abdoes not always equal ba.
This property initially seemed unusual, but it makes sense if you want to use quaternions to describe rotations in three-dimensional space. In three dimensions, the order in which you rotate an object matters. Imagine looking at the cover of a book from the front. Then rotate it from bottom to top, meaning you now see the bottom edge. Then rotate it to the right and look at the spine. Now imagine you performed the rotations in a different order: You first rotate the book to the right and look at the spine. Then you rotate the book from bottom to top and look at the bottom edge, which now extends vertically. Although you performed the same two rotations in both situations, the result is different. Therefore, to describe rotations, you need a noncommutative number system.
Rotation with Quaternions
But how do you represent a three-dimensional vector, p = (x, y, z), as a quaternion, which has four components (i, j, k and a real value)? As it turns out, you simply have to set the real component equal to zero—that is, p = xi + yj + zk. Suppose you want to rotate p along an axis (u, v, w) by the angle θ. To obtain the components of the rotated vector, p′, you have to perform the following computation, known as conjugation:
The developers of Tomb Raider exploited precisely this property more than 150 years after Hamilton’s discovery. Although quaternions had been known for a long time, they were rarely used in ordinary geometric calculations. Instead, whenever vectors and rotation matrices played a crucial role, linear algebra was usually employed.
Rotation matrices in three-dimensional space have nine components, however, while quaternions depend on only four. This imaginary number system thus saves computational time. Furthermore, movements in video games must be continuous: one doesn’t want to rotate an object abruptly by a finite angle but rather wants to represent the object’s smoothest possible movement. This means performing numerous tiny rotations in succession, which can be easily implemented with quaternions. With rotation matrices, this is considerably more complicated: one has to multiply 3 × 3 matrices together each time and ensure that their product is itself a rotation matrix.
The ease of working with quaternions has made them an established tool in computer graphics. These unusual four-component numbers form the core of geometric algebra, which attempts to express geometric transformations through algebraic operations such as multiplication or addition. While it may sometimes seem more abstract, this approach offers considerable advantages. Who would have thought that so much mathematics lies behind Tomb Raider?
This article originally appeared in Spektrum der Wissenschaft and was reproduced with permission. It was translated from the original German version with the assistance of artificial intelligence and reviewed by our editors.
