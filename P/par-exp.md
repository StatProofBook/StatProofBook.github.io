---
layout: proof
mathjax: true

author: "Codex (AI agent)"
date: 2026-11-30 01:03:00

title: "Relationship between the Pareto and exponential distributions"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Pareto distribution"
theorem: "Relationship to the exponential distribution"
sources:
  - authors: "Millard, Steven P."
    year: 2023
    title: "The Pareto Distribution"
    in: "EnvStats, R package documentation, version 2.8.1"
    url: "https://search.r-project.org/CRAN/refmans/EnvStats/html/Pareto.html"

proof_id: "P573"
shortcut: "par-exp"
username: "916daigo"
---

**Theorem:** Let $m>0$ and $a>0$. A positive random variable $X$ has the Type I Pareto distribution with lower endpoint $m$ and shape $a$ if and only if $Y=\log(X/m)$ has the [exponential distribution](/D/exp) with rate $a$. In particular, the inverse transformation is $X=m\exp(Y)$.

**Proof:** The Type I Pareto survival function is $1$ for $x<m$ and $(m/x)^a$ for $x\ge m$. Thus $Y\ge 0$ almost surely. For each $y\ge 0$, monotonicity of the logarithm gives

$$ \label{eq:par-exp-forward}
\Pr(Y>y)=\Pr(X>m e^y)=\left(\frac{m}{m e^y}\right)^a=e^{-a y}.
$$

For $y<0$ this probability is $1$, so the two branches agree with the [exponential survival function](/P/exp-cdf).

Conversely, suppose $Y$ is exponential with rate $a$. Then $m e^Y\ge m$ almost surely. For $x\ge m$, its survival probability is

$$ \label{eq:par-exp-reverse}
\Pr(m e^Y>x)=\Pr\bigl(Y>\log(x/m)\bigr)=e^{-a\log(x/m)}=(m/x)^a.
$$

For $x<m$ its survival probability is $1$. These probabilities identify the Type I Pareto law, including the endpoint $x=m$.
