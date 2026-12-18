---
layout: proof
mathjax: true

author: "cheeseburgjp (AI-assisted)"
date: 2026-12-16 05:52:10

title: "Conditional distribution of multinomial counts given group totals"
chapter: "Probability Distributions"
section: "Multivariate discrete distributions"
topic: "Multinomial distribution"
theorem: "Conditional distribution given group totals"

sources:
  - authors: "Geyer, Charles J."
    year: 2026
    title: "Stat 5421 Notes: Sampling Schemes"
    in: "University of Minnesota"
    pages: "Corollary 2, retrieved on 2026-12-16"
    url: "https://www.stat.umn.edu/geyer/5421/notes/sampling.html"

proof_id: "P593"
shortcut: "mult-cond"
username: "cheeseburgjp"
---


**Theorem:** Let $X$ be a [multinomial](/D/mult) count vector from $n$ trials,

$$ \label{eq:mult-cond-X}
X \sim \mathrm{Mult}(n,[p_1,\ldots,p_k]) \; .
$$

Partition the $k$ categories into nonempty groups $A_1,\ldots,A_r$. For each group, let $X^{(j)}$ be its vector of counts, $T_j$ its total count and $s_j$ its probability,

$$ \label{eq:mult-cond-groups}
X^{(j)} = (X_i)_{i \in A_j} \; , \qquad
T_j = \sum_{i \in A_j} X_i \; , \qquad
s_j = \sum_{i \in A_j} p_i \; .
$$

Suppose that $s_j > 0$ for every group. Let $T = (T_1,\ldots,T_r)$ and let $t_1,\ldots,t_r$ be nonnegative integers summing to $n$. Given $T=t$, the group vectors are [conditionally independent](/D/ind-cond) with [conditional distributions](/D/dist-cond)

$$ \label{eq:mult-cond}
X^{(j)} \mid T=t \sim
\mathrm{Mult}\left(t_j,\left[\frac{p_i}{s_j}\right]_{i \in A_j}\right)
\quad \text{for } j=1,\ldots,r \; .
$$

A group with $t_j=0$ has all counts equal to zero.


**Proof:** Each trial selects exactly one group. Since the categories in a group are mutually exclusive, the [third probability axiom](/D/prob-ax) gives the group probability $s_j$. A specified sequence of group outcomes is an intersection of events, one per trial. Its probability is the [product of their probabilities](/P/prob-ind) because the trials are independent. Thus, by the [definition of the multinomial distribution](/D/mult), $T$ is multinomial with $n$ trials and probabilities $s_1,\ldots,s_r$. Its [probability mass function](/P/mult-pmf) gives

$$ \label{eq:mult-cond-total}
\mathrm{Pr}(T=t) = n! \prod_{j=1}^r \frac{s_j^{t_j}}{t_j!} > 0 \; .
$$

Take any nonnegative integer vector $x$ with $\sum_{i \in A_j} x_i=t_j$ for every $j$. Then $X=x$ implies $T=t$. By [conditional probability](/D/prob-cond), we can divide the [multinomial mass](/P/mult-pmf) of $x$ by \eqref{eq:mult-cond-total} to get

$$ \label{eq:mult-cond-ratio}
\begin{split}
\mathrm{Pr}(X=x \mid T=t)
&= \frac{\mathrm{Pr}(X=x)}{\mathrm{Pr}(T=t)} \\
&= \frac{n! \prod_{i=1}^k (p_i^{x_i}/x_i!)}
         {n! \prod_{j=1}^r (s_j^{t_j}/t_j!)} \\
&= \prod_{j=1}^r \left[
     \frac{t_j!}{s_j^{t_j}} \prod_{i \in A_j} \frac{p_i^{x_i}}{x_i!}
   \right] \; .
\end{split}
$$

Here a factor $0^0$ is interpreted as $1$. The last step cancels $n!$ and collects the category factors by group. Since the counts in group $j$ sum to $t_j$, we have $s_j^{t_j} = \prod_{i \in A_j} s_j^{x_i}$. Hence

$$ \label{eq:mult-cond-product}
\mathrm{Pr}(X=x \mid T=t)
= \prod_{j=1}^r \left[
   t_j! \prod_{i \in A_j} \frac{(p_i/s_j)^{x_i}}{x_i!}
  \right] \; .
$$

For each $j$, the probabilities $p_i/s_j$ in that group sum to one. The bracket is therefore the [multinomial probability mass](/P/mult-pmf) in \eqref{eq:mult-cond}. If any group total is wrong, both the conditional mass and the product of these group masses are zero.

The allowed counts of one group impose no further restrictions on any other group once the totals are fixed. Summing over all groups except $j$ removes their factors, since each sums to one. This leaves precisely the $j$-th factor as the conditional marginal mass. Thus \eqref{eq:mult-cond-product} is the product of the conditional marginals, proving [conditional independence](/D/ind-cond).
