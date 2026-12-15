---
layout: proof
mathjax: true

author: "Artemis Data Desk (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-13 03:58:41

title: "Beta law of uniform order statistics"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Continuous uniform distribution"
theorem: "Distribution of an order statistic"

sources:
  - authors: "DasGupta, Anirban"
    year: 2011
    title: "Finite Sample Theory of Order Statistics and Extremes"
    in: "Probability for Statistics and Machine Learning"
    pages: "chapter 6"
    url: "https://www.stat.purdue.edu/~dasgupta/orderstats.pdf"

proof_id: "P656"
shortcut: "cuni-order"
username: "theyounganimation-rgb"
---


**Theorem:** Let $U_1,\ldots,U_n$ be [independent](/D/ind) with the [standard uniform distribution](/D/suni). Write $U_{(k)}$ for the $k$th smallest value, where $1\le k\le n$. Then

$$ \label{eq:cuni-order-beta}
U_{(k)}\sim\mathrm{Bet}(k,n+1-k) \; .
$$

**Proof:** For $0\le u\le1$, each observation falls at or below $u$ with [probability](/P/cuni-cdf) $u$. Hence the number at or below $u$ is [binomial](/D/bin) with parameters $n,u$. The event $U_{(k)}\le u$ occurs exactly when this count is at least $k$. Summing the [binomial masses](/P/bin-pmf) gives

$$ \label{eq:cuni-order-cdf}
F_k(u)=\sum_{j=k}^n\binom{n}{j}u^j(1-u)^{n-j} \; .
$$

For $0<u<1$, put $b_j=\binom{n-1}{j}u^j(1-u)^{n-1-j}$ for $0\le j<n$ and $b_n=0$. The identities $j\binom{n}{j}=n\binom{n-1}{j-1}$ and $(n-j)\binom{n}{j}=n\binom{n-1}{j}$ give

$$ \label{eq:cuni-order-cancel}
\begin{split}
F_k'(u)&=n\sum_{j=k}^n(b_{j-1}-b_j) \\
&=n b_{k-1} \\
&=\frac{n!}{(k-1)!(n-k)!}u^{k-1}(1-u)^{n-k} \; .
\end{split}
$$

The distribution function is continuous at both endpoints, with $F_k(0)=0$ and $F_k(1)=1$. Its [density](/P/pdf-cdf) on $(0,1)$ therefore integrates to one, with no endpoint masses. The kernel is exactly the [beta density](/P/beta-pdf) with the parameters in \eqref{eq:cuni-order-beta}.
