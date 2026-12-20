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

proof_id: "P595"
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

For $0\leq k < n$, differentiating the [binomial sum](/P/bin-pmf) and cancelling successive terms gives

$$ \label{eq:qci-decreasing}
\begin{split}
B_k'(t)
&= n\sum_{j=0}^{k-1}{n-1\choose j}t^j(1-t)^{n-1-j}
 - n\sum_{j=0}^{k}{n-1\choose j}t^j(1-t)^{n-1-j} \\
&= -n{n-1\choose k}t^k(1-t)^{n-1-k} < 0
\quad (0 < t < 1) ,
\end{split}
$$

with the first sum empty for $k=0$. By continuity, $B_k$ is strictly decreasing on $[0,1]$. Thus $\eqref{eq:qci-quantile}$ implies

$$ \label{eq:qci-bound}
B_{s-1}(a)-B_{r-1}(b)
\geq B_{s-1}(p)-B_{r-1}(p) .
$$

The right side is the sum in $\eqref{eq:qci-coverage}$. Equality holds precisely when $a=p=b$, equivalently when $b-a=\Pr(X_1=q)=0$.

For example, take $n=6$, $r=1$, $s=6$ and $p=1/2$. The interval from the sample minimum to the sample maximum covers a fixed median with probability at least $31/32$. If $\Pr(X_1=0)=\Pr(X_1=1)=1/2$, the median $q=0$ is missed only by six ones, so its coverage is $63/64$. For the same distribution the median $q=1/2$ lies in a gap and has coverage exactly $31/32$.
