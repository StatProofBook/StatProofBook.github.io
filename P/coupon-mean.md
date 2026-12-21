---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
affiliation: ""
e_mail: ""
date: 2026-11-30 01:35:01

title: "Expected number of draws to collect every coupon type"
chapter: "Statistical Models"
section: "Count data"
topic: "Other data sets"
theorem: "Coupon collector's problem"

sources:
  - authors: "Kyle Siegrist"
    year: 2022
    title: "The Coupon Collector Problem"
    in: "Probability, Mathematical Statistics, and Stochastic Processes"
    pages: "Section 12.7, Moments"
    url: "https://stats.libretexts.org/Bookshelves/Probability_Theory/Probability_Mathematical_Statistics_and_Stochastic_Processes_(Siegrist)/12%3A_Finite_Sampling_Models/12.07%3A_The_Coupon_Collector_Problem"

proof_id: "P589"
shortcut: "coupon-mean"
username: "apolmig"
---


**Theorem:** Suppose that each draw [independently](/D/ind) gives one of $m \geq 1$ equally likely coupon types, where $m$ is an integer. A collector starts with no coupons. If $T_m$ is the number of draws up to and including the first time the collector has every type, then its [expected value](/D/mean) is

$$ \label{eq:coupon-mean}
\mathrm{E}(T_m) = m \sum_{k=1}^{m}\frac{1}{k} \; .
$$


**Proof:** At the first time the collector has $j$ distinct types, let $W_j$ count the additional draws up to and including the next new type. The first stage starts before any draws, so $W_0=1$.

Fix the history at the start of stage $j$, where $0 \leq j<m$. To wait more than $r$ draws, each of the next $r$ draws must belong to the $j$ types already seen. Each has probability $j/m$ of doing so, independently of the history and of the other draws. This [probability](/D/prob) depends only on $j$. Averaging over histories therefore gives

$$ \label{eq:coupon-tail}
\begin{split}
p(W_j>0) &= 1 \\
p(W_j>r) &=(j/m)^r
\quad \text{for} \quad
r = 1,2,\ldots \; .
\end{split}
$$

Since $j/m<1$, this tail tends to zero and the stage ends [almost surely](/D/almost-sure). For a positive integer waiting time, count one for each $r=0,\ldots,W_j-1$ using the [indicator function](/D/ind-fct):

$$ \label{eq:coupon-indicator}
W_j = \sum_{r=0}^{\infty}\mathbf{1}_{\lbrace W_j>r\rbrace} \; .
$$

The terms are non-negative, so taking expectations term by term and summing the geometric series gives

$$ \label{eq:coupon-stage-mean}
\begin{split}
\mathrm{E}(W_j)
&= \sum_{r=0}^{\infty}p(W_j>r) \\
&= 1 + \sum_{r=1}^{\infty}(j/m)^r \\
&= \frac{m}{m-j} \; .
\end{split}
$$

The $m$ stages cover all draws through completion exactly once. By [linearity of expectation](/P/mean-lin) and with the substitution $k=m-j$, we get

$$ \label{eq:coupon-sum}
\begin{split}
\mathrm{E}(T_m)
&= \sum_{j=0}^{m-1}\mathrm{E}(W_j) \\
&= \sum_{j=0}^{m-1}\frac{m}{m-j} \\
&= m\sum_{k=1}^{m}\frac{1}{k} \; .
\end{split}
$$

This proves \eqref{eq:coupon-mean}. For example, for $m=3$ types of coupons, the stages take an average of $1$, $3/2$, and $3$ draws, giving $\mathrm{E}(T_m) = 11/2$ draws in total.