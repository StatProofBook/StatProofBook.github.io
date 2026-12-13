---
layout: proof
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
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

proof_id: "P586"
shortcut: "pareto-exp"
username: "916daigo"
---


**Theorem:** Let $X$ be a positive [random variable](/D/rvar) and let $m > 0$ and $a > 0$. Define

$$ \label{eq:pareto-exp}
Y = \ln(X/m) \; .
$$

Then, $X$ has a [Type I Pareto distribution](/D/pareto) with lower endpoint $m$ and shape $a$, if and only if $Y$ has an [exponential distribution](/D/exp) with rate $a$. The inverse transformation is $X = m \exp[Y]$.


**Proof:** Suppose $X$ has the [Type I Pareto distribution](/D/pareto). Since $X \geq m$ [almost surely](/D/almost-sure), $Y \geq 0$ almost surely and $\mathrm{Pr}(Y > y) = 1$ for $y < 0$. For $y \geq 0$, monotonicity gives $Y > y$, if and only if $X > m \exp[y]$. The [Pareto survival function](/D/pareto) gives

$$ \label{eq:pareto-exp-forward}
\begin{split}
\mathrm{Pr}(Y > y)
 &= \mathrm{Pr}(X > m \exp[y])\\
 &= \left(\frac{m}{m \exp[y]}\right)^a\\
 &= \exp[-a y] \; .
\end{split}
$$

Since $\mathrm{Pr}(Y > y) = 1 - F_Y(y)$, the resulting CDF is zero for $y < 0$ and $1 - \exp[-a y]$ for $y \geq 0$. This is the [exponential CDF](/P/exp-cdf) with $\lambda = a$, so $Y \sim \mathrm{Exp}(a)$.

Conversely, suppose $Y \sim \mathrm{Exp}(a)$ and set $X = m \exp[Y]$. Then $X \geq m$ [almost surely](/D/almost-sure), so $\mathrm{Pr}(X > x) = 1$ for $x < m$. For $x \geq m$, the threshold $\ln(x/m)$ is nonnegative and $X > x$ if and only if $Y > \ln(x/m)$. Using the exponential CDF, we have

$$ \label{eq:pareto-exp-reverse}
\begin{split}
\mathrm{Pr}(X > x)
 &= \mathrm{Pr}\left( Y > \ln(x/m) \right)\\
 &= 1 - F_Y\left( \ln(x/m) \right)\\
 &= \exp[-a \ln(x/m)]\\
 &= (m/x)^a \; .
\end{split}
$$

These two cases give the Type I Pareto survival function, including at $x = m$.
