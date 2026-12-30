---
layout: proof
mathjax: true

author: "Artemis Data Desk (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-13 03:59:34

title: "Joint moments of a centered multivariate normal vector"
chapter: "Probability Distributions"
section: "Multivariate continuous distributions"
topic: "Multivariate normal distribution"
theorem: "Isserlis' theorem"

sources:
  - authors: "Munthe-Kaas, Hans Z., Verdier, Olivier and Vilmart, Gilles"
    year: 2025
    title: "A short proof of Isserlis' theorem"
    in: "arXiv:2503.01588"
    pages: "section 1"
    url: "https://arxiv.org/abs/2503.01588"

proof_id: "P659"
shortcut: "mvn-isserlis"
username: "theyounganimation-rgb"
---


**Theorem:** Let $X\sim\mathcal{N}(0,\Sigma)$ with $\Sigma$ positive definite. Choose any coordinate indices $i_1,\ldots,i_m$, allowing repetitions. If $m$ is odd, the product of the selected coordinates has zero mean. If $m$ is even,

$$ \label{eq:mvn-isserlis-pairs}
\mathrm{E}\left[\prod_{a=1}^m X_{i_a}\right]=\sum_{\pi}\prod_{\{a,b\}\in\pi}\Sigma_{i_a i_b} \; ,
$$

where $\pi$ ranges over partitions of the positions $1,\ldots,m$ into unordered pairs.

**Proof:** In the [normal density](/P/mvn-pdf) with zero mean, replacing $x$ by $-x$ leaves the quadratic exponent unchanged. For odd $m$ this sign change negates the product. Its expectation exists because the density decays faster than any inverse power of the norm, so the expectation equals its own negative.

For even $m\ge2$ apply [Gaussian integration by parts](/P/mvn-stein) to $f(x)=\prod_{a=2}^m x_{i_a}$. Differentiation in coordinate $j$ removes one factor at a time from the positions with $i_b=j$. The product rule therefore yields

$$ \label{eq:mvn-isserlis-recursion}
\begin{split}
\mathrm{E}[X_{i_1}f(X)]&=\sum_j\Sigma_{i_1 j}\mathrm{E}[\partial_j f(X)] \\
&=\sum_{b=2}^m\Sigma_{i_1 i_b}\mathrm{E}\left[\prod_{a\ne1,b}X_{i_a}\right] \; .
\end{split}
$$

Each term chooses exactly one partner $b$ for position $1$. Applying the same rule to the remaining positions gives all pairings by induction, starting with the empty product of mean one. Every pairing occurs once because it specifies a unique partner for the first position at each step. Equal coordinate indices still occupy different positions. For example, four copies of $X_i$ give three pairings and hence $\mathrm{E}(X_i^4)=3\Sigma_{ii}^2$.
