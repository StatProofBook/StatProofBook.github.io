---
layout: proof
mathjax: true

author: "Emptybiu"
affiliation: ""
e_mail: ""
date: 2026-12-19 16:02:00

title: "A beta-mixture confidence sequence for a Bernoulli success probability"
chapter: "Statistical Models"
section: "Count data"
topic: "Binomial observations"
theorem: "Beta-mixture confidence sequence"

sources:
  - authors: "Pace, L. and Salvan, A."
    year: 2020
    title: "Likelihood, Replicability and Robbins' Confidence Sequences"
    in: "arXiv:2002.03658v1"
    pages: "Section 4, Example 3, pp. 13–14"
    url: "https://arxiv.org/abs/2002.03658v1"

proof_id: "P649"
shortcut: "bin-cs"
username: "Emptybiu"
---


**Theorem:** Let $X_1,X_2,\ldots$ be independent [Bernoulli](/D/bern) observations with common success probability $p \in [0,1]$. Put $S_n = \sum_{i=1}^n X_i$. Fix $a,b > 0$ and $0 < \alpha < 1$ before observing the data. With $\mathrm{B}$ denoting the [beta function](/D/beta) and $0^0 = 1$, define

$$ \label{eq:bin-cs}
C_n = \left\{q \in [0,1] :
q^{S_n}(1-q)^{n-S_n} \geq
\alpha \, \frac{\mathrm{B}(a+S_n,b+n-S_n)}{\mathrm{B}(a,b)}
\right\} \; .
$$

Each $C_n$ is a nonempty closed interval. Together these intervals form a confidence sequence, i.e.,

$$ \label{eq:bin-cs-coverage}
\Pr_p\!\left(p \in C_n \text{ for every } n \geq 1\right) \geq 1-\alpha \; .
$$

The [fixed-sample binomial interval](/P/bin-ci) gives a guarantee for a prespecified sample size. Here, if $T$ is any almost surely finite stopping time based on the observations, simultaneous coverage implies $p \in C_T$ and hence $\Pr_p(p \in C_T) \geq 1-\alpha$.


**Proof:** For an ordered binary string $x$ of length $n$ with $s$ ones, its probability under success probability $q$ is $L_q(x)=q^s(1-q)^{n-s}$. Averaging over a [beta distribution](/D/beta) gives the string probability

$$ \label{eq:bin-cs-mixture}
M(x) = \int_0^1 L_q(x)
\frac{q^{a-1}(1-q)^{b-1}}{\mathrm{B}(a,b)} \, \mathrm{d}q
= \frac{\mathrm{B}(a+s,b+n-s)}{\mathrm{B}(a,b)} \; .
$$

There is no binomial coefficient because $x$ specifies the order of all outcomes. The maximum of $L_q(x)$ over $[0,1]$ is at least its average $M(x)>0$. Hence \eqref{eq:bin-cs} contains a maximizer. For $0<s<n$, the derivative of $\log L_q(x)$ on $(0,1)$ is $(s-nq)/(q(1-q))$, so the likelihood increases up to $s/n$ and decreases thereafter. For $s=0$ or $s=n$ it is monotone. In each case continuity makes the indicated set a closed interval.

Fix $p$ and a positive integer $N$. Let $F_N$ consist of the strings of lengths $1$ through $N$ on which $p$ is excluded for the first time at the last observation. Membership of a string $x$ in $F_N$ implies $L_p(x)<\alpha M(x)$. No string in $F_N$ can be the beginning of a longer string in $F_N$, since that longer string would already have excluded $p$ earlier.

Consequently, for any $q$, the events that the observations begin with the respective strings in $F_N$ are disjoint. Their probabilities sum to at most one. Averaging this inequality over the same beta distribution as in \eqref{eq:bin-cs-mixture} yields

$$ \label{eq:bin-cs-budget}
\sum_{x \in F_N} M(x) =
\int_0^1 \left(\sum_{x \in F_N} L_q(x)\right)
\frac{q^{a-1}(1-q)^{b-1}}{\mathrm{B}(a,b)} \, \mathrm{d}q \leq 1 \; .
$$

Under $p$ these disjoint events exhaust all paths with an exclusion by time $N$. Thus

$$ \label{eq:bin-cs-first}
\Pr_p\!\left(p \notin C_n \text{ for some } 1 \leq n \leq N\right)
= \sum_{x \in F_N} L_p(x)
\leq \alpha \sum_{x \in F_N} M(x) \leq \alpha \; .
$$

This argument also covers $p=0$ and $p=1$ because it never divides by the probability of a string. The events on the left of \eqref{eq:bin-cs-first} increase with $N$. By continuity of probability from below, the probability of ever excluding $p$ is at most $\alpha$. Taking complements proves \eqref{eq:bin-cs-coverage}.
