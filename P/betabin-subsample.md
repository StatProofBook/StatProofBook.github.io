---
layout: proof
mathjax: true

author: "thejamesmack666-arch"
username: "thejamesmack666-arch"
date: 2026-12-19 17:31:00

title: "Sampling without replacement from a beta-binomial count"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Beta-binomial distribution"
theorem: "Sampling without replacement"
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

proof_id: "P599"
shortcut: "betabin-subsample"
---

**Theorem:** Let $X\sim\mathrm{BetBin}(n,\alpha,\beta)$ be a [beta-binomial](/D/betabin) count with $\alpha,\beta>0$. Among $n$ items of which $X$ are marked, draw a uniform subset of size $m$, where $0\leq m\leq n$. If $Y$ counts marked items in the subset, then

$$ \label{eq:betabin-subsample}
Y\sim\mathrm{BetBin}(m,\alpha,\beta).
$$

**Proof:** Conditional on $X=x$, counting subsets gives
$\Pr(Y=y\mid X=x)=\binom{x}{y}\binom{n-x}{m-y}/\binom nm$
for feasible $y$. For fixed $0\leq y\leq m$, write $x=y+j$ with $0\leq j\leq n-m$. Cancelling factorials gives

$$ \label{eq:betabin-subsample-count}
\binom nx\frac{\binom xy\binom{n-x}{m-y}}{\binom nm}
=\binom my\binom{n-m}{j}.
$$

Using the [mass function](/P/betabin-pmf) and summing over $j$, we obtain

$$ \label{eq:betabin-subsample-mix}
\Pr(Y=y)=\frac{\binom my}{\mathrm B(\alpha,\beta)}
\sum_{j=0}^{n-m}\binom{n-m}{j}
\mathrm B(\alpha+y+j,\beta+n-y-j).
$$

Inserting the beta integral and moving the finite sum inside it reduces the sum to

$$ \label{eq:betabin-subsample-beta}
\begin{aligned}
&\int_0^1 p^{\alpha+y-1}(1-p)^{\beta+m-y-1}
\sum_{j=0}^{n-m}\binom{n-m}{j}p^j(1-p)^{n-m-j}\,\mathrm{d}p\\
&=\mathrm B(\alpha+y,\beta+m-y),
\end{aligned}
$$

since the inner sum equals $(p+1-p)^{n-m}=1$. Substitution gives precisely the mass function in $\eqref{eq:betabin-subsample}$.
