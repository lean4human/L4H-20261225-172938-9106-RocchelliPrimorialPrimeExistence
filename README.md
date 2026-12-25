# Does every primorial admit a small divisor with prime complementary sum?

## Original statement

For $n\ge1$ let $p_n$ be the $n$th prime, with $p_1=2$, and put $P_n=\prod_{j=1}^n p_j$. Let $a(n)$ count positive divisors $d$ of $P_n$ with $d<p_n$ for which $P_n/d+d$ is prime.

Is $a(n)>0$ for every integer $n\ge1$?

## Source or original work

Alain Rocchelli stated the small divisor conjecture in A394782 and then as positivity in A395412. Carlos Rivera collected the discussion. The report by jomplox gives finite checks through index 478.

## Definitions and assumptions

One may choose a different divisor for each $n$. The bound $d<p_n$ is strict.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Prime sums of complementary divisors of a primorial by Alain Rocchelli

https://raw.githubusercontent.com/oeis/oeisdata/1e1949b90910bdfb004d00629912506087e5a27a/seq/A395/A395412.seq

Paper 6b2e86b42bb559634f6961f9 / 3 / root

SHA-256: 7c71cf6727894222b615281751f7575e8b121798bb5ff002b1ce2d0173e314bd

Alain Rocchelli, OEIS A395412, revision forty seven, lines five through seven, conjecture that the count is never zero.

%N A395412 a(n) = number of integers k that make A002110(n)/A005117(k)+A005117(k) prime, A005117(k)<prime(n).
%C A395412 Number of distinct primes of the form d + P(n)/d, where P(n) is the n-th primorial A002110(n) and d<prime(n) is a divisor of P(n) and is a squarefree number (A005117).
%C A395412 Conjecture: a(n) is never equal to 0.
