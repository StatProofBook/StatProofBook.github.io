---
layout: proof
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-14 06:59:20

title: "Cumulative distribution function of the Wald distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Wald distribution"
theorem: "Cumulative distribution function"

sources:
  - authors: "Giner, Göknur and Smyth, Gordon K."
    year: 2016
    title: "statmod: Probability Calculations for the Inverse Gaussian Distribution"
    in: "The R Journal"
    url: "https://rjournal.github.io/articles/RJ-2016-024/"

proof_id: "P591"
shortcut: "wald-cdf"
username: "916daigo"
---


**Theorem:** Let $X$ have a [Wald distribution](/D/wald) with drift $\gamma > 0$ and threshold $\alpha > 0$. Write $\Phi$ and $\varphi$ for the [standard normal](/D/snorm) distribution function and density. The [cumulative distribution function](/D/cdf) is zero for $x \leq 0$. For $x > 0$ it is

$$ \label{eq:wald-cdf}
F_X(x) = \Phi\left(\frac{\gamma x-\alpha}{\sqrt{x}}\right)
+ \exp[2\alpha\gamma] \, \Phi\left(-\frac{\gamma x+\alpha}{\sqrt{x}}\right) \; .
$$

**Proof:** Denote the two normal arguments by $u$ and $v$, respectively. Both tend to $-\infty$ as $x$ decreases to zero, so the proposed expression has the correct lower limit. Since $v^2-u^2=4\alpha\gamma$, we have $\exp[2\alpha\gamma]\varphi(v)=\varphi(u)$. Differentiating the expression gives

$$ \label{eq:wald-cdf-deriv}
\begin{aligned}
\varphi(u)u' + \exp[2\alpha\gamma]\varphi(v)v'
&= \varphi(u) \frac{\mathrm{d}}{\mathrm{d}x}(-2\alpha x^{-1/2}) \\
&= \frac{\alpha}{\sqrt{2\pi x^3}}
\exp\left[-\frac{(\gamma x-\alpha)^2}{2x}\right] \; .
\end{aligned}
$$

This is the [Wald density](/P/wald-pdf) on its entire positive support. Integrating from zero proves the formula.
