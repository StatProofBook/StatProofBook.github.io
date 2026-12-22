---
layout: proof
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-22 22:00:00

title: "Probability-generating function and factorial moments of the Poisson distribution"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Poisson distribution"
theorem: "Probability-generating function and factorial moments"

sources:
  - authors: "Kyle Siegrist"
    year: "n.d."
    title: "The Poisson Distribution"
    in: "Random: Probability, Mathematical Statistics, Stochastic Processes"
    url: "https://www.randomservices.org/random/poisson/Poisson.html"

proof_id: "P598"
shortcut: "poiss-pgf"
username: "916daigo"
---


**Theorem:** Let $X$ have a [Poisson distribution](/D/poiss) with parameter $\lambda>0$. Its [probability-generating function](/D/pgf) is

$$ \label{eq:poiss-pgf}
G_X(z)=\exp\bigl(\lambda(z-1)\bigr), \qquad z\in\mathbb{C} \; .
$$

For an integer $r\geq 1$, write $x^{\underline{r}}=x(x-1)\cdots(x-r+1)$. Then

$$ \label{eq:poiss-factorial}
\mathrm{E}\bigl[X^{\underline{r}}\bigr]=\lambda^r \; .
$$

**Proof:** Substituting the [Poisson mass function](/P/poiss-pmf) into the defining series gives

$$ \label{eq:poiss-pgf-series}
G_X(z)=e^{-\lambda}\sum_{k=0}^{\infty}\frac{(\lambda z)^k}{k!}
=e^{-\lambda}e^{\lambda z} \; .
$$

The exponential series converges absolutely for every complex argument. In particular, $1$ lies strictly inside the disk of convergence, so we may differentiate the power series $r$ times and evaluate at $1$. The terms of degree less than $r$ vanish, just as $k^{\underline{r}}=0$ for $0\leq k<r$. Thus

$$ \label{eq:poiss-pgf-derivatives}
\begin{aligned}
\mathrm{E}\bigl[X^{\underline{r}}\bigr]
&=\sum_{k=r}^{\infty}\frac{k!}{(k-r)!}\,\mathrm{Pr}(X=k)\\
&=G_X^{(r)}(1)
=\left.\lambda^r e^{\lambda(z-1)}\right|_{z=1}
=\lambda^r \; .
\end{aligned}
$$

For $r=1$ this recovers the [Poisson mean](/P/poiss-mean). For $r=2$ it gives $\mathrm{E}[X(X-1)]=\lambda^2$, so the ordinary second moment is $\lambda^2+\lambda$.
