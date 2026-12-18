---
layout: proof
mathjax: true
author: "Alexander Rigsby (AI-assisted contribution)"
date: 2026-11-30 11:20:00
title: "Expected value of a finite-population order statistic"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Finite-population order statistic"
theorem: "Expected value"
sources:
  - authors: "B. O’Neill"
    year: 2025
    title: "The Distribution of Order Statistics Under Sampling Without Replacement"
    in: "Journal of Statistical Theory and Applications"
    pages: "24: 663–698, Theorem 2"
    doi: "10.1007/s44199-025-00125-y"
proof_id: "P0"
shortcut: "fpos-mean"
username: "ACR97"
---

**Theorem:** Let $N$ and $n$ be integers with $1 \le n \le N$, and choose an $n$-element subset of $\{1,\ldots,N\}$ uniformly at random. Write its elements as $X_{(1)}<\cdots<X_{(n)}$. For $1 \le r \le n$,

$$ \label{eq:fpos-mean}
\mathbb{E}[X_{(r)}]=\frac{r(N+1)}{n+1}.
$$

**Proof:** Define the gaps by $G_0=X_{(1)}-1$, $G_j=X_{(j+1)}-X_{(j)}-1$ for $1\le j<n$, and $G_n=N-X_{(n)}$. These gaps count all $N-n$ unselected integers. Conversely, for any tuple $(g_0,\ldots,g_n)$ of nonnegative integers summing to $N-n$, the values $x_i=i+\sum_{j=0}^{i-1}g_j$ for $1\le i\le n$ are strictly increasing, satisfy $x_1\ge 1$ and $x_n=N-g_n\le N$, and recover exactly those gaps. This gives a bijection between the equally likely subsets and the gap tuples.

The gap vector is therefore uniform over these tuples. Permuting the coordinates preserves this set and its uniform law, so the coordinates have equal expectations. Since their sum is $N-n$, each has expectation $(N-n)/(n+1)$. Taking expectations of $X_{(r)}=r+\sum_{j=0}^{r-1}G_j$ gives

$$
\mathbb{E}[X_{(r)}]=r+r\frac{N-n}{n+1}=\frac{r(N+1)}{n+1},
$$

which proves \eqref{eq:fpos-mean}.

This contribution was drafted and checked with AI assistance.
