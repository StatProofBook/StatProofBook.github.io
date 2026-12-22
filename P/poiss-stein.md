---
layout: proof
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-22 22:00:00

title: "Stein characterization of the Poisson distribution"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Poisson distribution"
theorem: "Stein characterization"

sources:
  - authors: "Charles Bordenave"
    year: 2016
    title: "Lecture notes on random graphs and probabilistic combinatorial optimization"
    in: "Section 2.2, Poisson approximation"
    url: "https://www.math.univ-toulouse.fr/~bordenave/coursRG.pdf#page=25"

proof_id: "P600"
shortcut: "poiss-stein"
username: "916daigo"
---


**Theorem:** Let $X$ be a non-negative integer-valued [random variable](/D/rvar) with finite mean, and let $\lambda>0$. Then $X$ has the [Poisson distribution](/D/poiss) with parameter $\lambda$ if and only if, for every bounded function $g:\mathbb{N}_0\to\mathbb{R}$,

$$ \label{eq:poiss-stein}
\mathrm{E}[Xg(X)]=\lambda\,\mathrm{E}[g(X+1)] \; .
$$

**Proof:** Both expectations exist since $g$ is bounded and $\mathrm{E}[X]<\infty$. Write $p_k=\mathrm{Pr}(X=k)$.

Suppose first that $X$ is Poisson with parameter $\lambda$. The [mass function](/P/poiss-pmf) gives $k p_k=\lambda p_{k-1}$ for every $k\geq1$. Since the term at zero vanishes, absolute convergence permits the index shift

$$ \label{eq:poiss-stein-shift}
\begin{aligned}
\mathrm{E}[Xg(X)]
&=\sum_{k=1}^{\infty}k p_k g(k)\\
&=\lambda\sum_{j=0}^{\infty}p_j g(j+1)
=\lambda\,\mathrm{E}[g(X+1)] \; .
\end{aligned}
$$

Conversely, assume the identity holds for every bounded $g$. For any fixed $k\geq1$, choose $g$ to be the indicator of the singleton $\{k\}$. The left side is $k p_k$ and the right side is $\lambda p_{k-1}$. Iterating this recurrence gives $p_k=p_0\lambda^k/k!$. Normalization fixes the initial mass:

$$ \label{eq:poiss-stein-normalize}
1=\sum_{k=0}^{\infty}p_k=p_0\sum_{k=0}^{\infty}\frac{\lambda^k}{k!}=p_0e^\lambda \; .
$$

Hence $p_0=e^{-\lambda}$ and $p_k=e^{-\lambda}\lambda^k/k!$ for every $k\geq0$, as required.
