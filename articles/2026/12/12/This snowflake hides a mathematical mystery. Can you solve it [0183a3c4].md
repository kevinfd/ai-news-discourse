---
id: "0183a3c43e45b308"
title: "This snowflake hides a mathematical mystery. Can you solve it?"
url: "https://scientificamerican.com/article/math-puzzle-cut-snowflakes"
link: "https://scientificamerican.com/article/math-puzzle-cut-snowflakes"
source: "Scientific American"
domain: "scientificamerican.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-12T05:00:00Z"
published_date: "2026-12-12"
collected_at: "2026-12-12T13:04:23Z"
authors: ["Emma R Hasson"]
language: "en"
summary: "Explore computational origami with this math puzzle"
tags: []
orgs: []
topics: ["models & research", "health & science", "search & media"]
content_source: "fulltext"
word_count: 854
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# This snowflake hides a mathematical mystery. Can you solve it?

Scientific American · Emma R Hasson · 2026-12-12

Bobby and Timmy are making snowflakes by folding up squares of paper, cutting out shapes and then completely unfolding the paper. Timmy claims he only had to cut once in a straight line to make the snowflake shown below. Bobby thinks he’s a liar. Could Timmy have made the snowflake with a single straight cut through flat folded paper? Can you?
This puzzle is a problem from the field of computational origami—a branch of computer science in which researchers build algorithms to determine if something can be folded from a flat sheet of paper and, if so, how.
On supporting science journalism
If you're enjoying this article, consider supporting our award-winning journalism by subscribing. By purchasing a subscription you are helping to ensure the future of impactful stories about the discoveries and ideas shaping our world today.
Timmy probably told the truth—it is possible! In fact, with a sharp enough pair of scissors, or perhaps a craft knife, you can even fold a single sheet of paper to cut out the entire word “SNOWFLAKES” (written with only straight lines) along with many different snowflakes all at the same time with one straight cut.
Now read on...
The problem of what shapes can be cut in this way and how to cut them is called the fold-and-cut problem. Martin Gardner discussed examples of this problem in his June 1960 column for Scientific American and wondered about how more challenging shapes could be tackled:
A quite different class of paper-cutting recreation, more familiar to magicians than mathematicians, involves folding a sheet of paper several times, giving it a single straight cut, then opening up one or both of the folded pieces to reveal some sort of surprising result. For example, the unfolded piece may prove to be a regular geometric figure or design, or it may have a hole with such a shape. In 1955 the Ireland Magic Company of Chicago published a small book called Paper Capers, by Gerald M. Loe, which deals almost entirely with such stunts. The book explains how to fold a sheet so that a single cut will produce any desired letter of the alphabet, various types of stars and crosses, and such complex patterns as a circular chain of stars, a star within a star, and so on. An unusual single-cut trick that is popular with American magicians is known as the bicolor cut. A square of tissue paper, colored red and black to look like an eight-by-eight checkerboard, is folded a certain way, then given a single straight snip. The cut separates the red squares from the black and simultaneously cuts out each individual square. With a sheet of onionskin paper (the thin paper makes it possible to see outlines through several thicknesses) it is not difficult to devise a method for this trick, as well as methods for single-cutting simple geometrical figures; but more complicated designs ... present formidable problems.
In the late 1990s, inspired by Gardner’s column, Erik Demaine, then a teenaged Ph.D. student at the University of Waterloo, his doctoral adviser Anna Lubiw and his father Martin Demaine solved the fold-and-cut problem. The group proved that any collection of line segments, any shape or any collection of shapes with straight edges can be cut from a flat-folded paper with a single straight cut—and they provided an algorithm to determine how to do so.
If you haven’t already, I encourage you to try cutting Timmy’s one-cut snowflake. As a warm-up, you can try to get a one-cut hexagon and then try a one-cut rectangle. These puzzles are easier if you use paper thin enough to see through; failing that, I recommend drawing the shape on both sides of the paper such that they match up. The key is to fold all the edges of the shape onto a single line and to make sure nothing else is in the way of that line, or else you’ll cut more than you wanted.
First, we make the problem simpler by using the symmetries of the snowflake. Every snowflake has six lines of reflectional symmetry around its center, and so, by folding the paper along those symmetry lines—first in half, then in thirds around the midpoint of the folded line and then in half again—we put all twelve identical sections of the snowflake on top of one another, which reduces the problem to folding up just one of the sections into a line. From here you could cut many varying shapes from your piece of paper and get a beautiful snowflake (try it!). But we want Timmy’s snowflake, and we only want to cut once. With some trial and error, we can put our five remaining line segments into one line. Here’s how I did it.
Fold in alternating directions along the blue dashed lines, then make one cut along the red and voilà!
For more information about the history behind fold-and-cut problems and the algorithms that solve them, check out Erik Demaine’s website.
Share your own one-cut wonders with us at games@sciam.com! If you can't see the two puzzle answer reveals above, visit this page in a web browser.
