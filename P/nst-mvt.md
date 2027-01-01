---
layout: proof
mathjax: true

author: "Emptybiu"
affiliation: ""
e_mail: ""
date: 2026-12-21 01:14:00

title: "Relationship between the non-standardized and multivariate t-distributions"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "t-distribution"
theorem: "Relationship to the multivariate t-distribution"

sources:
  - authors: "Cramér, Harald and Wold, Herman"
    year: 1936
    title: "Some Theorems on Distribution Functions"
    in: "Journal of the London Mathematical Society"
    pages: "s1-11(4), 290-294"
    url: "https://doi.org/10.1112/jlms/s1-11.4.290"
    doi: "10.1112/jlms/s1-11.4.290"

proof_id: "P653"
shortcut: "nst-mvt"
username: "Emptybiu"
---


**Theorem:** Let $m \in \mathbb R$, $s>0$ and $\nu>0$. The [non-standardized t-distribution](/D/nst) is precisely the one-dimensional [multivariate t-distribution](/D/mvt). Identifying scalars with one-entry vectors or matrices, we have

$$ \label{eq:nst-mvt}
Y \sim \mathrm{nst}(m,s^2,\nu)
\quad\Longleftrightarrow\quad
Y \sim t(m,[s^2],\nu) \; .
$$

More generally, let $X$ be a [random vector](/D/rvec) in $\mathbb R^n$, let $\mu\in\mathbb R^n$ and let $\Sigma$ be a real symmetric positive-definite $n\times n$ matrix. Then

$$ \label{eq:nst-projections}
\begin{split}
X &\sim t(\mu,\Sigma,\nu) \\
&\Longleftrightarrow\quad
a^\mathrm{T}X \sim \mathrm{nst}(a^\mathrm{T}\mu,a^\mathrm{T}\Sigma a,\nu)
\quad \text{for every }a\in\mathbb R^n\setminus\{0\} \; .
\end{split}
$$

Here $m$ and $\mu$ denote locations. Neither assertion requires a finite mean or variance.


**Proof:** By definition, the law on the left of \eqref{eq:nst-mvt} is the law of $m+sT$ for $T\sim t(\nu)$. Its distribution function at $y$ is $F_T((y-m)/s)$. Differentiating and inserting the [Student t density](/P/t-pdf) gives

$$ \label{eq:nst-change}
\begin{split}
f_Y(y) &= \frac{1}{s} f_T\left(\frac{y-m}{s}\right) \\
&= \frac{\Gamma((\nu+1)/2)}{s\sqrt{\nu\pi}\,\Gamma(\nu/2)}
\left(1+\frac{(y-m)^2}{\nu s^2}\right)^{-(\nu+1)/2} \; .
\end{split}
$$

In dimension one the determinant of $[s^2]$ is $s^2$ and the quadratic form in the [multivariate t density](/P/mvt-pdf) is $(y-m)^2/s^2$. That density therefore agrees with \eqref{eq:nst-change} at every $y$, proving both directions of \eqref{eq:nst-mvt}.

For the forward implication in \eqref{eq:nst-projections}, the row matrix $a^\mathrm{T}$ has rank one. The [linear transformation theorem](/P/mvt-ltt) with zero shift gives a one-dimensional t law with scale matrix $[a^\mathrm{T}\Sigma a]$. Since $a^\mathrm{T}\Sigma a>0$, we may apply \eqref{eq:nst-mvt} with $s=\sqrt{a^\mathrm{T}\Sigma a}$.

Conversely, suppose the projection condition holds. Take $Z\sim t(\mu,\Sigma,\nu)$. By the forward implication, $a^\mathrm{T}Z$ and $a^\mathrm{T}X$ have the same law for each nonzero $a$. Thus for every real $b$,

$$ \label{eq:nst-halfspace}
\Pr(a^\mathrm{T}X\leq b)=\Pr(a^\mathrm{T}Z\leq b) \; .
$$

These are the probabilities of all closed half-spaces. By the Cramér–Wold theorem, these probabilities determine the joint law, so $X$ has the law of $Z$.

**Example:** Checking just the coordinate axes would miss the following case. Let $S$ be independent of $T\sim t(\nu)$ and take values $-1$ and $1$ with equal probability. Both coordinates of $(T,ST)$ have the standard t law by symmetry. But with $a=(1,-1)^\mathrm{T}$ the projection is $(1-S)T$. It is zero with probability exactly $1/2$, since $T$ has a density. No law in \eqref{eq:nst-change} has an atom, so the vector cannot have a multivariate t law with positive-definite scale.
