---
layout: proof
mathjax: true

author: "valex0x"
date: 2026-12-16 23:04:00

title: "Mean and variance of the number of observed categories in a multinomial sample"
chapter: "Probability Distributions"
section: "Multivariate discrete distributions"
topic: "Multinomial distribution"
theorem: "Number of observed categories"

sources:
  - authors: "Gnedin A, Hansen B, Pitman J"
    year: 2007
    title: "Notes on the occupancy problem with infinitely many boxes: general asymptotics and power laws"
    in: "Probability Surveys"
    pages: "4, 146–171, eq. (3)"
    url: "https://doi.org/10.1214/07-PS092"
    doi: "10.1214/07-PS092"

proof_id: "P592"
shortcut: "mult-occ"
username: "valex0x"
---

**Theorem:** Let $X=(X_1,\ldots,X_k)$ follow a [multinomial distribution](/D/mult) with $n \geq 1$ independent trials and category probabilities $p_1,\ldots,p_k$. Let $K$ count the categories observed at least once. Write $q_i=(1-p_i)^n$ and, for $i \ne j$, $q_{ij}=(1-p_i-p_j)^n$. Then

$$ \label{eq:mult-occ}
\begin{aligned}
\mathrm{E}(K) &= \sum_{i=1}^k (1-q_i), \\
\mathrm{Var}(K) &= \sum_{i=1}^k q_i(1-q_i)
 +2\sum_{1\leq i<j\leq k}(q_{ij}-q_i q_j).
\end{aligned}
$$

**Proof:** For each category, let $Z_i$ be the indicator of $X_i=0$. Counting the categories missing from the sample gives

$$ \label{eq:missing}
K=k-\sum_{i=1}^k Z_i.
$$

A single trial avoids category $i$ with probability $1-p_i$. Independence across trials therefore gives $\mathrm{E}(Z_i)=\Pr(X_i=0)=q_i$. Taking expectations in \eqref{eq:missing} proves the first identity. Also, $Z_i^2=Z_i$, so $\mathrm{Var}(Z_i)=q_i(1-q_i)$.

For two distinct categories, the probability of avoiding both in one trial is $1-p_i-p_j$, since the two outcomes are mutually exclusive. Consequently,

$$ \label{eq:joint}
\mathrm{E}(Z_i Z_j)=\Pr(X_i=0,X_j=0)=q_{ij},
\qquad
\mathrm{Cov}(Z_i,Z_j)=q_{ij}-q_i q_j.
$$

Subtracting the sum in \eqref{eq:missing} from a constant preserves its variance. Expanding the variance of the sum gives one variance for each category and twice the covariance for each unordered pair, proving the second identity in \eqref{eq:mult-occ}.

The covariance terms are nonpositive because $1-p_i-p_j \leq (1-p_i)(1-p_j)$. For example, when $n=1$, the diagonal terms sum to $1-\sum_i p_i^2$, and the pair terms sum to its negative, as required by $K=1$.
