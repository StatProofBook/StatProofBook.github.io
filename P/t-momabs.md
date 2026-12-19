---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-19 22:11:05

title: "Absolute moments of the t-distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "t-distribution"
theorem: "Absolute moments"

sources:
  - authors: "Kirkby, J. Lars, Nguyen, Dang and Nguyen, Duy"
    year: 2024
    title: "Moments of Student's t-distribution: A Unified Approach"
    in: "arXiv:1912.01607v3"
    pages: "Theorem 2.2"
    url: "https://arxiv.org/abs/1912.01607v3"

proof_id: "P599"
shortcut: "t-momabs"
username: "yuyu-yu-yu"
---


**Theorem:** Let $T$ follow a [t-distribution](/D/t) with $\nu>0$ [degrees of freedom](/D/dof). For real $r$, the [expected value](/D/mean) of $\lvert T\rvert^r$ is finite if and only if $-1<r<\nu$. In this range,

$$ \label{eq:t-momabs}
\mathrm{E}[\lvert T\rvert^r] =
\nu^{r/2}
\frac{\Gamma((r+1)/2)\,\Gamma((\nu-r)/2)}
{\sqrt{\pi}\,\Gamma(\nu/2)} \; .
$$

For a positive integer $k<\nu$, the [raw moment](/D/mom-raw) $\mathrm{E}(T^k)$ is zero for odd $k$ and equals \eqref{eq:t-momabs} with $r=k$ for even $k$.


**Proof:** By the [definition of the t-distribution](/D/t), we can write

$$ \label{eq:t-momabs-ratio}
T=\frac{Z}{\sqrt{V/\nu}} \; , \qquad
Z\sim\mathcal{N}(0,1) \; , \qquad V\sim\chi^2(\nu) \; ,
$$

where $Z$ and $V$ are [independent](/D/ind). The square $U=Z^2$ has a [chi-squared distribution](/D/chi2) with one degree of freedom and is independent of $V$. Both $U$ and $V$ are positive with probability one, so for any real $r$,

$$ \label{eq:t-momabs-factors}
\lvert T\rvert^r = \left(\frac{\nu U}{V}\right)^{r/2}
= \nu^{r/2} U^{r/2} V^{-r/2} \; .
$$

By [independence](/P/mean-mult), the expectation factors as

$$ \label{eq:t-momabs-product}
\mathrm{E}[\lvert T\rvert^r]
= \nu^{r/2}\mathrm{E}[U^{r/2}]\,\mathrm{E}[V^{-r/2}] \; .
$$

This factorization also holds when a factor is infinite. Indeed, the integrand is nonnegative, so Tonelli's theorem permits iterated integration against the product distribution. Both expectations are strictly positive.

For $W\sim\chi^2(d)$, the [chi-squared density](/P/chi2-pdf) gives

$$ \label{eq:t-momabs-integral}
\mathrm{E}[W^s] = \frac{1}{2^{d/2}\Gamma(d/2)}
\int_0^\infty w^{d/2+s-1}e^{-w/2} \, \mathrm{d}w \; .
$$

The exponential ensures convergence at infinity for every real $s$. At zero it tends to one, so the integral converges exactly when $d/2+s>0$ and diverges logarithmically at equality. For $U$ and $V$ the respective conditions are

$$ \label{eq:t-momabs-range}
\frac{1}{2}+\frac{r}{2}>0
\quad\text{and}\quad
\frac{\nu}{2}-\frac{r}{2}>0 \; .
$$

Thus the product in \eqref{eq:t-momabs-product} is finite exactly for $-1<r<\nu$. In this interval the [chi-squared moment formula](/P/chi2-momraw) yields

$$ \label{eq:t-momabs-chi2}
\begin{split}
\mathrm{E}[U^{r/2}]
&= 2^{r/2}\frac{\Gamma((1+r)/2)}{\Gamma(1/2)} \; , \\
\mathrm{E}[V^{-r/2}]
&= 2^{-r/2}\frac{\Gamma((\nu-r)/2)}{\Gamma(\nu/2)} \; .
\end{split}
$$

Substitution into \eqref{eq:t-momabs-product} cancels the powers of two. Using $\Gamma(1/2)=\sqrt{\pi}$ gives \eqref{eq:t-momabs}.

Finally, for $k<\nu$ the integral for the raw moment is absolutely convergent. Since the [t-density](/P/t-pdf) is even, substituting $t=-x$ on the negative half-line gives

$$ \label{eq:t-momabs-parity}
\begin{split}
\mathrm{E}[T^k]
&= \int_0^\infty (-x)^k f_T(x) \, \mathrm{d}x
+ \int_0^\infty x^k f_T(x) \, \mathrm{d}x \\
&= \frac{1+(-1)^k}{2}\,\mathrm{E}[\lvert T\rvert^k] \; .
\end{split}
$$

For odd integers $k\geq\nu$, the positive and negative parts both have infinite expectation, so symmetry cannot be used to assign a mean of zero to $T^k$.
