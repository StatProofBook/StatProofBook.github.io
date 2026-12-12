---
layout: proof
mathjax: true

author: "Emptybiu"
affiliation: ""
e_mail: ""
date: 2026-12-05 06:43:00

title: "First two raw moments of the beta-binomial distribution"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Beta-binomial distribution"
theorem: "First two raw moments"

sources:
  - authors: "Wikipedia contributors"
    year: 2026
    title: "Beta-binomial distribution"
    in: "Wikipedia, the free encyclopedia"
    pages: "section on moments, retrieved on 2026-12-05"
    url: "https://en.wikipedia.org/wiki/Beta-binomial_distribution#Moments"

proof_id: "P583"
shortcut: "betabin-mom"
username: "Emptybiu"
---


**Theorem:** Let $X$ have a [beta-binomial distribution](/D/betabin) with $n$ trials and shape parameters $\alpha,\beta>0$. Its first two [raw moments](/D/mom-raw) are

$$ \label{eq:betabin-mom}
\begin{split}
\mathrm{E}[X] &= \frac{n\alpha}{\alpha+\beta} \, ,\\
\mathrm{E}[X^2] &= \frac{n\alpha(n\alpha+\beta+n)}
  {(\alpha+\beta)(\alpha+\beta+1)} \, .
\end{split}
$$


**Proof:** Write $P$ for the common random success probability. Given $P=p$, the count $X$ is a sum of $n$ independent Bernoulli indicators, each with mean $p$. The product $X(X-1)$ counts ordered pairs of distinct successes. Each of the $n(n-1)$ ordered pairs succeeds with conditional probability $p^2$. Consequently,

$$ \label{eq:betabin-mom-cond}
\mathrm{E}[X\mid P=p]=np
\quad\text{and}\quad
\mathrm{E}[X(X-1)\mid P=p]=n(n-1)p^2 \, .
$$

To average over $P$, integrate against its [beta density](/P/beta-pdf). For $j=1,2$, the factor $p^j$ increases the first parameter of the beta integral by $j$:

$$ \label{eq:betabin-mom-beta}
\mathrm{E}[P^j]
= \frac{\int_0^1 p^{\alpha+j-1}(1-p)^{\beta-1}\,\mathrm{d}p}
       {B(\alpha,\beta)}
= \frac{B(\alpha+j,\beta)}{B(\alpha,\beta)} \, .
$$

Using $B(a,b)=\Gamma(a)\Gamma(b)/\Gamma(a+b)$ and $\Gamma(a+1)=a\Gamma(a)$ gives $\mathrm{E}[P]=\alpha/s$ and $\mathrm{E}[P^2]=\alpha(\alpha+1)/(s(s+1))$, where $s=\alpha+\beta$. Taking expectations in \eqref{eq:betabin-mom-cond} gives the stated mean. Since $X^2=X(X-1)+X$, the second raw moment is

$$ \label{eq:betabin-mom-second}
\mathrm{E}[X^2]
= n(n-1)\frac{\alpha(\alpha+1)}{s(s+1)}
  + n\frac{\alpha}{s}
= \frac{n\alpha\big((n-1)(\alpha+1)+s+1\big)}{s(s+1)} \, .
$$

Substituting $s=\alpha+\beta$ reduces the parenthesis to $n\alpha+\beta+n$, proving \eqref{eq:betabin-mom}.
