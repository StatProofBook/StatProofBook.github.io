---
layout: proof
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-14 06:41:00

title: "Kullback-Leibler divergence between two Pareto distributions"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Pareto distribution"
theorem: "Kullback-Leibler divergence"

sources:
  - authors: "Millard, Steven P."
    year: 2023
    title: "The Pareto Distribution"
    in: "EnvStats, R package documentation, version 2.8.1"
    url: "https://search.r-project.org/CRAN/refmans/EnvStats/html/Pareto.html"

proof_id: "P590"
shortcut: "pareto-kl"
username: "916daigo"
---


**Theorem:** Let $P$ and $Q$ be [Type I Pareto distributions](/D/pareto) with respective lower endpoints $m,s > 0$ and shapes $a,b > 0$. Using natural logarithms, their [Kullback-Leibler divergence](/D/kl) is

$$ \label{eq:pareto-kl}
\mathrm{KL}[P||Q] = \begin{cases}
\ln(a/b) + b/a - 1 + b\ln(m/s) & m \geq s \\
+\infty & m < s \; .
\end{cases}
$$

**Proof:** If $m < s$, then $P$ assigns probability $1-(m/s)^a > 0$ to $[m,s)$, whereas $Q$ assigns it zero probability. The divergence is therefore infinite.

Suppose $m \geq s$. Differentiating the two [survival functions](/D/pareto) and changing signs gives densities $p(x) = a m^a x^{-a-1}$ and $q(x) = b s^b x^{-b-1}$ for $x > m$. Hence

$$ \label{eq:pareto-kl-ratio}
\ln\frac{p(x)}{q(x)} = \ln(a/b) + b\ln(m/s) + (b-a)\ln(x/m) \; .
$$

For $X$ distributed according to $P$, the [Pareto transformation](/P/pareto-exp) gives $\ln(X/m)$ an exponential distribution with [mean](/P/exp-mean) $1/a$. Thus the log ratio is integrable under $P$. Taking its expectation yields the finite branch since $(b-a)/a = b/a - 1$.
