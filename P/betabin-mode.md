---
layout: proof
mathjax: true

author: "thejamesmack666-arch"
username: "thejamesmack666-arch"
date: 2026-12-19 17:30:00

title: "Modes of the beta-binomial distribution"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Beta-binomial distribution"
theorem: "Modes"
sources:
  - authors: "Joram Soch"
    year: 2022
    title: "Beta-binomial distribution"
    in: "The Book of Statistical Proofs"
    url: "https://statproofbook.github.io/D/betabin.html"
  - authors: "Joram Soch"
    year: 2022
    title: "Probability mass function of the beta-binomial distribution"
    in: "The Book of Statistical Proofs"
    url: "https://statproofbook.github.io/P/betabin-pmf.html"

proof_id: "P598"
shortcut: "betabin-mode"
---

**Theorem:** Let $X$ have a [beta-binomial distribution](/D/betabin) with $n\geq 1$ trials and shape parameters $\alpha,\beta>0$. If both shapes exceed one, put $t=(n+1)(\alpha-1)/(\alpha+\beta-2)$. The set of modes is

$$ \label{eq:betabin-mode}
\begin{cases}
\{\lceil t\rceil-1,\lfloor t\rfloor\}, & \min(\alpha,\beta)>1,\\
\{0,\ldots,n\}, & \alpha=\beta=1,\\
\{0,n\}, & \alpha=\beta<1,\\
\{0\}, & \alpha<\beta,\ \alpha\leq 1,\\
\{n\}, & \beta<\alpha,\ \beta\leq 1.
\end{cases}
$$

In the first case the two entries coincide unless $t$ is an integer.

**Proof:** Write $p_k=\Pr(X=k)$. By the [mass function](/P/betabin-pmf) and the beta function recurrence, for $1\leq k\leq n$,

$$ \label{eq:betabin-mode-ratio}
\frac{p_k}{p_{k-1}}=\frac{(n+1-k)(\alpha+k-1)}{k(\beta+n-k)}.
$$

The sign of $p_k-p_{k-1}$ is therefore the sign of

$$ \label{eq:betabin-mode-sign}
(n+1-k)(\alpha-1)-k(\beta-1).
$$

When both shapes exceed one, this sign is that of $t-k$, with $0<t<n+1$. The masses rise up to the maximum and then fall, with one flat step precisely at integral $t$. If the shapes straddle one, including equality on just one side, all steps have the same strict sign. If both equal one, every step is flat.

When both shapes are below one, the sign expression increases strictly in $k$. Consequently no interior point can be a maximum, since that would require a nonnegative step followed by a nonpositive step. The endpoints satisfy

$$ \label{eq:betabin-mode-ends}
\frac{p_n}{p_0}=\prod_{j=0}^{n-1}\frac{\alpha+j}{\beta+j}.
$$

Each factor is above, equal to or below one according as $\alpha$ is above, equal to or below $\beta$. This gives the remaining cases.
