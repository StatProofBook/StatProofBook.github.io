---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-15 01:16:29

title: "Maximum likelihood estimation for the log-normal distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Log-normal distribution"
theorem: "Maximum likelihood estimation"

sources:
  - authors: "Joram Soch"
    year: 2021
    title: "Maximum likelihood estimation for the univariate Gaussian"
    in: "The Book of Statistical Proofs"
    pages: "P223"
    url: "https://statproofbook.github.io/P/ug-mle"

proof_id: "P595"
shortcut: "lognorm-mle"
username: "yuyu-yu-yu"
---


**Theorem:** Let $x_1,\ldots,x_n$ be positive observations from an [independent and identically distributed](/D/iid) sample of size $n \geq 1$ from a [log-normal distribution](/D/lognorm). Write $y_i=\ln x_i$ and $\bar y=n^{-1}\sum_{i=1}^n y_i$. If at least two observations differ, the unique [maximum likelihood estimates](/D/mle) of the log-scale mean $\mu$ and variance $\sigma^2$ are

$$ \label{eq:lognorm-mle}
\hat\mu = \bar y \quad \text{and} \quad
\widehat{\sigma^2} = \frac{1}{n}\sum_{i=1}^n (y_i-\bar y)^2 \; .
$$

If all observations coincide, the likelihood is unbounded on $\mathbb{R}\times(0,\infty)$.


**Proof:** Put $v=\sigma^2>0$. By [independence](/D/ind) and the [log-normal density](/P/lognorm-pdf), the [log-likelihood](/D/llf) is

$$ \label{eq:lognorm-mle-ll}
\ell(\mu,v) = -\sum_{i=1}^n y_i - \frac{n}{2}\ln(2\pi v)
- \frac{1}{2v}\sum_{i=1}^n(y_i-\mu)^2 \; .
$$

Only the first term distinguishes this expression from the [Gaussian log-likelihood](/P/ug-mle) for the transformed data. That term is constant in both parameters. Set $S=\sum_{i=1}^n(y_i-\bar y)^2$. Since $\sum_{i=1}^n(y_i-\bar y)=0$, expanding the squares gives

$$ \label{eq:lognorm-mle-squares}
\sum_{i=1}^n (y_i-\mu)^2 = S + n(\bar y-\mu)^2 \; .
$$

Thus $\mu=\bar y$ uniquely maximizes the likelihood for every fixed $v$. The derivative of the resulting profile log-likelihood is

$$ \label{eq:lognorm-mle-profile}
\frac{\mathrm{d}}{\mathrm{d}v}\ell(\bar y,v)
= -\frac{n}{2v} + \frac{S}{2v^2}
= \frac{S-nv}{2v^2} \; .
$$

If $S>0$, this derivative is positive below $S/n$ and negative above it, proving uniqueness. If $S=0$, then $\ell(\bar y,v)$ tends to $+\infty$ as $v$ decreases to zero. No positive variance maximizes the likelihood in this case.
