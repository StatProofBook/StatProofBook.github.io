---
layout: proof
mathjax: true

author: "Tendermain (AI-generated contribution by Codex)"
date: 2026-12-06 13:30:00

title: "Kullback-Leibler divergence for the Gumbel distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Gumbel distribution"
theorem: "Kullback-Leibler divergence"
sources:
  - authors: "Victor Nawa and Saralees Nadarajah"
    year: 2024
    title: "Exact Expressions for Kullback–Leibler Divergence for Univariate Distributions"
    in: "Entropy"
    pages: "26(11), article 959, Table 1"
    url: "https://www.mdpi.com/1099-4300/26/11/959"
    doi: "10.3390/e26110959"

proof_id: "P583"
shortcut: "gumbel-kl"
username: "tendermainai-max"
---

**Theorem:** Let $P_i$ be the Gumbel distribution for maxima with location $\mu_i\in\mathbb R$ and scale $\beta_i>0$, so that

$$
F_i(x)=\exp\!\left[-\exp\!\left(-\frac{x-\mu_i}{\beta_i}\right)\right], \qquad x\in\mathbb R .
$$

Set $r=\beta_1/\beta_2$ and $d=(\mu_1-\mu_2)/\beta_2$. With natural logarithms, the [Kullback-Leibler divergence](/D/kl) is

$$ \label{eq:gumbel-kl}
\mathrm{KL}(P_1\|P_2)=-\log r+d+(r-1)\gamma+e^{-d}\Gamma(1+r)-1 ,
$$

where $\gamma$ is the Euler-Mascheroni constant.

**Proof:** For $X\sim P_1$, put $U=\exp[-(X-\mu_1)/\beta_1]$. For $u>0$ its survival probability is

$$
\Pr(U>u)=F_1(\mu_1-\beta_1\log u)=e^{-u}.
$$

Thus $U$ is exponential with rate one. Its moments satisfy $\mathrm E[U^r]=\int_0^\infty u^r e^{-u}\,\mathrm du=\Gamma(1+r)$, and $\mathrm E[U]=1$. Also $\mathrm E[\log U]=\int_0^\infty e^{-u}\log u\,\mathrm du=\Gamma'(1)=-\gamma$.

Write $u_i(x)=\exp[-(x-\mu_i)/\beta_i]$. Differentiating $F_i(x)$ gives $f_i(x)=u_i(x)e^{-u_i(x)}/\beta_i$. Since $X=\mu_1-\beta_1\log U$, we have $u_1(X)=U$ and $u_2(X)=e^{-d}U^r$. The log density ratio therefore satisfies

$$
\log\frac{f_1(X)}{f_2(X)}
=-\log r+d+(1-r)\log U-U+e^{-d}U^r .
$$

Every term is integrable because $r>0$ and $\int_0^\infty e^{-u}|\log u|\,\mathrm du<\infty$. Taking the expectation under $P_1$ gives $\eqref{eq:gumbel-kl}$.
