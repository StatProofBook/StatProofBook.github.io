---
layout: proof
mathjax: true

author: "Emptybiu"
affiliation: ""
e_mail: ""
date: 2026-12-14 14:20:00

title: "Kullback-Leibler divergence for the Poisson distribution"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Poisson distribution"
theorem: "Kullback-Leibler divergence"

sources:
  - authors: "Leskelä, Lasse"
    year: 2024
    title: "Information divergences and likelihood ratios of Poisson processes and point patterns"
    in: "IEEE Transactions on Information Theory"
    pages: "vol. 70, no. 12, pp. 9084-9101, Theorem 6, eq. (V.2), applied to a one-point space"
    url: "https://arxiv.org/abs/2404.00294"
    doi: "10.1109/TIT.2024.3472448"

proof_id: "P646"
shortcut: "poiss-kl"
username: "Emptybiu"
---


**Theorem:** Let $P$ and $Q$ be [Poisson distributions](/D/poiss) with rates $\lambda>0$ and $\mu>0$, respectively. Using natural logarithms, the [Kullback-Leibler divergence](/D/kl) of $P$ from $Q$ is

$$ \label{eq:poiss-kl}
\mathrm{KL}[P \,||\, Q] = \lambda \ln \frac{\lambda}{\mu} + \mu - \lambda \, .
$$


**Proof:** Write $p(x)$ and $q(x)$ for the respective [probability mass functions](/P/poiss-pmf). Both are positive on $\mathbb{N}_0$. For each $x$ in this set, the factorials cancel in the log-likelihood ratio, giving

$$ \label{eq:poiss-kl-ratio}
\ln \frac{p(x)}{q(x)}
= \ln \frac{e^{-\lambda}\lambda^x / x!}{e^{-\mu}\mu^x / x!}
= \mu-\lambda + x\ln\frac{\lambda}{\mu} \, .
$$

Since the [mean under $P$](/P/poiss-mean) is $\lambda$, the series defining the divergence converges absolutely. Indeed,

$$ \label{eq:poiss-kl-bound}
\sum_{x=0}^{\infty}p(x)\left|\ln\frac{p(x)}{q(x)}\right|
\leq |\mu-\lambda|+\lambda\left|\ln\frac{\lambda}{\mu}\right| < \infty \, .
$$

Substituting \eqref{eq:poiss-kl-ratio} into the [discrete definition](/D/kl) and taking the expectation under $P$ gives

$$ \label{eq:poiss-kl-result}
\begin{split}
\mathrm{KL}[P \,||\, Q]
&= (\mu-\lambda)\sum_{x=0}^{\infty}p(x)
   + \ln\frac{\lambda}{\mu} \sum_{x=0}^{\infty}x p(x) \\
&= \mu-\lambda + \lambda\ln\frac{\lambda}{\mu} \, ,
\end{split}
$$

which proves \eqref{eq:poiss-kl}.
