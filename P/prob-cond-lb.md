---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
date: 2026-11-30 05:41:00

title: "Sharp lower bound on a conditional probability from the marginal probabilities"
chapter: "General Theorems"
section: "Probability theory"
topic: "Probability"
theorem: "Sharp lower bound on conditional probability"

sources:
  - authors: "Probability and Statistics (@probnstat)"
    year: 2023
    title: "Lower bound on the conditional probability of two events"
    in: "X"
    pages: "problem posted on 2023-09-14"
    url: "https://x.com/probnstat/status/1702414101597888677"

proof_id: "P592"
shortcut: "prob-cond-lb"
username: "apolmig"
---


**Theorem:** Let $A$ and $B$ be [events](/D/reve) with [marginal probabilities](/D/prob-marg) $a=\Pr(A)$ and $b=\Pr(B)>0$. Then

$$ \label{eq:prob-cond-lb}
\Pr(A\mid B)\geq\max\left\lbrace 0,\frac{a+b-1}{b}\right\rbrace .
$$

For every pair of marginal probabilities $0\leq a\leq 1$ and $0<b\leq 1$, some pair of events attains this bound.

**Proof:** The [definition of conditional probability](/D/prob-cond) gives $\Pr(A\mid B)=\Pr(A\cap B)/b$. By [Bonferroni's inequality](/P/bonf-ineq), $\Pr(A\cap B)\geq a+b-1$. The intersection probability is also nonnegative. Dividing the larger of these two lower bounds by $b$ proves \eqref{eq:prob-cond-lb}.

To show sharpness, take $U$ [uniform on the unit interval](/D/cuni). Let $A$ be the event $U\leq a$ and $B$ the event $U\geq 1-b$. These events have probabilities $a$ and $b$. Their intersection has probability equal to the length of the overlap,

$$ \label{eq:prob-cond-lb-overlap}
\Pr(A\cap B)=\max\lbrace 0,a-(1-b)\rbrace=\max\lbrace 0,a+b-1\rbrace .
$$

Thus the same construction attains zero when $a+b\leq 1$ and attains $(a+b-1)/b$ when $a+b>1$.
