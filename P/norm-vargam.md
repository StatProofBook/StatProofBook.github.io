---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
date: 2026-11-30 05:42:00

title: "Gamma distribution of the sample variance of normal observations"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Normal distribution"
theorem: "Gamma distribution of the sample variance"

sources:
  - authors: "Data Science Fact"
    year: 2023
    title: "The sample variance of normally distributed data has a gamma distribution"
    in: "X"
    pages: "posted on 2023-10-05"
    url: "https://x.com/DataSciFact/status/1709995658084565092"
  - authors: "W. G. Cochran"
    year: 1934
    title: "The distribution of quadratic forms in a normal system, with applications to the analysis of covariance"
    in: "Mathematical Proceedings of the Cambridge Philosophical Society"
    pages: "30(2), pp. 178-191"
    doi: "10.1017/S0305004100016595"
    url: "https://doi.org/10.1017/S0305004100016595"

proof_id: "P593"
shortcut: "norm-vargam"
username: "apolmig"
---


**Theorem:** Let $X_1,\ldots,X_n$ be [independent](/D/ind) [normal](/D/norm) random variables with common mean $\mu$ and variance $\sigma^2>0$, where $n\geq 2$. Write $\bar X$ for the [sample mean](/D/mean-samp). In the shape–rate convention for the [gamma distribution](/D/gam), the [unbiased sample variance](/D/var-samp) satisfies

$$ \label{eq:norm-vargam}
S^2=\frac{1}{n-1}\sum_{i=1}^{n}(X_i-\bar X)^2
\ \sim\ \mathrm{Gam}\!\left(\frac{n-1}{2},\frac{n-1}{2\sigma^2}\right).
$$

Using the divisor $n$ instead gives

$$ \label{eq:norm-vargam-ml}
V=\frac{1}{n}\sum_{i=1}^{n}(X_i-\bar X)^2
\ \sim\ \mathrm{Gam}\!\left(\frac{n-1}{2},\frac{n}{2\sigma^2}\right).
$$

**Proof:** Put $\nu=n-1$. The [chi-squared sampling law](/P/norm-chi2) gives $Q=\nu S^2/\sigma^2\sim\chi^2(\nu)$. A [chi-squared variable has gamma shape $\nu/2$ and rate $1/2$](/P/chi2-gam).

If $Z$ has gamma shape $a$ and rate $b$, [multiplication by a positive constant](/P/gam-scal) $c$ gives $cZ$ shape $a$ and rate $b/c$. Applying this with $S^2=(\sigma^2/\nu)Q$ gives rate $(1/2)/(\sigma^2/\nu)=\nu/(2\sigma^2)$, proving \eqref{eq:norm-vargam}. For $V=(\sigma^2/n)Q$, the rate is $n/(2\sigma^2)$, proving \eqref{eq:norm-vargam-ml}. Both estimators use the same centered sum of squares, so both have shape $\nu/2$.
