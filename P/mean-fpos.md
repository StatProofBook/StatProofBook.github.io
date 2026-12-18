---
layout: proof
mathjax: true

author: "Alexander Rigsby (AI-assisted)"
affiliation: ""
e_mail: ""
date: 2026-11-30 11:20:00

title: "Expected value of a finite-population order statistic"
chapter: "General Theorems"
section: "Probability theory"
topic: "Expected value"
theorem: "Finite-population order statistic"

sources:
  - authors: "B. O’Neill"
    year: 2025
    title: "The Distribution of Order Statistics Under Sampling Without Replacement"
    in: "Journal of Statistical Theory and Applications"
    pages: "vol. 24, pp. 663–698, Theorem 2"
    doi: "10.1007/s44199-025-00125-y"

proof_id: "P592"
shortcut: "mean-fpos"
username: "ACR97"
---


**Theorem:** Let $N$ and $n$ be integers with $1 \leq n \leq N$, and draw a [simple random sample without replacement](/D/samp-srs) of size $n$ from labels $\left\lbrace 1, \ldots, N \right\rbrace$. Write its elements as $X_{(1)} < \cdots < X_{(n)}$. For $1 \leq r \leq n$, the [expected value](/D/mean) of the $r$-th order statistic is

$$ \label{eq:fpos-mean}
\mathrm{E}\left(X_{(r)}\right) = \frac{r(N+1)}{n+1} \; .
$$


**Proof:** Let the gaps between consecutive selected integers and at the two ends of the population be

$$ \label{eq:fpos-gaps}
\begin{split}
G_0 &= X_{(1)} - 1 \quad \text{and} \\
G_j &= X_{(j+1)} - X_{(j)} - 1 \quad \text{for} \quad 1 \leq j < n \quad \text{and} \\
G_n &= N - X_{(n)} \; .
\end{split}
$$

Together, these gaps count all $N-n$ unselected integers. Conversely, for any tuple $\left(g_0, \ldots, g_n\right)$ of non-negative integers summing to $N-n$, let

$$ \label{eq:fpos-inverse}
x_{(i)} = i + \sum_{j=0}^{i-1} g_j \quad \text{for} \quad 1 \leq i \leq n \; .
$$

These values are strictly increasing, satisfy $x_{(1)} \geq 1$ and $x_{(n)} = N-g_n \leq N$, and recover the original gap tuple. This gives a bijection between the equally likely subsets and the gap tuples.

Thus, the gap vector is uniform over these tuples. Permuting the coordinates preserves the set and its uniform law, so all gaps have the same expectation. By linearity of expectation, we get

$$ \label{eq:fpos-gapmean}
\begin{split}
(n+1)\,\mathrm{E}(G_0)
&= \sum_{j=0}^{n} \mathrm{E}(G_j) \\
&= \mathrm{E}\left(\sum_{j=0}^{n} G_j\right) \\
&= N-n \; .
\end{split}
$$

Therefore, applying \eqref{eq:fpos-inverse} to the random subset gives

$$ \label{eq:fpos-rankmean}
\begin{split}
\mathrm{E}\left(X_{(r)}\right)
&= r + \sum_{j=0}^{r-1} \mathrm{E}(G_j) \\
&= r + r\,\frac{N-n}{n+1} \\
&= \frac{r(N+1)}{n+1} \; .
\end{split}
$$