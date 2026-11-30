---
title: "Day 23: P versus NP"
toc_sticky: true
published: true
---

## Announcements

### Oral Quiz 2

Please remember to sign up for a slot for your oral quiz (link is in the [Canvas assignment page](https://olin.instructure.com/courses/1069/assignments/19926)).  This assignment may not be done late unless you are seriously ill or have a specific accommodation.

## Oral Quiz 2 Topic List (and some time for review)

As a reminder, this is the scope of the quiz.

> This quiz covers all material in the class.  If we went over something in class but didn't cover it in an assignment, it will not be on the quiz.

To help you in your studying, here are a list of things we covered in this part of the class.  There are also some [practice problems](/assignments/oralquiz_02_practice) posted.

* We continued to explore the idea of divide and conquer algorithms.  We saw some problems on [day 10](day10) that used this idea.
* You implemented Strassen's algorithm and compared its performance to the typical, $\Theta(n^3)$ approach.  We also can understand its runtime by using the master theorem.
* We learned about dynamic programming as a systematic way to solve problems (see [day 10](day10)).  We did some practice problems involving changemaking as well as stairclimbing.  On [day 11](day11) we did some more practice problems.  There are also some problems on [day 12](day12).
* You learned about the problem of DNA sequence alignment and implemented either Needleman-Wunsch or Smith-Waterman.
* We learned about the notion of [an associative array](day15) and saw two strawman methods of implementing one (association lists and array maps).  We learned about the concept of a hashing function and showed how it could be used to create an associative array (either with separate chaining or direct addressing).
* We learned about the computational complexity of various operations on a hash map.
* [We learned about the Lempel-Ziv algorithm](day16) and how it can be used as a lossless compression algorithm.
* You [implemented an associative array](../assignments/assignment_07) using a hash table.  You also either implemented Markov text analysis or Lempel-Ziv encoding.
* [You learned about the concept of a binary search tree](day17), the notion of balance in a binary search tree, and how balance relates to runtime of looking for an element in the tree.
* [You learned about red-black trees](day18), tree rotations, and how the properties of a red-black tree can be maintained by performing recoloring and rotation.
* You learned about the nearest neighbor search and k-d trees.  [You implemented your own k-d tree](../assignments/assignment_08) and explored how the runtime of k-d trees compared to brute-force search as the number of points and the dimensionality of the data change.

## P versus NP

> The foundations of theoretical computer science are absolutely shaking right now due to AI-assisted proofs (e.g., see this [expletive laden post](https://scottaaronson.blog/?p=10379) by Scott Aaronson).  I'm going to go over some of the new results in a future class, but I wanted to make sure to give you some grounding in one of the "final boss" of Millennium prize problems now that the Riemann Hypothesis has been proven.
> 
> AI usage: I used AI to create these interactive demos.  I think they are a big plus to understanding the concept of P versus NP, and I would not have had the time to build them by had.
{: .notice--warning}

Let's talk about probably the most famous problem in computer science: P versus NP (this is also one of [the Millennium Prize problems](https://en.wikipedia.org/wiki/P_versus_NP_problem)).  I'm guessing this is a problem that many folks have heard a bit about (possibly a lot about).  Let's end the semester by establishing a little bit of common knowledge regarding P and NP.

Before we define P versus NP, we need to talk about what we mean by each of these classes.  First, what is P?  We can think of P as a set of decision problems.  A decision problem is a problem where we are deciding whether something is true or false.  We haven't dealt with too many of these problems this semester, but many of the problems we've studied thus far can be cast as decision problems.

P is the set of all decision problems such that there is an algorithm to solve them in $O(n^k)$ where $n$ is the size of the input and $k$ is some constant.  That is to say, there is an algorithm that runs in polynomial time to solve the decision problem.

NP is the set of all decision problems such that there is an algorithm to **verify** a proposed solution in $O(n^k)$ where $n$ is the size of the input and $k$ is some constant.  That is to say, there is an algorithm that runs in polynomial time to verify a candidate solution to the decision problem.

To get a handle on NP problems, let's consider the partition problem (a close cousin of the 0-1 knapsack problem).  Given a bunch of weighted items, $w_1, w_2, \ldots, w_n$, determine whether there is a way to split these items into two knapsacks such that the weights of the two knapsacks are identical.  If we were given a possible solution to this problem, we could easily verify whether it was correct (how?).

### Try it: solving versus verifying

Try to solve the puzzle below, and then try checking a classmate's answer.  Pay attention to how different those two tasks feel.

<div class="partition-race" data-n="12"></div>

While we can verify a solution to this problem in polynomial time, we don't yet have a way to find a solution in polynomial time.  The obvious approach is brute force: try every possible split.  With $n$ items there are $2^n$ ways to split them, so every item you add doubles the work.  Watch your browser do it below, then add a few items.

<div class="partition-bruteforce" data-n="20"></div>

If you could find a polynomial-time algorithm for this problem, you would be a billionaire, win the Turing award, and maybe win a Fields medal.

The partition problem is part of a set of problems called [the NP-Complete problems](https://en.wikipedia.org/wiki/List_of_NP-complete_problems).  These are problems that are known to be at least as hard as any of the problems in NP.  We show that they are at least as hard using the idea of a reduction.

### Another NP-complete problem: graph 3-coloring

Here is a very different-looking NP-complete problem.  Given a graph, can you color each node red, green, or blue so that no edge connects two nodes of the same color?  Try it below, and try a bigger graph too.

<div class="graph-coloring" data-nodes="20"></div>

Notice that, just like with partition, checking a finished coloring is easy (look at each edge once), but finding one can take a lot of trial and error.  Because both problems are NP-complete, each can be *reduced* to the other.  That means that a polynomial-time algorithm for 3-coloring could be turned into a polynomial-time algorithm for partition (and for every other problem in NP).

> **Exercise**
>
> Why is 2-coloring (only red and blue) easy?  Sketch an algorithm.  What runtime does it have?
{: .notice--success}

Right now it is unknown whether the two sets P and NP are the same.  Here are two possibilities.

![A diagram showing two possible scenarios for P and NP](https://upload.wikimedia.org/wikipedia/commons/a/a0/P_np_np-complete_np-hard.svg)

Proving whether P is equal to NP has not been easy.  There have been many [papers published that purport to address the question](https://www.win.tue.nl/~wscor/woeginger/P-versus-NP.htm), but none are widely accepted in the field.  I've even heard that some journals have limits on how many papers per year someone can submit on the question of P versus NP.

### Why does anyone care? Easy one way, hard the other

A lot of modern cryptography relies on problems that are easy to check but (we believe) hard to solve.  The classic example is factoring.  Multiplying two primes is fast, but recovering the primes from their product appears to be very hard.  Try it below.

<div class="factoring-race" data-digits="7"></div>
<script src="{{ '/assets/js/pvsnp-partition.js' | relative_url }}"></script>

One caveat: factoring is in NP (a proposed factor can be checked with a single division), but it is **not** known to be NP-complete, and many researchers suspect it isn't.  So a proof that P ≠ NP would not by itself prove factoring is hard.  The other direction is what has dramatic consequences: if P = NP, then factoring (along with every other problem in NP) would have a polynomial-time algorithm, and much of today's cryptography would stop being secure.  There has been an incredible amount of speculation this past week about whether the AI-labs have cracked the factoring problem and thus defeated RSA encryption.  So far, nothing is known publicly.