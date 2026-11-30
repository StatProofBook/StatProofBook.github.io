---
layout: proof
mathjax: true

author: "ns-fboucault"
date: 2026-11-30 03:22:10

title: "Logarithmic expectation of the Dirichlet distribution"
chapter: "Probability Distributions"
section: "Multivariate continuous distributions"
topic: "Dirichlet distribution"
theorem: "Logarithmic expectation"

sources:
  - authors: "Minka, Thomas P."
    year: 2012
    title: "Estimating a Dirichlet distribution"
    pages: "2012 revision, sec. 1, p. 1, eqs. (1), (7) and (8)"
    url: "https://tminka.github.io/papers/dirichlet/minka-dirichlet.pdf"

proof_id: "P597"
shortcut: "dir-logmean"
username: "ns-fboucault"
---


**Theorem:** Let $X$ have a [Dirichlet distribution](/D/dir) with concentrations $\alpha_1,\ldots,\alpha_k>0$, and write $\alpha_0=\sum_{j=1}^k\alpha_j$. For each coordinate $i$, $\ln X_i$ is integrable and its [expected value](/D/mean) is

$$ \label{eq:dir-logmean}
\mathrm{E}[\ln X_i]=\psi(\alpha_i)-\psi(\alpha_0),
$$

where $\psi(z)=\Gamma^{\prime}(z)/\Gamma(z)$ is the digamma function.


**Proof:** For $k=1$, $X_1=1$ almost surely and both sides are zero. For $k\ge 2$, multiplying the [Dirichlet density](/P/dir-pdf) by $x_i^t$ changes the $i$th concentration to $\alpha_i+t$ in its kernel. Taking the ratio of the normalizing constants gives

$$ \label{eq:dir-logmean-moment}
M(t)=\mathrm{E}[X_i^t]
=\frac{\Gamma(\alpha_i+t)\,\Gamma(\alpha_0)}
       {\Gamma(\alpha_i)\,\Gamma(\alpha_0+t)},
\qquad t>-\alpha_i .
$$

Put $\delta=\alpha_i/3$. For $0<x<1$ we have $-\ln x\le x^{-\delta}/\delta$. Thus for $-\delta\le t\le\delta$,

$$ \label{eq:dir-logmean-bound}
\left|\frac{\mathrm{d}}{\mathrm{d}t}x^t\right|
=x^t|\ln x|\le \frac{x^{-2\delta}}{\delta}.
$$

At $x=X_i$ the bound has finite expectation $M(-2\delta)/\delta$, since $-2\delta>-\alpha_i$. At $t=0$ this proves absolute integrability of $\ln X_i$. The same bound controls the difference quotients at zero by the mean value theorem, so dominated convergence gives $M^{\prime}(0)=\mathrm{E}(\ln X_i)$. Since $M(0)=1$, logarithmic differentiation of the gamma ratio gives

$$ \label{eq:dir-logmean-derivative}
M'(0)=\left.\frac{\mathrm{d}}{\mathrm{d}t}\ln M(t)\right|_{t=0}
=\psi(\alpha_i)-\psi(\alpha_0).
$$
