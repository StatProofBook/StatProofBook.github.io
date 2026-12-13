---
layout: proof
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-14 06:41:00

title: "Maximum likelihood estimation for the Pareto distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Pareto distribution"
theorem: "Maximum likelihood estimation"

sources:
  - authors: "Millard, Steven P."
    year: 2023
    title: "The Pareto Distribution"
    in: "EnvStats, R package documentation, version 2.8.1"
    url: "https://search.r-project.org/CRAN/refmans/EnvStats/html/Pareto.html"

proof_id: "P589"
shortcut: "pareto-mle"
username: "916daigo"
---


**Theorem:** Let $x_1,\ldots,x_n$ be positive observations from an independent, identically distributed [Type I Pareto](/D/pareto) sample, with unknown lower endpoint $m > 0$ and shape $a > 0$. Use the density $a m^a x^{-a-1}$ for $x \geq m$ and zero otherwise, including the lower endpoint in the positive branch. Write $u = \min_i x_i$. If at least two observations differ, the unique [maximum likelihood estimates](/D/mle) are

$$ \label{eq:pareto-mle}
\hat{m} = u \; , \qquad
\hat{a} = \frac{n}{\sum_{i=1}^n \ln(x_i/u)} \; .
$$

If all observations coincide, the likelihood is unbounded.

**Proof:** The density follows by differentiating the [survival function](/D/pareto) with a minus sign for $x > m$ and taking its right limit at $m$. Independence gives

$$ \label{eq:pareto-mle-like}
L(m,a) = \begin{cases}
a^n m^{na} \prod_{i=1}^n x_i^{-(a+1)} & 0 < m \leq u \\
0 & m > u \; .
\end{cases}
$$

For each fixed $a > 0$ the first branch is strictly increasing in $m$, so its maximum occurs at $u$. Set $S = \sum_i \ln(x_i/u)$. The profile log likelihood and its derivatives are

$$ \label{eq:pareto-mle-profile}
\begin{aligned}
\ell(a) &= n \ln a - a S - \sum_{i=1}^n \ln x_i \; , \\
\ell'(a) &= n/a - S \; , \qquad \ell''(a) = -n/a^2 \; .
\end{aligned}
$$

Each summand of $S$ is nonnegative. If some $x_i > u$, then $S > 0$ and strict concavity makes the stationary point $n/S$ the unique global maximizer. Otherwise $S = 0$ and $L(u,a) = (a/u)^n$ tends to infinity as $a$ increases.
