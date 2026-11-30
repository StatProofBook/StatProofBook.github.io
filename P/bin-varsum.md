---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
date: 2026-11-30 04:35:00

title: "Variance inequality for a sum of independent binomial random variables"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Binomial distribution"
theorem: "Variance inequality for independent binomial sums"

sources:
  - authors: "Wassily Hoeffding"
    year: 1956
    title: "On the Distribution of the Number of Successes in Independent Trials"
    in: "The Annals of Mathematical Statistics"
    pages: "27(3), pp. 713-721, Theorem 3"
    doi: "10.1214/aoms/1177728178"
    url: "https://doi.org/10.1214/aoms/1177728178"

proof_id: "P589"
shortcut: "bin-varsum"
username: "apolmig"
---


**Theorem:** Let $X_1,\ldots,X_m$ be [independent](/D/ind) [binomial](/D/bin) random variables with $X_i\sim\mathrm{Bin}(n_i,p_i)$. Write $S=\sum_{i=1}^m X_i$ and assume that the total number of trials $N=\sum_{i=1}^m n_i$ is positive. Let $Y\sim\mathrm{Bin}(N,\bar p)$ have the trial-weighted success probability

$$ \label{eq:bin-varsum-weighted-probability}
\bar p=\frac{1}{N}\sum_{i=1}^m n_i p_i.
$$

Then $S$ and $Y$ have the same mean, and their [variances](/D/var) satisfy

$$ \label{eq:bin-varsum}
\mathrm{Var}(Y)-\mathrm{Var}(S)=\sum_{i=1}^m n_i(p_i-\bar p)^2\geq 0 .
$$

Equality holds exactly when all groups with at least one trial have the same success probability.

**Proof:** The [binomial mean](/P/bin-mean) gives $\mathrm{E}(S)=\sum_{i=1}^m n_i p_i=N\bar p=\mathrm{E}(Y)$. By [additivity of variance under independence](/P/var-add) and the [binomial variance formula](/P/bin-var),

$$ \label{eq:bin-varsum-variances}
\mathrm{Var}(S)=\sum_{i=1}^m n_i p_i(1-p_i),\qquad
\mathrm{Var}(Y)=N\bar p(1-\bar p).
$$

Subtracting cancels the terms linear in the probabilities. The remaining difference is $\sum_{i=1}^m n_i p_i^2-N\bar p^2$. Expanding the squares on the right-hand side of \eqref{eq:bin-varsum} gives the same expression,

$$ \label{eq:bin-varsum-squares}
\sum_{i=1}^m n_i(p_i-\bar p)^2
=\sum_{i=1}^m n_i p_i^2-2\bar p\sum_{i=1}^m n_i p_i+\bar p^2\sum_{i=1}^m n_i
=\sum_{i=1}^m n_i p_i^2-N\bar p^2 .
$$

Each summand $n_i(p_i-\bar p)^2$ is nonnegative. Their sum vanishes precisely when $p_i=\bar p$ for every $i$ with $n_i>0$. In that case $S$ counts successes in $N$ independent trials with the same success probability, so $S$ itself has the distribution of $Y$.
