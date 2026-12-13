---
layout: proof
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-14 06:41:00

title: "Real power moments of the Pareto distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Pareto distribution"
theorem: "Real power moments"

sources:
  - authors: "Millard, Steven P."
    year: 2023
    title: "The Pareto Distribution"
    in: "EnvStats, R package documentation, version 2.8.1"
    url: "https://search.r-project.org/CRAN/refmans/EnvStats/html/Pareto.html"

proof_id: "P588"
shortcut: "pareto-mome"
username: "916daigo"
---


**Theorem:** Let $X$ have a [Type I Pareto distribution](/D/pareto) with lower endpoint $m > 0$ and shape $a > 0$. For every real $r$,

$$ \label{eq:pareto-mome}
\mathrm{E}[X^r] = \begin{cases}
\displaystyle\frac{a m^r}{a-r} & r < a \\
+\infty & r \geq a \; .
\end{cases}
$$

**Proof:** By the [Pareto transformation](/P/pareto-exp), $Y = \ln(X/m)$ is exponentially distributed with rate $a$. Since $X^r = m^r \exp[rY]$ is nonnegative, the [exponential density](/P/exp-pdf) gives the extended expectation

$$ \label{eq:pareto-mome-int}
\mathrm{E}[X^r] = a m^r \int_0^\infty \exp[-(a-r)y] \, \mathrm{d}y \; .
$$

For $r < a$ the integral equals $1/(a-r)$. At $r = a$ the integrand is identically one, and for $r > a$ it grows exponentially. Both latter integrals diverge.

In particular, taking $r = 1$ gives a finite mean $am/(a-1)$ exactly when $a > 1$. For $a > 2$, taking $r = 2$ and subtracting the squared mean gives

$$ \label{eq:pareto-mome-var}
\mathrm{Var}[X] = \frac{a m^2}{a-2} - \left(\frac{am}{a-1}\right)^2
= \frac{a m^2}{(a-1)^2(a-2)} \; .
$$
