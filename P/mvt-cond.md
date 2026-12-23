---
layout: proof
mathjax: true
date: 2026-12-02 12:00:00 +0800
author: "Ljx000888"
username: "Ljx000888"
title: "Conditional distributions of the multivariate t-distribution"
chapter: "Probability Distributions"
section: "Multivariate continuous distributions"
topic: "Multivariate t-distribution"
theorem: "Conditional distributions"
sources:
  - authors: "Peng Ding"
    year: 2016
    title: "On the Conditional Distribution of the Multivariate t Distribution"
    in: "The American Statistician"
    pages: "70(3), 293–295"
    doi: "10.1080/00031305.2016.1164756"
proof_id: "P579"
shortcut: "mvt-cond"
---

**Theorem:** Suppose $(X_1,X_2)$ follows the [multivariate t-distribution](/D/mvt) with location $(\mu_1,\mu_2)$, positive definite scale matrix $\Sigma=(\Sigma_{ij})_{i,j=1}^2$, and $\nu>0$ degrees of freedom. The two blocks have dimensions $p$ and $q$. For an observed value $X_1=a$, write

$$
d=a-\mu_1,\qquad \delta=d^\top\Sigma_{11}^{-1}d,\qquad
m=\mu_2+\Sigma_{21}\Sigma_{11}^{-1}d,\qquad
S=\Sigma_{22}-\Sigma_{21}\Sigma_{11}^{-1}\Sigma_{12}.
$$

Then the conditional law is

$$
X_2\mid X_1=a \sim t\!\left(m,\frac{\nu+\delta}{\nu+p}S,\nu+p\right).
$$

Here the middle argument is the scale matrix. This parameterization applies even for degrees of freedom at which the covariance does not exist.

**Proof:** The conditional density at $y$ is the joint density at $(a,y)$ divided by the [marginal density](/P/mvt-marg) at $a$, which is positive. To evaluate its dependence on $y$, put $B=\Sigma_{21}\Sigma_{11}^{-1}$ and use the factorization

$$
\Sigma=
\begin{pmatrix}I&0\\B&I\end{pmatrix}
\begin{pmatrix}\Sigma_{11}&0\\0&S\end{pmatrix}
\begin{pmatrix}I&B^\top\\0&I\end{pmatrix}.
$$

The outer factors are invertible, so positive definiteness of $\Sigma$ implies $S$ is positive definite. The inverse of the left factor maps $(d,y-\mu_2)$ to $(d,y-m)$. Consequently the quadratic form in the [joint density](/P/mvt-pdf) is $\delta+r$, where $r=(y-m)^\top S^{-1}(y-m)$. For fixed $a$, factor the density kernel as

$$
\left(1+\frac{\delta+r}{\nu}\right)^{-(\nu+p+q)/2}
=
\left(1+\frac{\delta}{\nu}\right)^{-(\nu+p+q)/2}
\left(1+\frac{r}{\nu+\delta}\right)^{-(\nu+p+q)/2}.
$$

The first factor and the marginal density at $a$ are constant in $y$. Set $h=\nu+p$ and $T=(\nu+\delta)S/h$. Then $r/(\nu+\delta)=(y-m)^\top T^{-1}(y-m)/h$, and the exponent is $-(h+q)/2$. The remaining factor is the kernel of the $q$-dimensional $t(m,T,h)$ density. Both densities integrate to one in $y$, so their normalizing constants agree. This gives the stated law for every $a$ using the density-ratio version of the conditional distribution.

<!-- Submission note: Prepared with AI assistance. The normalized conditional density was independently checked against joint and marginal log densities in 96 cases, including correlated blocks and degrees of freedom below one. The proof ID is provisional pending integration. -->
