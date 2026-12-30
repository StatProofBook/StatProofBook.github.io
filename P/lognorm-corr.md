---
layout: proof
mathjax: true

author: "Artemis Data Desk (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-13 03:58:41

title: "Attainable correlations of two jointly log-normal variables"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Log-normal distribution"
theorem: "Correlation under joint log-normality"

sources:

proof_id: "P657"
shortcut: "lognorm-corr"
username: "theyounganimation-rgb"
---


**Theorem:** Suppose $(U,V)$ is [bivariate normal](/D/bvn) with means $\mu,\nu$, positive standard deviations $s,t$ and correlation $\rho\in(-1,1)$. Let $X=e^U$, $Y=e^V$. Then

$$ \label{eq:lognorm-corr-corr}
\begin{split}
\mathrm{Cov}(X,Y)&=\mathrm{E}(X)\mathrm{E}(Y)(e^{\rho st}-1) \; , \\
\mathrm{Corr}(X,Y)&=\frac{e^{\rho st}-1}{\sqrt{(e^{s^2}-1)(e^{t^2}-1)}} \; .
\end{split}
$$

For fixed $s,t$ the attainable correlations form the open interval obtained by inserting $-1$ and $1$ for $\rho$ in this formula.

**Proof:** By the [normal moment-generating function](/P/norm-mgf), $\mathrm{E}(X)=e^{\mu+s^2/2}$ and $\mathrm{E}(Y)=e^{\nu+t^2/2}$. The [linear combination](/P/bvn-lincomb) $U+V$ is normal with mean $\mu+\nu$ and variance $s^2+t^2+2\rho st$. Thus

$$ \label{eq:lognorm-corr-product}
\begin{split}
\mathrm{E}(XY)&=\mathrm{E}(e^{U+V}) \\
&=\exp\left(\mu+\nu+\frac{s^2+t^2+2\rho st}{2}\right) \\
&=\mathrm{E}(X)\mathrm{E}(Y)e^{\rho st} \; .
\end{split}
$$

Subtract the product of means to obtain the [covariance](/P/cov-mean). The [log-normal variance](/P/lognorm-var) is $\mathrm{Var}(X)=\mathrm{E}(X)^2(e^{s^2}-1)$ and similarly for $Y$. Dividing by the two positive standard deviations gives the [correlation](/D/corr).

The denominator is positive and constant in $\rho$, and $st>0$, so the ratio is continuous and strictly increasing. Every $\rho$ strictly between $-1$ and $1$ is possible since the input covariance determinant $s^2t^2(1-\rho^2)$ is positive. The endpoint limits give the asserted interval. For example, when $s=t$, its lower endpoint simplifies to $-e^{-s^2}$.
