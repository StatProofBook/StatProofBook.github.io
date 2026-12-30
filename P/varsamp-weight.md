---
layout: proof
mathjax: true

author: "fangluyang7-debug"
affiliation: ""
e_mail: ""
date: 2026-12-23 18:08:53

title: "Unbiased sample variance with fixed weights"
chapter: "General Theorems"
section: "Probability theory"
topic: "Variance"
theorem: "Unbiased sample variance with fixed weights"

sources:
  - authors: "MathOverflow contributors"
    year: "n.d."
    title: "Unbiased estimate of the variance of a weighted mean"
    in: "MathOverflow, question 11803"
    url: "https://mathoverflow.net/questions/11803/unbiased-estimate-of-the-variance-of-a-weighted-mean"

proof_id: "P599"
shortcut: "varsamp-weight"
username: "fangluyang7-debug"
---


**Theorem:** Let $X_1,\ldots,X_n$ be independent with common mean $\mu$ and common finite variance $\sigma^2$. Let $w_1,\ldots,w_n$ be fixed nonnegative weights, at least two of which are positive. Define

$$ \label{eq:varsamp-weight-1}
W=\sum_i w_i,\quad Q=\sum_i w_i^2,\quad
\bar X_w=W^{-1}\sum_i w_iX_i.
$$

Then

$$ \label{eq:varsamp-weight-2}
\widehat{\sigma}_w^2=
\frac{\sum_i w_i(X_i-\bar X_w)^2}{W-Q/W}
$$

is an unbiased estimator of $\sigma^2$.

**Proof:** Put $Y_i=X_i-\mu$ and $\bar Y_w=W^{-1}\sum_i w_iY_i$. Expanding the square and using $\sum_i w_iY_i=W\bar Y_w$ gives the deterministic identity

$$ \label{eq:varsamp-weight-3}
\sum_i w_i(Y_i-\bar Y_w)^2
=\sum_i w_iY_i^2-W\bar Y_w^2.
$$

Each $Y_i$ has mean zero and variance $\sigma^2$. Since distinct centered observations have [zero covariance](/P/cov-ind), only the diagonal terms remain when we expand the square. Thus

$$ \label{eq:varsamp-weight-4}
\mathrm E\bar Y_w^2=\frac{\sigma^2Q}{W^2}.
$$

Taking expectations in the identity yields

$$ \label{eq:varsamp-weight-5}
\mathrm E\!\left[\sum_i w_i(X_i-\bar X_w)^2\right]
=\sigma^2(W-Q/W).
$$

Finally $W^2-Q=2\sum_{i<j}w_iw_j>0$. Division is valid and proves unbiasedness. Equal unit weights recover the usual [sample variance](/D/var-samp) with divisor $n-1$.

These assumptions concern fixed weights on independent observations of equal variance. They do not justify using the same correction for counts of repeated observations, weights chosen from the data, or arbitrary unequal measurement variances.
