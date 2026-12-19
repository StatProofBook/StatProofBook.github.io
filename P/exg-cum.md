---
layout: proof
mathjax: true
author: "thejamesmack666-arch"
username: "thejamesmack666-arch"
date: 2026-12-19 15:41:00
title: "Cumulants of the ex-Gaussian distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "ex-Gaussian distribution"
theorem: "Cumulants"
sources:
  - authors: "Thomas J. Faulkenberry"
    year: 2023
    title: "Moment-generating function of the ex-Gaussian distribution"
    in: "The Book of Statistical Proofs"
    url: "https://statproofbook.github.io/P/exg-mgf.html"
proof_id: "P595"
shortcut: "exg-cum"
---

**Theorem:** Let $X$ have an [ex-Gaussian distribution](/D/exg) with $\mu\in\mathbb{R}$, $\sigma>0$ and rate $\lambda>0$. For each positive integer $r$, its cumulant of order $r$ is

$$ \label{eq:exg-cum}
\kappa_r(X)=
\begin{cases}
\mu+\lambda^{-1}, & r=1,\\
\sigma^2+\lambda^{-2}, & r=2,\\
(r-1)!\lambda^{-r}, & r\geq 3.
\end{cases}
$$

**Proof:** Taking the natural logarithm of the [moment-generating function](/P/exg-mgf) gives the cumulant-generating function for $t<\lambda$,

$$ \label{eq:exg-cum-log}
K_X(t)=\log M_X(t)=\mu t+\frac{\sigma^2t^2}{2}-\log(1-t/\lambda).
$$

For $|t|<\lambda$ the logarithmic term has an absolutely convergent power series. Separating the first two powers gives

$$ \label{eq:exg-cum-series}
K_X(t)=(\mu+\lambda^{-1})t+
(\sigma^2+\lambda^{-2})\frac{t^2}{2}
+\sum_{r=3}^{\infty}\frac{t^r}{r\lambda^r}.
$$

By definition, $\kappa_r(X)=K_X^{(r)}(0)$, so the coefficient of $t^r$ is $\kappa_r(X)/r!$. In particular, for $r\geq 3$ multiplication by $r!$ gives $r!/(r\lambda^r)=(r-1)!\lambda^{-r}$. The two lower orders follow from the displayed polynomial terms, proving $\eqref{eq:exg-cum}$.
