---
layout: proof
mathjax: true

author: "apolmig"
affiliation: ""
e_mail: ""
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

proof_id: "P608"
shortcut: "prob-condlb"
username: "apolmig"
---


**Theorem:** Let $A$ and $B$ be [events](/D/reve) with [marginal probabilities](/D/prob-marg) $a=p(A)$ and $b=p(B)>0$. Then

$$ \label{eq:prob-condlb}
p(A\mid B)\geq\max\left\lbrace 0,\frac{a+b-1}{b}\right\rbrace .
$$

For every pair of marginal probabilities $0\leq a\leq 1$ and $0\lt b\leq 1$, some pair of events attains this bound.


**Proof:** The [definition of conditional probability](/D/prob-cond) gives $p(A\mid B)=p(A,B)/b$. By [Bonferroni's inequality](/P/bonf-ineq), $p(A,B)\geq a+b-1$. The intersection probability is also nonnegative. Dividing the larger of these two lower bounds by $b$ proves $\eqref{eq:prob-condlb}$.

To show sharpness, take $U$ [uniform on the unit interval](/D/cuni). Let $A$ be the event $U\leq a$ and $B$ the event $U\geq 1-b$. Then $p(A)=a$ and $p(B)=1-(1-b)=b$. Their intersection has probability equal to the length of the overlap,

$$ \label{eq:prob-condlb-overlap}
p(A,B)=\max\lbrace 0,a-(1-b)\rbrace=\max\lbrace 0,a+b-1\rbrace .
$$

Thus the same construction attains zero when $a+b\leq 1$ and attains $(a+b-1)/b$ when $a+b>1$.
