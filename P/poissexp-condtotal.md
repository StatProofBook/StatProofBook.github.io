---
layout: proof
mathjax: true

author: "15959130337-cmd (AI-assisted)"
affiliation: ""
e_mail: ""
date: 2026-11-30 12:00:00

title: "Conditional allocation of Poisson counts given their total"
chapter: "Statistical Models"
section: "Count data"
topic: "Poisson distribution with exposure values"
theorem: "Conditional allocation given the total"

sources:
  - authors: "Katsevich E"
    year: 2022
    title: "STAT 9610 Lecture Notes"
    in: "University of Pennsylvania"
    pages: "Chapter 5, Poisson regression and the multinomial-Poisson connection"
    url: "https://katsevich-teaching.github.io/stat-9610-fall-2022/assets/lecture-notes.pdf"

proof_id: "P573"
shortcut: "poissexp-condtotal"
username: "15959130337-cmd"
---

**Theorem:** Suppose $Y_1,\ldots,Y_k$ are independent [Poisson counts with fixed exposures](/D/poissexp) $x_i>0$ and common rate $\lambda>0$. Put $S=\sum_i Y_i$ and $E=\sum_i x_i$. For each nonnegative integer $s$, the allocation of the $s$ events among the $k$ counts has a [multinomial distribution](/D/mult):

$$ \label{eq:condalloc}
(Y_1,\ldots,Y_k)\mid S=s
\sim \mathrm{Mult}\!\left(s,\left[\frac{x_1}{E},\ldots,\frac{x_k}{E}\right]\right).
$$

In particular, the common rate affects the total but not its allocation.

**Proof:** For nonnegative integers $y_1,\ldots,y_k$ summing to $s$, independence and the [Poisson mass function](/P/poiss-pmf) give

$$ \label{eq:joint}
\Pr(Y_1=y_1,\ldots,Y_k=y_k)
=e^{-\lambda E}\lambda^s\prod_{i=1}^k\frac{x_i^{y_i}}{y_i!}.
$$

To find the mass of $S$ at $s$, sum over all such allocations. By the multinomial theorem,

$$ \label{eq:normalizer}
\sum_{y_1+\cdots+y_k=s}\prod_{i=1}^k\frac{x_i^{y_i}}{y_i!}
=\frac{(x_1+\cdots+x_k)^s}{s!}.
$$

Thus $\Pr(S=s)=e^{-\lambda E}(\lambda E)^s/s!>0$. For an allocation summing to $s$, the joint event in \eqref{eq:joint} already implies $S=s$, so division by this probability gives

$$ \label{eq:condmass}
\Pr(Y_1=y_1,\ldots,Y_k=y_k\mid S=s)
=\frac{s!}{\prod_i y_i!}\prod_{i=1}^k\left(\frac{x_i}{E}\right)^{y_i}.
$$

For an allocation not summing to $s$ the conditional probability is zero. These are exactly the multinomial probabilities in \eqref{eq:condalloc}, including $s=0$, when the all-zero allocation has probability one.
