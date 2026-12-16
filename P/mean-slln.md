---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
date: 2026-11-30 04:37:00

title: "Strong law of large numbers"
chapter: "General Theorems"
section: "Probability theory"
topic: "Expected value"
theorem: "Strong law of large numbers"

sources:
  - authors: "N. Etemadi"
    year: 1981
    title: "An elementary proof of the strong law of large numbers"
    in: "Zeitschrift für Wahrscheinlichkeitstheorie und Verwandte Gebiete"
    pages: "55, pp. 119-122, Theorem 1"
    doi: "10.1007/BF01013465"
    url: "https://doi.org/10.1007/BF01013465"

proof_id: "P588"
shortcut: "mean-slln"
username: "apolmig"
---


**Theorem:** Let $X_1,X_2,\ldots$ be identically distributed real random variables with $\mathrm{E}\lvert X_1\rvert<\infty$ and mean $\mu=\mathrm{E}(X_1)$. If every two distinct variables are independent, the [sample mean](/D/mean-samp) converges to $\mu$ almost surely,

$$ \label{eq:mean-slln}
\Pr\!\left(\lim_{n\to\infty}\frac{1}{n}\sum_{i=1}^n X_i=\mu\right)=1.
$$

In particular, the result holds for [independent and identically distributed](/D/iid) observations.

**Proof:** First consider nonnegative $X_i$. Set $Y_i=X_i$ when $X_i\le i$ and $Y_i=0$ otherwise. Write $T_n=\sum_{i=1}^n Y_i$. Because the $X_i$ have the same law,

$$ \label{eq:mean-slln-truncation}
\sum_{i=1}^\infty \Pr(X_i>i)
=\mathrm{E}\left[\sum_{i=1}^\infty\mathbf{1}_{\{X_1>i\}}\right]
\le \mathrm{E}(X_1)<\infty.
$$

The probability of any truncation after index $m$ is at most the tail of this series. Thus, almost surely, only finitely many $Y_i$ differ from $X_i$. It suffices to prove $T_n/n\to\mu$. The variable $Y_i$ has the same law as $X_1$ truncated at $i$ in the same way. These truncations of $X_1$ increase to $X_1$, so $\mathrm{E}(Y_i)\to\mu$ by monotone convergence. Their averages $\mathrm{E}(T_n)/n$ also tend to $\mu$.

Fix $a>1$ and let $n_k=\lfloor a^k\rfloor$ for $k\ge1$. For each integer $i\ge1$, $n_k\ge i$ implies $a^k\ge i$. Since $n_k\ge a^k/2$, summing a geometric series gives

$$ \label{eq:mean-slln-geometric}
\sum_{k:n_k\ge i}\frac{1}{n_k^2}
\le 4\sum_{k:a^k\ge i}a^{-2k}
\le \frac{4}{(1-a^{-2})i^2}.
$$

The truncated variables are pairwise independent and each has finite variance. Their variances therefore add. Bounding each variance by its second moment and interchanging nonnegative sums gives

$$ \label{eq:mean-slln-variance}
\sum_{k=1}^\infty\frac{\mathrm{Var}(T_{n_k})}{n_k^2}
\le \frac{4}{1-a^{-2}}\,
\mathrm{E}\left[\sum_{i=1}^\infty
\frac{X_1^2\mathbf{1}_{\{X_1\le i\}}}{i^2}\right]
\le \frac{8\mu}{1-a^{-2}}.
$$

For the last bound, fix $x>0$ and put $m=\max(1,\lceil x\rceil)$. Then $\sum_{i=m}^\infty i^{-2}\le m^{-2}+\int_m^\infty t^{-2}\,\mathrm{d}t\le 2/m$. Multiplication by $x^2$ gives at most $2x$ since $m\ge x$. For $x=0$ the summand vanishes.

By [Chebyshev's inequality](/P/cheb-ineq), equation $\eqref{eq:mean-slln-variance}$ makes $\sum_k\Pr(\lvert T_{n_k}-\mathrm{E}(T_{n_k})\rvert>\varepsilon n_k)$ finite for every $\varepsilon>0$. As in $\eqref{eq:mean-slln-truncation}$, these deviations occur only finitely often almost surely. Taking $\varepsilon=1/j$ for every positive integer $j$ shows that $T_{n_k}/n_k\to\mu$ almost surely.

For $n_k\le n<n_{k+1}$, nonnegativity gives

$$ \label{eq:mean-slln-squeeze}
\frac{T_{n_k}}{n_{k+1}}\le\frac{T_n}{n}\le\frac{T_{n_{k+1}}}{n_k}.
$$

Since $n_{k+1}/n_k\to a$, the lower and upper limits of $T_n/n$ lie between $\mu/a$ and $a\mu$ almost surely. Take the intersection of these probability-one events for the countable choices $a=1+1/j$, then let $j\to\infty$. This proves the claimed limit for nonnegative variables.

For general $X_i$, apply the result separately to $X_i^+=\max(X_i,0)$ and $X_i^-=\max(-X_i,0)$. Each sequence is pairwise independent, identically distributed, and integrable. Subtracting the limits on their common probability-one event gives $\mathrm{E}(X_1^+)-\mathrm{E}(X_1^-)=\mu$, proving $\eqref{eq:mean-slln}$.
