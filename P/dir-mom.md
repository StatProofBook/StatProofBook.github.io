---
layout: proof
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-22 22:34:01

title: "Mixed moments of the Dirichlet distribution"
chapter: "Probability Distributions"
section: "Multivariate continuous distributions"
topic: "Dirichlet distribution"
theorem: "Mixed moments"

sources:
  - authors: "Taboga, Marco"
    year: 2021
    title: "Dirichlet distribution"
    in: "StatLect, Cross-moments (non-negative integer powers)"
    url: "https://www.statlect.com/probability-distributions/Dirichlet-distribution"

proof_id: "P601"
shortcut: "dir-mom"
username: "916daigo"
---


**Theorem:** Let $X=(X_1,\ldots,X_k)^\top$ have a [Dirichlet distribution](/D/dir) with $k\geq 2$ and $\alpha_i>0$. For real exponents $r_1,\ldots,r_k$, put $A=\sum_i\alpha_i$ and $R=\sum_i r_i$. Then

$$ \label{eq:dir-mom}
\mathrm{E}\left[\prod_{i=1}^k X_i^{r_i}\right]
=
\begin{cases}
\displaystyle\frac{\Gamma(A)}{\Gamma(A+R)}
\prod_{i=1}^k\frac{\Gamma(\alpha_i+r_i)}{\Gamma(\alpha_i)}
& \text{if } \alpha_i+r_i>0 \text{ for every } i,\\[6pt]
+\infty & \text{otherwise}.
\end{cases}
$$

The powers are defined almost surely since all coordinates are positive with probability one.


**Proof:** Write $\beta_i=\alpha_i+r_i$ and $B(\alpha)=\prod_i\Gamma(\alpha_i)/\Gamma(A)$. By the [Dirichlet density](/P/dir-pdf), the expectation is

$$ \label{eq:dir-mom-int}
\frac{1}{B(\alpha)}\int_{\Delta}
\prod_{i=1}^k x_i^{\beta_i-1}\,\mathrm{d}x_1\cdots\mathrm{d}x_{k-1},
\qquad
\Delta=\left\{x\in(0,1)^{k-1}:\ \sum_{i=1}^{k-1}x_i<1\right\},
$$

where $x_k=1-\sum_{i=1}^{k-1}x_i$. If all $\beta_i>0$, the integral is the normalizing constant $B(\beta)$. Expanding $B(\beta)/B(\alpha)$ gives the finite case of \eqref{eq:dir-mom}.

Otherwise, relabel the coordinates so that $\beta_1\leq 0$. Let $x_1=t$ and $x_j=(1-t)y_j$ for $2\leq j\leq k$, where the $y_j$ are positive and sum to one. The Jacobian in the free coordinates is $(1-t)^{k-2}$. Thus the integrand including the Jacobian becomes

$$ \label{eq:dir-mom-face}
t^{\beta_1-1}(1-t)^{\sum_{j=2}^k\beta_j-1}
\prod_{j=2}^k y_j^{\beta_j-1}.
$$

Restrict $t$ to $(0,1/2)$ and the remaining proportions to a small closed neighborhood of their barycenter inside their simplex. This neighborhood has positive relative volume. For $k=2$ there is just $y_2=1$ and no further integration. All factors except $t^{\beta_1-1}$ are bounded below by a positive constant on this region. Hence the expectation dominates a positive multiple of

$$ \label{eq:dir-mom-div}
\int_0^{1/2}t^{\beta_1-1}\,\mathrm{d}t=+\infty.
$$

In particular, equality at even one threshold $r_i=-\alpha_i$ gives logarithmic divergence in that coordinate.
