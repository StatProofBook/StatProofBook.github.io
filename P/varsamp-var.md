---
layout: proof
mathjax: true

author: "Ljx000888"
date: 2026-12-02 16:21:00 +0800

title: "Variance of the unbiased sample variance"
chapter: "General Theorems"
section: "Probability theory"
topic: "Variance"
theorem: "Variance of the unbiased sample variance"

sources:
  - authors: "Benhamou, E."
    year: 2018
    title: "A few properties of sample variance"
    in: "arXiv"
    url: "https://arxiv.org/abs/1809.03774"

proof_id: "P606"
shortcut: "varsamp-var"
username: "Ljx000888"
---

**Theorem:** Let $X_1,\ldots,X_n$ be independent copies of a real random variable with mean $\mu$, variance $\sigma^2$ and finite fourth central moment $\mu_4=\mathrm{E}[(X_1-\mu)^4]$. For $n\geq 2$, write $\bar X=n^{-1}\sum_i X_i$ and denote the [unbiased sample variance](/D/var-samp) by $S^2=(n-1)^{-1}\sum_i(X_i-\bar X)^2$. Its sampling variance is

$$
\mathrm{Var}(S^2)=\frac{1}{n}\left(\mu_4-\frac{n-3}{n-1}\sigma^4\right),
\qquad \sigma^4=(\sigma^2)^2.
$$

**Proof:** Center the observations by setting $Y_i=X_i-\mu$. Expanding the square of their sum gives

$$
S^2=\frac{1}{n-1}\left(\sum_iY_i^2-\frac{1}{n}\left(\sum_i Y_i\right)^2\right)
=\frac{1}{n}\sum_i Y_i^2-\frac{2}{n(n-1)}\sum_{i<j}Y_iY_j.
$$

The first sum on the right, including its coefficient, has mean $\sigma^2$ and variance $(\mu_4-\sigma^4)/n$ by independence. Each product $Y_iY_j$ in the second sum has mean zero and variance $\mathrm{E}(Y_i^2)\mathrm{E}(Y_j^2)=\sigma^4$.

Two products from different unordered pairs have zero covariance. If the pairs are disjoint, this follows from independence. If they share an index, for example $(i,j)$ and $(i,k)$, the expectation of their product is $\mathrm{E}(Y_i^2)\mathrm{E}(Y_j)\mathrm{E}(Y_k)=0$. Thus the unscaled sum of pair products has variance $\binom{n}{2}\sigma^4$.

The two sums also have zero covariance. For a square $Y_i^2$ and a product $Y_jY_k$ with $j\ne k$, at least one of $Y_j,Y_k$ has an index different from $i$ and occurs just once. Its zero mean makes $\mathrm{E}(Y_i^2Y_jY_k)=0$. Adding the two variance contributions now gives

$$
\mathrm{Var}(S^2)=\frac{\mu_4-\sigma^4}{n}
+\frac{4}{n^2(n-1)^2}\binom{n}{2}\sigma^4
=\frac{1}{n}\left(\mu_4-\frac{n-3}{n-1}\sigma^4\right).
$$

<!-- Contributor disclosure: This submission was prepared with AI assistance. -->
