---
layout: proof
mathjax: true

author: "jgabel27"
date: 2026-11-30 20:24:00

title: "Normal scale mixture representation of the multivariate t-distribution"
chapter: "Probability Distributions"
section: "Multivariate continuous distributions"
topic: "Multivariate t-distribution"
theorem: "Normal scale mixture representation"

sources:
  - authors: "Ding, Peng"
    year: 2016
    title: "On the Conditional Distribution of the Multivariate t Distribution"
    in: "The American Statistician"
    pages: "vol. 70, no. 3, pp. 293–295, eq. (2)"
    url: "https://arxiv.org/abs/1604.00561"
    doi: "10.1080/00031305.2016.1164756"
  - authors: "Crossley, Lee"
    year: 2026
    title: "Linear transformation theorem for the multivariate t-distribution"
    in: "The Book of Statistical Proofs"
    pages: "proof P569, normal–gamma integral"
    url: "https://statproofbook.github.io/P/mvt-ltt"

proof_id: "P605"
shortcut: "mvt-mvn"
username: "jgabel27"
---

**Theorem:** Let $p\geq 1$, $\mu\in\mathbb{R}^p$, and let $\Sigma$ be a symmetric positive-definite $p\times p$ matrix. Take any real $\nu>0$. If $Y$ has the [multivariate normal distribution](/D/mvn) $\mathcal{N}(0,\Sigma)$ and $U$ is an independent [gamma random variable](/D/gam) with shape and rate both $\nu/2$, then

$$ \label{eq:mvt-mvn}
X=\mu+\frac{Y}{\sqrt{U}} \;\sim\; t(\mu,\Sigma,\nu).
$$

Thus a draw from the [multivariate $t$-distribution](/D/mvt) can be represented in law using one normal vector and one positive scalar shared by all its coordinates. Here $\mu$ is the location and $\Sigma$ is the scale matrix. The representation also applies at degrees of freedom for which the mean or covariance fails to exist.

**Proof:** Put $a=\nu/2$ and fix $x\in\mathbb{R}^p$. Write $d=(x-\mu)^{\mathrm T}\Sigma^{-1}(x-\mu)$. Given $U=u>0$, independence leaves the distribution of $Y$ unchanged. The inverse transformation $y=\sqrt{u}(x-\mu)$ has Jacobian determinant $u^{p/2}$, since it multiplies each of the $p$ coordinates by $\sqrt{u}$. Substitution in the normal density gives

$$ \label{eq:mvt-mvn-normal}
f_{X\mid U}(x\mid u)
=\frac{u^{p/2}}{(2\pi)^{p/2}\det(\Sigma)^{1/2}}\exp(-ud/2).
$$

To average this density over $u$, multiply it by the gamma density $a^a u^{a-1}\exp(-au)/\Gamma(a)$ and integrate. The powers of $u$ add to $a+p/2-1$ and the exponential factors combine to give

$$ \label{eq:mvt-mvn-integral}
f_X(x)=\frac{a^a}{(2\pi)^{p/2}\det(\Sigma)^{1/2}\Gamma(a)}
\int_0^\infty u^{a+p/2-1}\exp[-(a+d/2)u]\,\mathrm{d}u .
$$

Set $s=a+p/2$ and $r=a+d/2$. Both are positive because $a>0$ and $d\geq 0$. Substituting $v=ru$ makes the integral $r^{-s}\int_0^\infty v^{s-1}\exp(-v)\,\mathrm{d}v=r^{-s}\Gamma(s)$. Finally, $r=a(1+d/\nu)$, so $a^a r^{-s}=a^{-p/2}(1+d/\nu)^{-s}$. Using $2a=\nu$ in \eqref{eq:mvt-mvn-integral} yields

$$ \label{eq:mvt-mvn-density}
f_X(x)=
\frac{\Gamma((\nu+p)/2)}
     {\Gamma(\nu/2)(\nu\pi)^{p/2}\det(\Sigma)^{1/2}}
\left(1+\frac{d}{\nu}\right)^{-(\nu+p)/2}.
$$

This is the defining density of $t(\mu,\Sigma,\nu)$ for every $x\in\mathbb{R}^p$, proving \eqref{eq:mvt-mvn}.
