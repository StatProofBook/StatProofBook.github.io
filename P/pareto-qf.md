---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-14 23:13:16

title: "Quantile function of the Type I Pareto distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Pareto distribution"
theorem: "Quantile function"

sources:
  - authors: "Millard, Steven P."
    year: 2023
    title: "The Pareto Distribution"
    in: "EnvStats, R package documentation, version 2.8.1"
    url: "https://search.r-project.org/CRAN/refmans/EnvStats/html/Pareto.html"

proof_id: "P588"
shortcut: "pareto-qf"
username: "yuyu-yu-yu"
---


**Theorem:** Let $X$ have a [Type I Pareto distribution](/D/pareto) with lower endpoint $m > 0$ and shape $a > 0$. For $0 < p < 1$, its [quantile function](/D/qf) is

$$ \label{eq:pareto-qf}
Q_X(p) = m (1-p)^{-1/a} \; .
$$


**Proof:** The [cumulative distribution function](/D/cdf) is the complement of the [survival function](/D/pareto). Thus $F_X(x) = 0$ for $x < m$, and

$$ \label{eq:pareto-qf-cdf}
F_X(x) = 1 - \left(\frac{m}{x}\right)^a
\quad \text{for } x \geq m \; .
$$

On $[m,\infty)$ this function increases strictly and continuously from zero towards one. Hence for each $0 < p < 1$ there is a unique solution to $F_X(x) = p$. Solving for $x$ gives

$$ \label{eq:pareto-qf-inverse}
\begin{split}
F_X(x) = p
&\iff (m/x)^a = 1-p \\
&\iff m/x = (1-p)^{1/a} \\
&\iff x = m (1-p)^{-1/a} \; .
\end{split}
$$

This solution is the quantile in \eqref{eq:pareto-qf}. Its one-sided limits are

$$ \label{eq:pareto-qf-limits}
\lim_{p \downarrow 0} Q_X(p) = m
\quad \text{and} \quad
\lim_{p \uparrow 1} Q_X(p) = +\infty \; .
$$

The distinction between limits and endpoint values matters here. At $p = 0$, every $x \leq m$ solves $F_X(x) = p$, so there is no smallest real solution. At $p = 1$, there is no finite solution.
