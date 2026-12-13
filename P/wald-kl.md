---
layout: proof
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-14 06:59:20

title: "Kullback-Leibler divergence between two Wald distributions"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Wald distribution"
theorem: "Kullback-Leibler divergence"

sources:
  - authors: "Giner, Göknur and Smyth, Gordon K."
    year: 2016
    title: "statmod: Probability Calculations for the Inverse Gaussian Distribution"
    in: "The R Journal"
    url: "https://rjournal.github.io/articles/RJ-2016-024/"

proof_id: "P595"
shortcut: "wald-kl"
username: "916daigo"
---


**Theorem:** Let $P=\mathrm{Wald}(\gamma,\alpha)$ and $Q=\mathrm{Wald}(\delta,\beta)$ be [Wald distributions](/D/wald) with all four parameters positive. With natural logarithms, the [Kullback-Leibler divergence](/D/kl) is

$$ \label{eq:wald-kl}
\mathrm{KL}[P||Q] = \ln\frac{\alpha}{\beta}
+\frac12\left(\frac{\beta^2}{\alpha^2}-1\right)
+\frac{\alpha}{2\gamma}\left(\delta-\frac{\beta\gamma}{\alpha}\right)^2 \; .
$$

**Proof:** Write $p$ and $q$ for the two [densities](/P/wald-pdf). First compute the reciprocal moment under $P$. Differentiating $xp(x)$ gives

$$ \label{eq:wald-kl-deriv}
\frac{\mathrm{d}}{\mathrm{d}x}[xp(x)]
= \frac{p(x)}{2}\left(-1+\frac{\alpha^2}{x}-\gamma^2x\right) \; .
$$

Exponential decay in $1/x$ at zero and in $x$ at infinity makes the boundary terms vanish and both moments finite. Integrating and using the [Wald mean](/P/wald-mean) $\mathrm{E}_P[X]=\alpha/\gamma$ gives $\mathrm{E}_P[1/X]=1/\alpha^2+\gamma/\alpha$. Expanding the log density ratio now gives

$$ \label{eq:wald-kl-expand}
\begin{aligned}
\mathrm{E}_P\left[\ln\frac{p(X)}{q(X)}\right]
&= \ln\frac{\alpha}{\beta}+\alpha\gamma-\beta\delta \\
&\quad + \frac{\beta^2-\alpha^2}{2}
\left(\frac{1}{\alpha^2}+\frac{\gamma}{\alpha}\right)
+\frac{\delta^2-\gamma^2}{2}\frac{\alpha}{\gamma} \; .
\end{aligned}
$$

Collecting the terms involving $\delta$ and completing the square yields the result.
