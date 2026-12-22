---
layout: proof
mathjax: true

author: "thejamesmack666-arch"
username: "thejamesmack666-arch"
date: 2026-12-19 17:32:00

title: "Likelihood ratio ordering of beta-binomial distributions"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Beta-binomial distribution"
theorem: "Likelihood ratio ordering"
sources:
  - authors: "Joram Soch"
    year: 2022
    title: "Beta-binomial distribution"
    in: "The Book of Statistical Proofs"
    url: "https://statproofbook.github.io/D/betabin.html"
  - authors: "Joram Soch"
    year: 2022
    title: "Probability mass function of the beta-binomial distribution"
    in: "The Book of Statistical Proofs"
    url: "https://statproofbook.github.io/P/betabin-pmf.html"

proof_id: "P600"
shortcut: "betabin-order"
---

**Theorem:** For $i=1,2$, let $X_i$ have [beta-binomial](/D/betabin) mass function $p_i$ with the same $n\geq 1$ and positive shapes $\alpha_i,\beta_i$. Suppose $\alpha_2\geq\alpha_1$ and $\beta_2\leq\beta_1$, with at least one strict inequality. Then $p_2(k)/p_1(k)$ is strictly increasing in $k$. In particular,

$$ \label{eq:betabin-order}
\Pr(X_2\geq r)>\Pr(X_1\geq r),\qquad r=1,\ldots,n.
$$

**Proof:** All masses are positive. Write $R(k)=p_2(k)/p_1(k)$. Substituting the [mass functions](/P/betabin-pmf), cancelling binomial coefficients and using $\mathrm B(u+1,v-1)/\mathrm B(u,v)=u/(v-1)$ for $u>0,v>1$ gives, for $0\leq k<n$,

$$ \label{eq:betabin-order-step}
\frac{R(k+1)}{R(k)}
=\frac{\alpha_2+k}{\alpha_1+k}
\frac{\beta_1+n-k-1}{\beta_2+n-k-1}>1.
$$

Both factors are at least one and at least one exceeds one. Now put $q_i=\Pr(X_i\geq r)$. Expanding the products over opposite sides of the threshold yields

$$ \label{eq:betabin-order-cross}
\begin{aligned}
q_2-q_1
&=q_2(1-q_1)-q_1(1-q_2)\\
&=\sum_{j=0}^{r-1}\sum_{k=r}^n p_1(j)p_1(k)\left[R(k)-R(j)\right].
\end{aligned}
$$

Both index sets are nonempty, and each summand is strictly positive because $k>j$. This proves $\eqref{eq:betabin-order}$.
