---
layout: proof
mathjax: true

author: "fkaleo"
affiliation:
e_mail:
date: 2026-11-30 10:02:09

title: "Mode of the von Mises distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "von Mises distribution"
theorem: "Mode"

sources:

proof_id: "P601"
shortcut: "vm-mode"
username: "fkaleo"
---


**Theorem:** Let $X$ follow a [von Mises distribution](/D/vm) with $\mu \in \mathbb{R}$ and $\kappa > 0$. Its unique [mode](/D/mode) is the direction of $\mu$. On the [angular interval](/D/rvar-circ) $[0,2\pi)$, its representative is

$$ \label{eq:vm-mode}
m = \mu - 2\pi \left\lfloor \frac{\mu}{2\pi} \right\rfloor .
$$


**Proof:** Since $m$ differs from $\mu$ by a multiple of $2\pi$, $\cos(m-\mu)=1$. The [von Mises density](/P/vm-pdf) therefore gives, for every $x \in [0,2\pi)$,

$$ \label{eq:vm-mode-ratio}
\frac{f_X(x)}{f_X(m)} = \exp\!\left(\kappa [\cos(x-\mu)-1]\right) \leq 1 .
$$

Because $\kappa>0$, equality holds exactly when $\cos(x-\mu)=1$, that is, when $x=\mu+2\pi k$ for some $k\in\mathbb{Z}$. Exactly one such angle lies in $[0,2\pi)$, namely $m$. In particular, when $\mu$ is a multiple of $2\pi$, the maximizing angle in this interval is $0$. The excluded endpoint $2\pi$ represents the same direction.
