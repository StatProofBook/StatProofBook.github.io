---
layout: proof
mathjax: true

author: "thejamesmack666-arch"
username: "thejamesmack666-arch"
date: 2026-12-19 17:33:00

title: "Beta limit of the beta-binomial proportion"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Beta-binomial distribution"
theorem: "Limiting distribution of the proportion"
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

proof_id: "P601"
shortcut: "betabin-limit"
---

**Theorem:** Let $X_n\sim\mathrm{BetBin}(n,\alpha,\beta)$ for each $n\geq 1$, with fixed $\alpha,\beta>0$. Then $X_n/n$ converges in distribution to a [beta random variable](/D/beta) $P\sim\mathrm{Bet}(\alpha,\beta)$. More precisely, for every $L$-Lipschitz function $h$ on $[0,1]$,

$$ \label{eq:betabin-limit}
\left|\mathrm E[h(X_n/n)]-\mathrm E[h(P)]\right|
\leq L\sqrt{\frac{\alpha\beta}
{n(\alpha+\beta)(\alpha+\beta+1)}}.
$$

**Proof:** By the [beta-binomial definition](/D/betabin), we can construct a count $Y_n$ conditional on $P$ with $Y_n\mid P\sim\mathrm{Bin}(n,P)$. Its marginal law equals that of $X_n$. This construction does not require any assumption on the dependence among the original counts.

Since $Y_n/n$ has conditional mean $P$ and conditional variance $P(1-P)/n$, taking expectations gives

$$ \label{eq:betabin-limit-error}
\begin{aligned}
\mathrm E[(Y_n/n-P)^2]
&=\frac{\mathrm E[P(1-P)]}{n}\\
&=\frac{\mathrm B(\alpha+1,\beta+1)}{n\mathrm B(\alpha,\beta)}\\
&=\frac{\alpha\beta}{n(\alpha+\beta)(\alpha+\beta+1)}.
\end{aligned}
$$

The second line integrates against the beta density and the third uses the beta function recurrence. The mean squared error tends to zero, so $Y_n/n$ converges in probability to $P$ and hence in distribution. Equality of the marginal laws transfers the distributional conclusion to $X_n/n$.

Finally, the Lipschitz condition and Cauchy–Schwarz give

$$ \label{eq:betabin-limit-bound}
\left|\mathrm E[h(Y_n/n)-h(P)]\right|
\leq L\mathrm E[|Y_n/n-P|]
\leq L\sqrt{\mathrm E[(Y_n/n-P)^2]},
$$

which gives $\eqref{eq:betabin-limit}$.
