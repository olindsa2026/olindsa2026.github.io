---
title: "Day 24: Cryptography After P versus NP"
toc_sticky: true
published: true
---

> This is a fast-moving story.  Some of the most important claims (e.g., what the new lattice results do and don't mean) are still being digested by cryptographers, so treat the details provisionally.
{: .notice--warning}

## Where We Left Off

Last class we ended with factoring.  Multiplying two primes is fast, but recovering the primes from their product appears to be very hard.  Here's the demo again in case you want another go.

<div class="factoring-race" data-digits="7"></div>
<script src="{{ '/assets/js/pvsnp-partition.js' | relative_url }}"></script>

We also noted two things that are easy to mix up:

* Factoring is in NP (a proposed factor can be checked with one division), but it is **not** known to be NP-complete.  So even a proof that P ≠ NP would not prove factoring is hard.
* If P = NP, factoring would be easy, and much of today's cryptography would stop being secure.

Today we're going to look at what "much of today's cryptography" actually means, why the world is in the middle of replacing it, and what happened this week.

## Super Quick Explanation of RSA

RSA is the classic example of public-key encryption built on factoring.  Here is a toy version.

1. Pick two primes.  We'll use $p = 5$ and $q = 11$, so $n = pq = 55$.
2. Compute $\varphi(n) = (p - 1)(q - 1) = 40$.
3. Pick a public exponent $e$ that shares no factors with $40$.  We'll use $e = 3$.
4. Find the private exponent $d$ with $e \cdot d \equiv 1 \pmod{40}$.  Here $d = 27$, since $3 \cdot 27 = 81 = 2 \cdot 40 + 1$.

> In practice, almost everyone uses the prime $e = 65537 = 2^{16} + 1$ (see [the Wikipedia page](https://en.wikipedia.org/wiki/RSA_cryptosystem) for details).  Because it is prime, it shares no factors with $\varphi(n)$ unless $65537$ happens to divide $p - 1$ or $q - 1$ (and those primes can just be rejected during key generation).  Its binary representation has only two 1s, so encrypting with repeated squaring takes just 17 multiplications.  It is also large enough to avoid the attacks that work against very small exponents like $e = 3$.
{: .notice--info}

The **public key** is $(n, e) = (55, 3)$.  Anyone can use it to encrypt.  The **private key** is $d = 27$.

* To encrypt the message $m = 7$: $c = m^e \bmod n = 7^3 \bmod 55 = 343 \bmod 55 = 13$.
* To decrypt: $c^d \bmod n = 13^{27} \bmod 55 = 7$.

> **Exercise 1**
>
> * Suppose you are an attacker and you know only the public key $(55, 3)$.  How could you figure out $d$?  (Hint: what do you need to know to compute $\varphi(n)$?)
> * Real RSA keys use an $n$ with about 617 decimal digits (2048 bits).  Why does that make your attack from the first part hopeless with any known classical algorithm?
{: .notice--success}

{% capture solution %}
* If you can factor $55 = 5 \cdot 11$, you can compute $\varphi(55) = 40$ and then solve $3d \equiv 1 \pmod{40}$ for $d$, exactly as the key's owner did.  The whole security of RSA rests on factoring $n$ being hard.
* The best known classical factoring algorithm (the general number field sieve) is sub-exponential but super-polynomial in the number of digits.  For 2048-bit keys it is far out of reach.
{% endcapture %}
{% include solution.html content=solution %}

## The Quantum Problem

In 1994, Peter Shor found a **quantum algorithm** that factors integers in polynomial time.  A variant of it also breaks elliptic-curve cryptography (ECC), the other big family of public-key systems in use today.  This doesn't contradict anything from last class: factoring isn't known to be NP-complete, and quantum computers aren't believed to solve NP-complete problems efficiently either.  Factoring just turns out to have special structure (it can be reduced to finding the period of a function) that a quantum computer can exploit.

Nobody has yet built a quantum computer big and reliable enough to run Shor's algorithm on a real RSA key.  So why is everyone worried *now*?

* **Harvest now, decrypt later.**  An adversary can record encrypted traffic today and store it until a large quantum computer exists.  Anything that needs to stay secret for 10+ years is already at risk.
* **Migrations are slow.**  Replacing the cryptography inside every browser, server, phone, and smart card takes many years.

## Post-Quantum Cryptography

**Post-quantum cryptography** (PQC) means public-key cryptography that runs on ordinary computers but is believed to be secure even against attackers with quantum computers.  It doesn't use any quantum physics.  It just builds on math problems that we don't know how to solve efficiently with either kind of computer.

In 2024, NIST (the US standards body) published the first PQC standards after an eight-year public competition:

| Standard | Name | Use | Based on |
| --- | --- | --- | --- |
| FIPS 203 | ML-KEM (formerly Kyber) | establishing a shared key | module lattices |
| FIPS 204 | ML-DSA (formerly Dilithium) | digital signatures | module lattices |
| FIPS 205 | SLH-DSA (formerly SPHINCS+) | digital signatures | hash functions |

In 2025 NIST also picked HQC, which is based on error-correcting codes, as a backup to ML-KEM.  The point of HQC is to have something that *isn't* a lattice in case lattices turn out to be weaker than we think.  (Keep that in mind for the next section.)

ML-KEM is already deployed widely.  Most major browsers and many big websites now set up connections using a **hybrid** of a classical algorithm and ML-KEM.  An attacker has to break *both* to read the traffic.

### What is a lattice problem?

Here is the core idea behind ML-KEM, a problem called **Learning With Errors** (LWE).  Pick a secret vector $s$.  Publish a bunch of random linear equations in $s$, but add a little bit of random noise to each answer.  Everything is done mod $q$.

Here is a tiny example with $q = 13$ and a secret $s = (s_1, s_2)$.  Each right-hand side is off by at most $1$ (mod $13$).

$$
\begin{aligned}
2 s_1 + 1 s_2 &\approx 12 \pmod{13} \\
4 s_1 + 7 s_2 &\approx 7 \pmod{13} \\
1 s_1 + 6 s_2 &\approx 7 \pmod{13} \\
5 s_1 + 2 s_2 &\approx 0 \pmod{13}
\end{aligned}
$$

> **Exercise 2**
>
> * If there were no noise, how would you find $s$?  What would the runtime be for $n$ unknowns?
> * Try that approach anyway: treat the first two equations as exact and solve them.  Do you get an $s$ that fits all four equations to within $1$?
{: .notice--success}

{% capture solution %}
* Without noise, this is just a system of linear equations, and Gaussian elimination solves it in $\Theta(n^3)$, which is polynomial.
* Solving the first two equations exactly gives $s = (9, 7)$, which does **not** fit the other two.  The true secret is $s = (3, 5)$ (the noise values were $+1, -1, 0, +1$), and it is the only secret within $1$ of all four equations.  The noise breaks elimination, because elimination combines equations, and that combines (and amplifies) their errors.
{% endcapture %}
{% include solution.html content=solution %}

With only $13^2 = 169$ possible secrets you can brute-force this one.  In a real lattice encryption algorithm, the vector $s$ has hundreds of entries with many choices per entry, which makes brute-force attacks infeasible.

### From hard problem to encryption

Suppose Bob wants to send Alice a secret message.  Alice publishes a list of noisy equations like the ones above.  Sharing them is safe as long as she keeps $s$ to herself.  To send one bit, Bob picks a random handful of Alice's equations, keeps his choice secret, and adds them together.  The result is a new noisy equation.  If the bit is $1$, he also adds a large adjustment (about $q/2$) to its right-hand side.  If the bit is $0$, he leaves it alone.  Then he sends the combined equation to Alice.

An eavesdropper sees the combined equation but can't tell whether the adjustment was added.  Without $s$, it just looks like another noisy equation.  Alice knows $s$, so she can work out what the right-hand side *should* be.  If Bob's value is close to that, the bit was $0$.  If it's off by about $q/2$, the bit was $1$.  The noise is small, so it never gets mistaken for the big adjustment.  Bob repeats this for every bit of his message.

There's a nice geometric picture behind LWE.  A **lattice** is the set of all integer combinations of some basis vectors, so it looks like an infinite grid of points (possibly a skewed one).  Breaking LWE turns out to be closely related to the **closest vector problem**: given a point that is *near* the lattice, find the nearest lattice point.  That should sound familiar.  It is nearest neighbor search!  In 2 dimensions it's easy.  But remember what happened to your k-d trees as the dimension grew.  Lattice cryptography lives in hundreds of dimensions, where nobody knows how to search efficiently.

The "M" in ML-KEM stands for **module**.  To make keys smaller and faster, ML-KEM doesn't use a completely random lattice.  It uses one with a lot of algebraic structure (built from polynomials of degree $256$).  Structure is great for efficiency, but structure is also exactly what Shor's algorithm exploited in factoring.  Cryptographers have long debated whether this extra structure could be a weakness.

## This Week: Anthropic's Lattice Results

On November 30, 2026, Anthropic released four papers on lattice cryptography.  According to Anthropic, the results were discovered by an internal research Claude model, and the proofs were formalized (checked by a computer) in the Lean proof assistant, also written by AI models.  Drafts were shared with outside cryptographers and the US government before release.

**The headline result** (from the paper *Galactic quasi-polynomial quantum algorithms for integral and module lattices*) is a new **quantum** algorithm for certain structured lattice problems, including versions of Module-LWE, the kind of problem behind ML-KEM and ML-DSA.  Its runtime is *quasi-polynomial* in the ring degree, roughly $2^{O((\log n)^2)}$ for fixed rank.  That is much faster than the exponential runtime of the best previously known attacks, at least asymptotically.

> **What's a "galactic" algorithm?**  The term (coined by Richard Lipton and Ken Regan) describes an algorithm with a better asymptotic runtime than the alternatives, but one that only wins on inputs so enormous they will never come up on Earth.  The hidden constants or lower-order terms are so large that for any input you could actually store, the "slower" algorithm is faster.  You've seen a milder version of this already: Strassen's algorithm beats the $\Theta(n^3)$ approach only once matrices get big enough.  The asymptotically fastest known matrix multiplication algorithms (with exponents around $2.37$) are fully galactic, and nobody uses them in practice.  Galactic algorithms still matter, because they show what is possible, and later work sometimes makes them practical.
{: .notice--info}

**What it does *not* do:**

* It does **not** break ML-KEM or ML-DSA as deployed.  It only kicks in when the ring degree is astronomically large (hence "galactic").  ML-KEM fixes the degree at $256$.  Trail of Bits estimates the attack would need more than roughly $2^{1000}$ operations against real parameters.
* It is a **quantum** algorithm, so it needs a large quantum computer that doesn't exist yet.  Anthropic reports finding **no** improvement to classical attacks on any mainstream lattice system.
* The other three papers push in the *opposite* direction.  They strengthen the theoretical case for lattice cryptography based on *unstructured* lattices (plain LWE without the module structure).

**Why it still matters:**

* It is the first concrete evidence that the extra algebraic structure in module lattices can help a quantum attacker.  This is the very worry described above.  "Asymptotic and impractical today" is how many big cryptanalytic breaks start.  Attacks only get better.
* The expert advice so far is to **keep migrating** to PQC, use **hybrid** schemes, and build **cryptographic agility** (the ability to swap algorithms quickly).  Some groups also recommend combining schemes built on *different* foundations (for example, lattices plus codes, or lattices plus hashes), so that one mathematical surprise doesn't break everything.
* It's a striking example of AI doing original research in theoretical computer science, with machine-checked proofs that don't rely on trusting the AI.

> **Exercise 3 (discuss with a partner)**
>
> * The new algorithm is quasi-polynomial, $2^{O((\log n)^2)}$.  Where does that sit between polynomial ($n^k$) and exponential ($2^n$)?  Why can an algorithm with a "better" growth rate still be useless in practice?  (Think back to Strassen's algorithm versus the $\Theta(n^3)$ approach.)
> * Why does it matter that the proofs were checked in Lean rather than just written up as a paper?
> * If you were in charge of security for a hospital's records system, what would you do differently after this week's news, if anything?
{: .notice--success}

Further reading:

* [Answering your questions about Anthropic's lattice cryptography results (Trail of Bits)](https://blog.trailofbits.com/2026/12/01/answering-your-questions-about-anthropics-lattice-cryptography-results/): a clear, practical explainer.
* [The Hacker News coverage](https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html): includes reactions from other cryptographers.
* [The papers and Lean proofs](https://github.com/anthropics/formal-math/tree/main/lattices)
