---
layout: proof
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-22 22:34:02

title: "Mean vector and covariance matrix of the Dirichlet distribution"
chapter: "Probability Distributions"
section: "Multivariate continuous distributions"
topic: "Dirichlet distribution"
theorem: "Mean vector and covariance matrix"

sources:
  - authors: "Taboga, Marco"
    year: 2021
    title: "Dirichlet distribution"
    in: "StatLect, Cross-moments and Covariance matrix"
    url: "https://www.statlect.com/probability-distributions/Dirichlet-distribution"

proof_id: "P602"
shortcut: "dir-cov"
username: "916daigo"
---


**Theorem:** Let $X$ have a [Dirichlet distribution](/D/dir) with parameter vector $\alpha=(\alpha_1,\ldots,\alpha_k)^\top$, where $k\geq 2$ and $\alpha_i>0$. Write $A=\sum_i\alpha_i$ and $\mu=\alpha/A$. The [mean vector](/D/mean-rvec) and [covariance matrix](/D/covmat) are

$$ \label{eq:dir-cov}
\mathrm{E}[X]=\mu,\qquad
\mathrm{Cov}(X)=\frac{\mathrm{diag}(\mu)-\mu\mu^\top}{A+1}.
$$

The covariance matrix has rank $k-1$ and its null space is spanned by the vector of ones.


**Proof:** Let $e_i$ denote the $i$-th coordinate vector. Apply the [mixed moment formula](/P/dir-mom) with exponent vectors $e_i$, $2e_i$ and $e_i+e_j$ for $i\neq j$. Using $\Gamma(z+1)=z\Gamma(z)$ gives

$$ \label{eq:dir-cov-mom}
\mathrm{E}[X_i]=\frac{\alpha_i}{A},\qquad
\mathrm{E}[X_i^2]=\frac{\alpha_i(\alpha_i+1)}{A(A+1)},\qquad
\mathrm{E}[X_i X_j]=\frac{\alpha_i\alpha_j}{A(A+1)}
\quad (i\neq j).
$$

The diagonal entries therefore require one extra term in the matrix of second moments. Collecting the entries yields

$$ \label{eq:dir-cov-second}
\mathrm{E}[XX^\top]
=\frac{\alpha\alpha^\top+\mathrm{diag}(\alpha)}{A(A+1)}
=\frac{A\mu\mu^\top+\mathrm{diag}(\mu)}{A+1}.
$$

Subtracting $\mu\mu^\top$ proves \eqref{eq:dir-cov}. Since $\sum_i\mu_i=1$, the matrix annihilates the vector of ones. To see why there are no other null directions, take $v\in\mathbb{R}^k$ and put $m=\mu^\top v$. Then

$$ \label{eq:dir-cov-rank}
(A+1)v^\top\mathrm{Cov}(X)v
=\sum_{i=1}^k\mu_i v_i^2-m^2
=\sum_{i=1}^k\mu_i(v_i-m)^2.
$$

Every weight is strictly positive, so this expression vanishes only when all entries of $v$ equal $m$. The null space consequently has dimension one, proving the rank assertion.
