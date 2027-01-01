---
layout: proof
mathjax: true

author: "Emptybiu"
affiliation: ""
e_mail: ""
date: 2026-12-16 22:57:00

title: "Strict increase in power with sample size for the two-sided one-sample t-test"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Univariate Gaussian"
theorem: "Strict increase in power with sample size"

sources:
  - authors: "Joram Soch"
    year: 2021
    title: "One-sample t-test for independent observations"
    in: "The Book of Statistical Proofs"
    pages: "P204, null distribution"
    url: "https://statproofbook.github.io/P/ug-ttest1"
  - authors: "Alexander D. Bolton"
    year: 2025
    title: "Power analysis, minimum detectable effect and minimum required sample size for a one-sample t-test"
    in: "The Book of Statistical Proofs"
    pages: "P511, related power calculation"
    url: "https://statproofbook.github.io/P/ug-ttest1power"

proof_id: "P648"
shortcut: "ug-ttest1powinc"
username: "Emptybiu"
---

**Theorem:** Let $Y_1,Y_2,\ldots$ be independent observations from $\mathcal N(\mu,\sigma^2)$ with unknown $\sigma>0$. Fix $0<\alpha<1$. For $k\geq 2$, the two-sided [one-sample t-test](/P/ug-ttest1) of $H_0:\mu=\mu_0$ rejects when

$$ \label{eq:reject}
|T_k|>c_k, \qquad
T_k=\frac{\sqrt{k}(\bar Y_k-\mu_0)}{S_k}, \qquad
c_k=F_{t_{k-1}}^{-1}(1-\alpha/2),
$$

where $\bar Y_k$ is the mean of the first $k$ observations, $S_k^2$ is their sample variance with divisor $k-1$, and $F_{t_{k-1}}$ is the central Student $t$ distribution function with $k-1$ degrees of freedom. Write $\pi_k(d)$ for the [power](/D/power) at $d=(\mu-\mu_0)/\sigma$. For each $n\geq 2$,

$$ \label{eq:claim}
\pi_{n+1}(d)>\pi_n(d) \quad\mathrm{if}\ d\ne 0,
\qquad \pi_{n+1}(0)=\pi_n(0)=\alpha .
$$

**Proof:** Put $m=n+1$ and $X_i=(Y_i-\mu_0)/\sigma$ for $1\le i\le m$. The $X_i$ are independent $\mathcal N(d,1)$ variables. We compare two tests of the same vector $X$. Test $A$ uses all $m$ entries and test $B$ ignores the last entry. Their rejection indicators are denoted by $A(X)$ and $B(X)$.

For $k=n,m$ put $R_k^2=\sum_{i=1}^k X_i^2$ and $U_k=k^{-1/2}\sum_{i=1}^k X_i$. The residual sum of squares for the standardized observations is $R_k^2-U_k^2$. Consequently, up to events of probability zero,

$$ \label{eq:cone}
|T_k|>c_k
\quad\Longleftrightarrow\quad
(k-1)U_k^2>c_k^2(R_k^2-U_k^2)
\quad\Longleftrightarrow\quad
|U_k|>a_k R_k,\qquad
a_k=\frac{c_k}{\sqrt{k-1+c_k^2}}\in(0,1).
$$

Write $R=R_m$. Under $d=0$ the joint density is proportional to $\exp(-R^2/2)$. In polar coordinates the volume element contributes the factor $R^{m-1}$ times surface measure, so $X/R$ is uniform on the unit sphere and independent of $R$. Both decisions in \eqref{eq:cone} are unchanged by multiplying the entire vector by a positive number. Even $B$ therefore depends only on $X/R$. Since each test has null rejection probability $\alpha$ by the [central t law](/P/ug-ttest1),

$$ \label{eq:equal}
\mathrm{E}_0[A-B\mid R]=0.
$$

The density ratio at $d$ relative to zero is $\exp(d\sqrt{m}U_m-md^2/2)$. Both rejection regions are invariant under $X\mapsto-X$. Averaging the ratio at $X$ and $-X$ inside the null expectation therefore gives

$$ \label{eq:gap}
\pi_m(d)-\pi_n(d)
= e^{-md^2/2}\,\mathrm{E}_0\!\left[(A-B)\cosh(d\sqrt{m}U_m)\right].
$$

By \eqref{eq:equal}, we may subtract $\cosh(d\sqrt{m}a_m R)$ from the hyperbolic cosine inside \eqref{eq:gap} without changing the expectation. This radial term is integrable since the Gaussian radial density dominates any fixed exponential in $R$ at infinity. For $d\ne 0$, $\cosh(d\sqrt m\,u)$ is strictly increasing in $|u|$. The difference of the two hyperbolic cosines is thus positive wherever $A=1$ and nonpositive wherever $A=0$. Its product with $A-B$ is nonnegative everywhere.

To see strict positivity on a set of positive probability, consider $x=(1,\ldots,1,-n)$ with $n$ initial ones. Here $U_m=0<a_m R$ while $|U_n|=R_n=\sqrt n>a_n R_n$. These strict inequalities persist in an open neighborhood of $x$. The cone formulation avoids dividing by the zero sample variance at the center of this neighborhood. Off the null set of zero sample variances, $B=1$ and $A=0$ throughout the neighborhood. The product is strictly positive there and the null Gaussian density is positive. Hence \eqref{eq:gap} is strictly positive. At $d=0$ both tests have size $\alpha$, proving \eqref{eq:claim}.
