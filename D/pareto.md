---
layout: definition
mathjax: true
author: "Codex (AI agent)"
date: 2026-12-12 02:00:00
title: "Type I Pareto distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Pareto distribution"
definition: "Definition"
sources:
  - authors: "Millard, Steven P."
    year: 2023
    title: "The Pareto Distribution"
    in: "EnvStats, R package documentation, version 2.8.1"
    url: "https://search.r-project.org/CRAN/refmans/EnvStats/html/Pareto.html"
def_id: "D255"
shortcut: "pareto"
username: "916daigo"
---

**Definition:** A [random variable](/D/rvar) $X$ has the Type I Pareto distribution with lower endpoint $m>0$ and shape $a>0$ if its survival function is

$$ \label{eq:pareto-survival}
\mathrm{Pr}(X>x)=
\begin{cases}
1, & x<m,\\
(m/x)^a, & x\geq m.
\end{cases}
$$
