---
layout: proof
mathjax: true

author: "vettive8"
date: 2026-12-02 14:26:47

title: "Quantiles minimize expected asymmetric absolute loss"
chapter: "General Theorems"
section: "Probability theory"
topic: "Measures of central tendency"
theorem: "Quantiles minimize expected asymmetric absolute loss"

sources:
  - authors: "Tilmann Gneiting"
    year: 2011
    title: "Quantiles as optimal point forecasts"
    in: "International Journal of Forecasting"
    pages: "vol. 27, no. 2, pp. 197–207"
    doi: "10.1016/j.ijforecast.2009.12.015"
    url: "https://doi.org/10.1016/j.ijforecast.2009.12.015"

proof_id: "P612"
shortcut: "quant-aal"
username: "vettive8"
---

**Theorem.** Let $X$ be a real-valued [random variable](/D/rvar) with $\mathrm{E}|X|<\infty$ and cumulative distribution function $F$. Suppose underestimating $X$ costs $u>0$ per unit and overestimating it costs $v>0$ per unit. With $z_+=\max(z,0)$, the expected cost of an estimate $a\in\mathbb R$ is

$$
R(a)=\mathrm{E}\big[u(X-a)_+ + v(a-X)_+\big].
$$

Set $\tau=u/(u+v)$. The minimizers of $R$ are exactly the $\tau$-quantiles, including ties and point masses:

$$
\underset{a\in\mathbb R}{\operatorname{argmin}}\,R(a)
=\{a\in\mathbb R:F(a-)\leq\tau\leq F(a)\},
\qquad F(a-)=\Pr(X<a).
$$

**Proof.** Fix an outcome $x$. As a function of $a$, its cost has slope $-u$ below $x$ and $v$ above $x$. At $a=x$, the left slope is $-u$ and the right slope is $v$. Because the slopes are nondecreasing, the cost is convex. Every difference quotient is bounded in absolute value by the constant $\max(u,v)$. Hence dominated convergence permits taking the left and right derivatives inside the expectation. The different slopes at a tie give

$$
\begin{aligned}
R'_-(a)&=v\Pr(X<a)-u\Pr(X\ge a)=(u+v)F(a-)-u,\\
R'_+(a)&=v\Pr(X\le a)-u\Pr(X>a)=(u+v)F(a)-u .
\end{aligned}
$$

The first-moment assumption makes $R(a)$ finite for each $a$, and taking expectations preserves convexity. A finite convex function of one variable is minimized at $a$ precisely when $R'_-(a)\leq 0\leq R'_+(a)$. Substituting the slopes and dividing by $u+v$ gives $F(a-)\leq\tau\leq F(a)$, as claimed. When $u=v$, this recovers the [median as a minimizer of mean absolute error](/P/med-mae).

**Example.** A bakery loses four dollars per loaf of unmet demand and one dollar per leftover loaf. Suppose demand is 80 loaves with probability $0.75$ and 100 with probability $0.25$. The target quantile is $4/(4+1)=0.8$. Since $F(80)=0.75$ and $F(100)=1$, the optimal batch is 100. Baking 80 gives an expected cost of $0.25\cdot20\cdot4=20$ dollars per day. Baking 100 gives an expected cost of $0.75\cdot20\cdot1=15$ dollars per day.

*Preparation note.* OpenAI Codex drafted this proof. The submitter describes the configuration as “6.2 Astra Ultra Fast Mode (best model allowed for the public).”
