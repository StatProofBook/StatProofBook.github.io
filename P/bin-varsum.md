---
layout: proof
mathjax: true

author: "apolmig with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-11-30 04:35:00

title: "Variance inequality for a sum of independent binomial random variables"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Binomial distribution"
theorem: "Variance inequality"

sources:
  - authors: "Wassily Hoeffding"
    year: 1956
    title: "On the Distribution of the Number of Successes in Independent Trials"
    in: "The Annals of Mathematical Statistics"
    pages: "vol. 27, iss. 3, pp. 713-721, Theorem 3"
    doi: "10.1214/aoms/1177728178"
    url: "https://doi.org/10.1214/aoms/1177728178"

proof_id: "P599"
shortcut: "bin-varsum"
username: "apolmig"
---


**Theorem:** Let $X_1,\ldots,X_m$ be [independent](/D/ind) [binomial](/D/bin) [random variables](/D/rvar) with $X_i\sim\mathrm{Bin}(n_i,p_i)$. Write their sum as $S=\sum_{i = 1}^m X_i$ and assume that the total number of trials $N=\sum_{i = 1}^m n_i$ is positive. Let $Y\sim\mathrm{Bin}(N,\bar{p})$ have the trial-weighted success probability

$$ \label{eq:bin-varsum-weighted-probability}
\bar{p}=\frac{1}{N}\sum_{i = 1}^m n_i p_i \; .
$$

Then $S$ and $Y$ have the same mean, and their [variances](/D/var) satisfy

$$ \label{eq:bin-varsum}
\mathrm{Var}(Y)-\mathrm{Var}(S)=\sum_{i = 1}^m n_i\left(p_i - \bar{p}\right)^2 \geq 0 \; .
$$

Equality holds exactly when all $X_i$ with at least one trial have the same success probability.


**Proof:** By [linearity of expectation](/P/mean-lin) and the [binomial mean](/P/bin-mean), we have

$$ \label{eq:bin-varsum-means}
\begin{split}
  \mathrm{E}(S)
&=\sum_{i = 1}^{m}\mathrm{E}(X_i)
 =\sum_{i = 1}^{m}n_i p_i\\
&=N\bar{p}
 =\mathrm{E}(Y) \; .
\end{split}
$$

By [additivity of the variance under independence](/P/var-add) and the [variance of the binomial distribution](/P/bin-var), the difference in variances is

$$ \label{eq:bin-varsum-diff}
\begin{split}
\mathrm{Var}(Y)-\mathrm{Var}(S)
&=N\bar{p}(1-\bar{p})-\sum_{i = 1}^{m}n_i p_i(1-p_i)\\
&=\left(N\bar{p}-\sum_{i = 1}^{m}n_i p_i\right)
+\sum_{i = 1}^{m}n_i p_i^2-N\bar{p}^2\\
&=\sum_{i = 1}^{m}n_i p_i^2-N\bar{p}^2
\end{split}
$$

where the bracket disappears thanks to $\eqref{eq:bin-varsum-means}$. Expanding the weighted squares gives the same quantity,

$$ \label{eq:bin-varsum-squares}
\begin{split}
\sum_{i = 1}^{m}n_i\left(p_i - \bar{p}\right)^2
&=\sum_{i = 1}^{m}n_i p_i^2-2\bar{p}\sum_{i = 1}^{m}n_i p_i
+\bar{p}^2\sum_{i = 1}^{m}n_i\\
&=\sum_{i = 1}^{m}n_i p_i^2-2N\bar{p}^2+N\bar{p}^2\\
&=\sum_{i = 1}^{m}n_i p_i^2-N\bar{p}^2 \; .
\end{split}
$$

Every summand on the left is non-negative. The sum is zero exactly when $p_i=\bar{p}$ for each $i$ with $n_i > 0$.