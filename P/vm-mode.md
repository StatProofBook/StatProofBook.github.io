---
layout: proof
mathjax: true

author: "fkaleo"
affiliation: ""
e_mail: ""
date: 2026-11-30 10:02:09

title: "Mode of the von Mises distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "von Mises distribution"
theorem: "Mode"

sources:

proof_id: "P591"
shortcut: "vm-mode"
username: "fkaleo"
---


**Theorem:** Let $X$ be a [circular random variable](/D/rvar-circ) following a [von Mises distribution](/D/vm) with circular mean $\mu \in \mathbb{R}$ and reciprocal dispersion $\kappa > 0$:

$$ \label{eq:vm}
X \sim \mathrm{vM}(\mu,\kappa) \; .
$$

Then, its unique [mode](/D/mode) in $[0,2\pi)$ is

$$ \label{eq:vm-mode}
m = \mu - 2\pi \left\lfloor \frac{\mu}{2\pi} \right\rfloor
$$

where $\left\lfloor x \right\rfloor$ is the floor function.


**Proof:** The angle $m$ lies in $[0,2\pi)$ by the defining property of the floor function. Since $m-\mu$ is an integer multiple of $2\pi$, we have $\cos(m-\mu) = 1$. For any $x \in [0,2\pi)$, using the [von Mises density](/P/vm-pdf), we therefore have

$$ \label{eq:vm-mode-ratio}
\begin{split}
\frac{f_X(x)}{f_X(m)}
&= \frac{\exp[\kappa \cos(x-\mu)]}{\exp[\kappa \cos(m-\mu)]} \\
&= \exp[\kappa(\cos(x-\mu)-1)] \\
&\leq 1 \; .
\end{split}
$$

Because $\kappa > 0$, equality holds, if and only if $\cos(x-\mu) = 1$, or equivalently $x = \mu + 2\pi k$ for some $k \in \mathbb{Z}$. The interval $[0,2\pi)$ contains exactly one such representative, namely $m$. In particular, if $\mu$ is a multiple of $2\pi$, the maximizing value is $0$.