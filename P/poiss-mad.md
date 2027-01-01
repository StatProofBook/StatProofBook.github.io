---
layout: proof
mathjax: true

author: "Emptybiu"
affiliation: ""
e_mail: ""
date: 2026-12-16 16:39:00

title: "Mean absolute deviation about the mean of the Poisson distribution"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Poisson distribution"
theorem: "Mean absolute deviation about the mean"

sources:
  - authors: "Neven Elezović"
    year: 2026
    title: "The mean absolute deviation of the classical discrete distributions: collapse identities, complete asymptotic expansions, and enveloping series"
    in: "arXiv:2608.06232"
    pages: "Theorem 3.1 and Section 4, eq. (14)"
    url: "https://arxiv.org/abs/2608.06232"

proof_id: "P647"
shortcut: "poiss-mad"
username: "Emptybiu"
---


**Theorem:** Let $X$ follow a [Poisson distribution](/D/poiss) with rate $\lambda > 0$ and let $m = \lfloor\lambda\rfloor$. Then the mean absolute deviation of $X$ about its [mean](/P/poiss-mean) is

$$ \label{eq:poiss-mad}
\mathrm{E}(|X-\lambda|) = 2\lambda \cdot \frac{\lambda^m e^{-\lambda}}{m!} \; .
$$


**Proof:** Write $p_k = \Pr(X=k)$ for $k \geq 0$ and set $p_{-1} = 0$. Since $\mathrm{E}(X) = \lambda$, the [expected value](/D/mean) of $|X-\lambda|$ is bounded by $2\lambda$. The identity $|t| = t + 2\max(-t,0)$ applied to $t = X-\lambda$ gives

$$ \label{eq:poiss-mad-lower}
\mathrm{E}(|X-\lambda|) = 2\sum_{k=0}^{m}(\lambda-k)p_k \; .
$$

For positive integers $k$, the [probability mass function](/D/poiss) gives

$$ \label{eq:poiss-mad-shift}
k p_k = k \cdot \frac{\lambda^k e^{-\lambda}}{k!}
= \lambda p_{k-1} \; .
$$

The equality $k p_k = \lambda p_{k-1}$ also holds at $k = 0$ by the convention for $p_{-1}$. Substitution into \eqref{eq:poiss-mad-lower} therefore yields

$$ \label{eq:poiss-mad-sum}
\mathrm{E}(|X-\lambda|)
= 2\lambda\sum_{k=0}^{m}(p_k-p_{k-1})
= 2\lambda p_m \; ,
$$

which proves \eqref{eq:poiss-mad}. When $\lambda$ is an integer the summand at $k=m$ in \eqref{eq:poiss-mad-lower} is zero, so the same upper limit applies.
