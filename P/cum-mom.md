---
layout: proof
mathjax: true

author: "kaito41418-ux (AI-assisted)"
affiliation: ""
e_mail: ""
date: 2026-12-02 10:42:00

title: "Joint moments and joint cumulants"
chapter: "General Theorems"
section: "Probability theory"
topic: "Other probability functions"
theorem: "Moment–cumulant relations"

sources:
  - authors: "Peter McCullagh"
    year: 1987
    title: "Tensor Methods in Statistics"
    in: "Monographs on Statistics and Applied Probability"
    pages: "section 2.3.4 and p. 76"
    url: "https://www.stat.uchicago.edu/~pmcc/tensorbook/DoverEdition.pdf"

proof_id: "P611"
shortcut: "cum-mom"
username: "kaito41418-ux"
---

**Theorem:** Let $X_1,\ldots,X_n$ be real [random variables](/D/rvar) with $\mathrm{E}\lvert X_j\rvert^n<\infty$ for every $j$, where $n\geq1$. For each nonempty subset $S$ of $\{1,\ldots,n\}$, write $m_S=\mathrm{E}\prod_{j\in S}X_j$, let $\kappa_S$ be the joint cumulant of the variables indexed by $S$, and let $\Pi(S)$ denote the set of partitions of $S$ into nonempty blocks. Then

$$ \label{eq:cum-mom}
m_S=\sum_{\pi\in\Pi(S)}\prod_{B\in\pi}\kappa_B,
\qquad
\kappa_S=\sum_{\pi\in\Pi(S)}(-1)^{\lvert\pi\rvert-1}(\lvert\pi\rvert-1)!
                 \prod_{B\in\pi}m_B .
$$

For example, the partitions of $\{1,2\}$ give $\kappa_{\{1,2\}}=\mathrm{E}(X_1X_2)-\mathrm{E}(X_1)\mathrm{E}(X_2)$, the [covariance](/D/cov). The variables may also coincide.

**Proof:** Write $\partial_B$ for differentiation once with respect to each coordinate indexed by $B$. Let $\phi(u)=\mathrm{E}\exp(i\sum_{j=1}^n u_jX_j)$ be the joint characteristic function. Its value at zero is one, so near zero we can choose the continuous branch $L(u)=\log\phi(u)$ with $L(0)=0$. The characteristic-function definition of the joint cumulant gives the second equality below:

$$ \label{eq:cum-mom-derivatives}
\partial_B\phi(0)=i^{\lvert B\rvert}m_B,\qquad
\partial_B L(0)=i^{\lvert B\rvert}\kappa_B.
$$

For the first equality, each differentiation introduces a factor $iX_j$. To justify passing these derivatives through the expectation, take $k=\lvert B\rvert$. Each $X_j$ has a finite $k$th absolute moment since $k\le n$. Hölder's inequality bounds the expected absolute product by $\prod_{j\in B}(\mathrm{E}\lvert X_j\rvert^k)^{1/k}$. The absolute value of the differentiated integrand is the product of the absolute values of the $X_j$ in $B$, independent of $u$, because the complex exponential has modulus one. Dominated convergence then gives the derivatives and their continuity.

We need one chain rule. For a smooth inner function $g(u)$ and an analytic outer function $h$, repeated differentiation in distinct coordinates gives

$$ \label{eq:cum-mom-chain}
\partial_S h(g(u))
=\sum_{\pi\in\Pi(S)} h^{(\lvert\pi\rvert)}(g(u))
                       \prod_{B\in\pi}\partial_B g(u).
$$

For one coordinate this is the ordinary chain rule. Suppose it holds for $S$ and differentiate in a new coordinate $j$. Differentiating the outer derivative produces a factor $\partial_j g$, adding the singleton block $\{j\}$ to the partition. Differentiating a factor $\partial_B g$ adds $j$ to that block instead. Every partition of $S\cup\{j\}$ arises exactly once: removing $j$ recovers both the old partition and which of the two steps produced it.

First take $g=L$ and $h=\exp$. At $u=0$, all derivatives of the outer exponential are one. Since the block sizes in a partition of $S$ sum to $\lvert S\rvert$, equations \eqref{eq:cum-mom-derivatives} and \eqref{eq:cum-mom-chain} give

$$ \label{eq:cum-mom-forward}
i^{\lvert S\rvert} m_S
=\sum_{\pi\in\Pi(S)}\prod_{B\in\pi} i^{\lvert B\rvert}\kappa_B
=i^{\lvert S\rvert}\sum_{\pi\in\Pi(S)}\prod_{B\in\pi}\kappa_B.
$$

Dividing by $i^{\lvert S\rvert}$ proves the first identity. For the second, take $g=\phi$ and $h=\log$. Differentiating $h'(z)=1/z$ another $k-1$ times gives $h^{(k)}(1)=(-1)^{k-1}(k-1)!$. Using $\phi(0)=1$ in \eqref{eq:cum-mom-chain} now gives

$$ \label{eq:cum-mom-inverse}
i^{\lvert S\rvert}\kappa_S
=\sum_{\pi\in\Pi(S)}(-1)^{\lvert\pi\rvert-1}(\lvert\pi\rvert-1)!
  \prod_{B\in\pi}i^{\lvert B\rvert}m_B.
$$

The product again contains $i^{\lvert S\rvert}$. Canceling it proves the second identity in \eqref{eq:cum-mom}. This argument uses only moments through order $n$.

<!-- Supplementary Lean verification of both formulas for arbitrary finite order under the coordinate moment assumptions. Source, axiom audit, and reproduction instructions: https://github.com/kaito41418-ux/StatProofBook.github.io/tree/490672827be81132dc6bc937912396ed49592b80/verification/cumulants -->
