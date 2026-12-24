---
layout: proof
mathjax: true

author: "Haifeng Cheng (AI-assisted)"
affiliation: ""
e_mail: ""
date: 2026-12-20 23:32:00

title: "Coverage of an order-statistic confidence interval for a population quantile"
chapter: "General Theorems"
section: "Estimation theory"
topic: "Interval estimates"
theorem: "Coverage of an order-statistic interval for a quantile"

sources:
  - authors: "Stark, Philip B."
    year: 2010
    title: "The population model"
    in: "Statistics 240: Nonparametric and Robust Methods, Lecture Notes"
    pages: "Chapter 5, Confidence intervals for quantiles from iid observations and the following exercise"
    url: "https://www.stat.berkeley.edu/~stark/Teach/S240/Notes/ch5.htm"

proof_id: "P0"
shortcut: "q-ci"
username: "HaifengCheng-chengdu"
---


**Theorem:** Let $X_1,\ldots,X_n$ be [independent and identically distributed](/D/iid) real [random variables](/D/rvar) with [cumulative distribution function](/D/cdf) $F$. Write $X_{(1)}\leq\cdots\leq X_{(n)}$ for the ordered sample, retaining ties. Fix $0 < p < 1$ and a real number $q$ satisfying the population $p$-quantile condition

$$ \label{eq:qci-quantile}
a := F(q^-) = \Pr(X_1 < q) \leq p \leq \Pr(X_1\leq q) = F(q) =: b .
$$

For fixed ranks $1\leq r < s\leq n$, use $[X_{(r)},X_{(s)}]$ as a [confidence interval](/D/ci), counting both endpoints as covered. Its coverage probability satisfies

$$ \label{eq:qci-coverage}
\begin{split}
\Pr\!\left(X_{(r)}\leq q\leq X_{(s)}\right)
&= B_{s-1}(a)-B_{r-1}(b) \\
&\geq \sum_{j=r}^{s-1}{n\choose j}p^j(1-p)^{n-j} ,
\end{split}
$$

where $B_k(t)$ is the [binomial cumulative distribution function](/P/bin-cdf) at $k$ for $n$ trials with success probability $t$. Equality holds if and only if $\Pr(X_1=q)=0$.


**Proof:** To track the two closed endpoints, count observations strictly below $q$ and observations at or below $q$ separately. By the [definition of the binomial distribution](/D/bin),

$$ \label{eq:qci-counts}
\begin{split}
L &= \sum_{i=1}^n \mathbf{1}\left\lbrace X_i < q\right\rbrace \sim \mathrm{Bin}(n,a) , \\
U &= \sum_{i=1}^n \mathbf{1}\left\lbrace X_i\leq q\right\rbrace \sim \mathrm{Bin}(n,b) .
\end{split}
$$

The upper endpoint is at least $q$ exactly when $L\leq s-1$. Among these samples, the ones that miss $q$ have $X_{(r)}>q$, or equivalently $U\leq r-1$. Since $L\leq U$ and $r < s$, every sample with $U\leq r-1$ also has $L\leq s-1$. Subtracting the probabilities gives the identity in $\eqref{eq:qci-coverage}$.

To compare the two tails at a common success probability, fix $0\leq k < n$. Summing the [binomial mass function](/P/bin-pmf) gives

$$ \label{eq:qci-cdf}
B_k(t) = \sum_{j=0}^k {n\choose j}t^j(1-t)^{n-j} \, .
$$

Differentiate for $0 < t < 1$. Differentiating $t^j$ contributes a factor $j{n\choose j}=n{n-1\choose j-1}$ for $j\geq 1$. Differentiating $(1-t)^{n-j}$ contributes $-(n-j){n\choose j}=-n{n-1\choose j}$. Reindexing the first sum by replacing $j$ with $j+1$ gives

$$ \label{eq:qci-decreasing}
\begin{split}
B_k'(t)
&= n\sum_{j=0}^{k-1}{n-1\choose j}t^j(1-t)^{n-1-j}
 - n\sum_{j=0}^{k}{n-1\choose j}t^j(1-t)^{n-1-j} \\
&= -n{n-1\choose k}t^k(1-t)^{n-1-k} < 0
\quad (0 < t < 1) ,
\end{split}
$$

with the first sum empty for $k=0$. The polynomial $B_k$ is continuous at both endpoints, so the mean value theorem gives strict decrease on $[0,1]$. Since $a \leq p \leq b$, both differences on the right below are nonnegative.

$$ \label{eq:qci-bound}
\begin{split}
&\left[B_{s-1}(a)-B_{r-1}(b)\right]
 -\left[B_{s-1}(p)-B_{r-1}(p)\right]\\
&\qquad=\left[B_{s-1}(a)-B_{s-1}(p)\right]
 +\left[B_{r-1}(p)-B_{r-1}(b)\right]\geq 0 \, .
\end{split}
$$

By $\eqref{eq:qci-cdf}$, subtracting $B_{r-1}(p)$ from $B_{s-1}(p)$ leaves the terms from $r$ through $s-1$ in $\eqref{eq:qci-coverage}$. Equality requires both differences in $\eqref{eq:qci-bound}$ to vanish. Strict decrease makes this equivalent to $a=p=b$. By $\eqref{eq:qci-quantile}$ this happens exactly when $b-a=\Pr(X_1=q)=0$.
