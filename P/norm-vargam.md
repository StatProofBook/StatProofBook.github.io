---
layout: proof
mathjax: true

author: "apolmig"
affiliation: ""
e_mail: ""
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

proof_id: "P607"
shortcut: "norm-vargam"
username: "apolmig"
---


**Theorem:** Let $X_1,\ldots,X_n$ be [independent](/D/ind) [normal](/D/norm) random variables with common mean $\mu$ and variance $\sigma^2>0$, where $n\geq2$. With [sample mean](/D/mean-samp) $\bar{X}$, the [unbiased sample variance](/D/var-samp) satisfies

$$ \label{eq:norm-vargam}
s^2=\frac{1}{n-1}\sum_{i=1}^{n}(X_i-\bar{X})^2
\sim\mathrm{Gam}\left(\frac{n-1}{2},\frac{n-1}{2\sigma^2}\right).
$$

For the divisor $n$ we have

$$ \label{eq:norm-vargam-ml}
\hat{\sigma}^2=\frac{1}{n}\sum_{i=1}^{n}(X_i-\bar{X})^2
\sim\mathrm{Gam}\left(\frac{n-1}{2},\frac{n}{2\sigma^2}\right).
$$

Here $\mathrm{Gam}(a,b)$ denotes the [gamma distribution](/D/gam) with shape $a$ and rate $b$.


**Proof:** Write $\nu=n-1$. By the [chi-squared sampling law](/P/norm-chi2) and the [gamma representation of the chi-squared distribution](/P/chi2-gam),

$$ \label{eq:ng-chi}
Q=\frac{1}{\sigma^2}\sum_{i=1}^{n}(X_i-\bar{X})^2
=\frac{\nu s^2}{\sigma^2}\sim\chi^2_\nu=\mathrm{Gam}\left(\frac{\nu}{2},\frac12\right).
$$

[Multiplying a gamma variable by $c>0$](/P/gam-scal) leaves its shape unchanged and divides its rate by $c$. For the unbiased variance use $c=\sigma^2/\nu$, giving

$$ \label{eq:ng-unbiased}
\begin{split}
s^2=\frac{\sigma^2}{\nu}Q
&\sim\mathrm{Gam}\left(\frac{\nu}{2},\frac{1/2}{\sigma^2/\nu}\right)\\
&=\mathrm{Gam}\left(\frac{n-1}{2},\frac{n-1}{2\sigma^2}\right).
\end{split}
$$

For the second estimator use $c=\sigma^2/n$, giving

$$ \label{eq:ng-ml}
\begin{split}
\hat{\sigma}^2=\frac{\nu}{n}s^2=\frac{\sigma^2}{n}Q
&\sim\mathrm{Gam}\left(\frac{\nu}{2},\frac{1/2}{\sigma^2/n}\right)\\
&=\mathrm{Gam}\left(\frac{n-1}{2},\frac{n}{2\sigma^2}\right).
\end{split}
$$
