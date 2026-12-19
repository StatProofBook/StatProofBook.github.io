---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-14 23:13:51

title: "Maximum likelihood estimation of the rate of an exponential distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Exponential distribution"
theorem: "Maximum likelihood estimation"

sources:
  - authors: "Taboga, Marco"
    year: 2021
    title: "Exponential distribution - Maximum Likelihood Estimation"
    in: "Lectures on probability theory and mathematical statistics"
    pages: "online appendix"
    url: "https://www.statlect.com/fundamentals-of-statistics/exponential-distribution-maximum-likelihood"

proof_id: "P590"
shortcut: "exp-mle"
username: "yuyu-yu-yu"
---


**Theorem:** Let $x_1,\ldots,x_n$ be nonnegative observations from $n \geq 1$ [independent and identically distributed](/D/iid) random variables with an [exponential distribution](/D/exp) of unknown rate $\lambda > 0$. Write $S = \sum_{i=1}^n x_i$ and $\bar{x} = S/n$. If $S > 0$, the unique [maximum likelihood estimate](/D/mle) of the rate is

$$ \label{eq:exp-mle}
\hat{\lambda} = \frac{n}{S} = \frac{1}{\bar{x}} \; .
$$

If $S = 0$, no finite maximum likelihood estimate exists.


**Proof:** By [independence](/D/ind), the [likelihood function](/D/lf) is the product of the individual [exponential densities](/P/exp-pdf). Therefore,

$$ \label{eq:exp-mle-likelihood}
\mathcal{L}(\lambda)
= \prod_{i=1}^n \lambda \exp(-\lambda x_i)
= \lambda^n \exp(-\lambda S) \; .
$$

The natural logarithm is strictly increasing, so the likelihood and the [log-likelihood](/D/llf) have the same maximizers. The latter and its derivative are

$$ \label{eq:exp-mle-score}
\begin{split}
\ell(\lambda) &= n\ln\lambda - \lambda S \; , \\
\ell'(\lambda) &= \frac{n}{\lambda} - S = \frac{n-\lambda S}{\lambda} \; .
\end{split}
$$

For $S > 0$, the derivative is positive on $(0,n/S)$, zero at $n/S$ and negative on $(n/S,\infty)$. Hence the log-likelihood has a unique global maximum at the rate in \eqref{eq:exp-mle}.

For $S = 0$, every observation is zero. With the [density at zero](/D/exp) given by $f(0) = \lambda$, the likelihood reduces to $\lambda^n$, which grows without bound as $\lambda \to \infty$.
