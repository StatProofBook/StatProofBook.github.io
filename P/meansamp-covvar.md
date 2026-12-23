---
layout: proof
mathjax: true

author: "fangluyang7-debug"
affiliation: ""
e_mail: ""
date: 2026-12-23 18:08:53

title: "Covariance of the sample mean and the unbiased sample variance"
chapter: "General Theorems"
section: "Probability theory"
topic: "Covariance"
theorem: "Covariance of the sample mean and the unbiased sample variance"

sources:
  - authors: "Kyle Siegrist"
    year: "n.d."
    title: "6.5: The Sample Variance"
    in: "Probability, Mathematical Statistics, and Stochastic Processes, Statistics LibreTexts"
    url: "https://stats.libretexts.org/Bookshelves/Probability_Theory/Probability_Mathematical_Statistics_and_Stochastic_Processes_%28Siegrist%29/06%3A_Random_Samples/6.05%3A_The_Sample_Variance"

proof_id: "P600"
shortcut: "meansamp-covvar"
username: "fangluyang7-debug"
---


**Theorem:** Let $X_1,\ldots,X_n$, $n\geq2$, be independent and identically distributed with $\mathrm E|X_1|^3<\infty$. Write $\mu=\mathrm E X_1$, $\mu_3=\mathrm E[(X_1-\mu)^3]$, $\bar X=n^{-1}\sum_iX_i$, and

$$ \label{eq:meansamp-covvar-1}
S^2=\frac{1}{n-1}\sum_i(X_i-\bar X)^2.
$$

The [covariance](/D/cov) of the [sample mean](/D/mean-samp) and the [sample variance](/D/var-samp) is

$$ \label{eq:meansamp-covvar-2}
\mathrm{Cov}(\bar X,S^2)=\frac{\mu_3}{n}.
$$

**Proof:** Set $Y_i=X_i-\mu$, $A=\sum_iY_i$, and $B=\sum_iY_i^2$. Then

$$ \label{eq:meansamp-covvar-3}
\bar X-\mu=A/n,\qquad
S^2=(B-A^2/n)/(n-1).
$$

All products below are integrable by Hölder’s inequality and the finite third absolute moment assumption. Since $\mathrm E(\bar X-\mu)=0$,

$$ \label{eq:meansamp-covvar-4}
\mathrm{Cov}(\bar X,S^2)
=\frac{\mathrm E(AB)-\mathrm E(A^3)/n}{n(n-1)}.
$$

In $AB=\sum_{i,j}Y_iY_j^2$, the $n$ terms with $i=j$ have expectation $\mu_3$. Every other term has zero expectation by independence and the zero mean of $Y_i$. Thus $\mathrm E(AB)=n\mu_3$.

In the expansion of $A^3$, terms with all three indices equal again sum to $n\mu_3$. Every other term has an index that appears exactly once, whose independent zero-mean factor makes its expectation zero. Hence $\mathrm E(A^3)=n\mu_3$. Substituting gives

$$ \label{eq:meansamp-covvar-5}
\mathrm{Cov}(\bar X,S^2)
=\frac{n\mu_3-\mu_3}{n(n-1)}=\frac{\mu_3}{n}.
$$

In particular, zero third central moment implies zero covariance. The theorem alone makes no claim of independence.
