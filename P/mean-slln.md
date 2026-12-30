---
layout: proof
mathjax: true

author: "apolmig with Codex (AI agent)"
affiliation: ""
e_mail: ""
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
    pages: "vol. 55, pp. 119-122, Theorem 1"
    doi: "10.1007/BF01013465"
    url: "https://doi.org/10.1007/BF01013465"

proof_id: "P600"
shortcut: "mean-slln"
username: "apolmig"
---


**Theorem:** Let $X_1, X_2, \ldots$ be [pairwise independent](/D/ind), [identically distributed](/D/dist) real [random variables](/D/rvar). Suppose that $\mathrm{E}(\lvert X_1\rvert)\lt \infty$ and write $\mu = \mathrm{E}(X_1)$ for their common [expected value](/D/mean). The [sample mean](/D/mean-samp) is defined as

$$ \label{eq:slln-mean}
\bar{X} = \frac{1}{n} \sum_{i = 1}^{n} X_i \; .
$$

Then, $\bar{X}$ converges to $\mu$ [almost surely](/D/almost-sure), i.e.

$$ \label{eq:mean-slln}
\mathrm{Pr}\left(\lim_{n \to \infty}\bar{X} = \mu\right) = 1 \; .
$$


**Proof:** First, suppose that $X_i \geq 0$. We will bound the observations to obtain [finite variances](/D/var), prove [almost sure convergence](/D/almost-sure) along a sequence of [sample sizes](/D/samp-size) and then fill the gaps using monotonicity of the partial sums.

Using the [indicator function](/D/ind-fct), define

$$ \label{eq:slln-truncate}
Y_i = X_i \mathbf{1}_{\left\lbrace X_i \leq i \right\rbrace },\quad T_n = \sum_{i = 1}^{n} Y_i \; .
$$

For $x \geq 0$, the number of positive integers strictly below $x$ is at most $\lfloor x\rfloor$. In other words, it holds that $\sum_{i = 1}^{\infty}\mathbf{1}_{\left\lbrace x > i \right\rbrace } \leq x$. The summands are non-negative, so monotone convergence permits the exchange of expectation and summation. Identical distributions give

$$ \label{eq:slln-tail}
\begin{split}
\sum_{i = 1}^{\infty}\mathrm{Pr}(X_i > i)
&= \sum_{i = 1}^{\infty}\mathrm{E}\left(\mathbf{1}_{\left\lbrace X_1 > i \right\rbrace }\right) \\
&= \mathrm{E}\left(\sum_{i = 1}^{\infty}\mathbf{1}_{\left\lbrace X_1 > i \right\rbrace }\right)
\leq \mathrm{E}(X_1) = \mu \lt \infty \; .
\end{split}
$$

The [union bound](/P/bool-ineq) now yields

$$ \label{eq:slln-last}
\mathrm{Pr}\left(\bigcup_{i = m}^{\infty}\left\lbrace X_i \neq Y_i \right\rbrace \right)
\leq \sum_{i = m}^{\infty}\mathrm{Pr}(X_i > i) \to 0
\quad \text{as} \quad
m \to \infty \; .
$$

The events on the left decrease to the event of infinitely many changes. Hence, almost surely, there is a finite $M$ after which no observation changes. For $n \geq M$, we obtain

$$ \label{eq:slln-finite}
\bar{X}-\frac{T_n}{n} = \frac{1}{n} \sum_{i = 1}^{M}(X_i-Y_i) \to 0 \; ,
$$

because the numerator is a fixed finite sum on each such outcome. Moreover,

$$ \label{eq:slln-expectation}
\begin{split}
\mathrm{E}(Y_i)&= \mathrm{E}\left(X_1 \mathbf{1}_{\left\lbrace X_1 \leq i \right\rbrace }\right) \to \mu \; , \\
\frac{\mathrm{E}(T_n)}{n} &= \frac{1}{n} \sum_{i = 1}^{n}\mathrm{E}(Y_i) \to \mu \; .
\end{split}
$$

The first limit follows by monotone convergence. For the second, the contribution of any fixed initial segment of the average tends to zero, while every remaining term can be made arbitrarily close to $\mu$.

Fix $a > 1$ and let $n_k = \lfloor a^k\rfloor$ for $k \geq 1$. For each $i \geq 1$, let $k_i$ be the first positive integer with $a^{k_i} \geq i$. Since $n_k \geq a^k/2$, we get

$$ \label{eq:slln-geom}
\sum_{k: \, n_k \geq i}\frac{1}{n_k^2}
\leq 4\sum_{k = k_i}^{\infty}a^{-2k}
=\frac{4a^{-2k_i}}{1-a^{-2}} \leq \frac{4}{(1-a^{-2})i^2} \; .
$$

Each $Y_i$ is bounded and depends only on $X_i$. Thus, the $Y_i$ are [pairwise independent](/D/ind) and their [cross-covariances disappear](/D/cov-ind). We first add variances and bound them by second moments. We can then exchange the non-negative sums and apply $\eqref{eq:slln-geom}$:

$$ \label{eq:slln-series}
\begin{split}
   \sum_{k = 1}^{\infty}\frac{\mathrm{Var}(T_{n_k})}{n_k^2}
&= \sum_{k = 1}^{\infty}\frac{1}{n_k^2}\sum_{i = 1}^{n_k}\mathrm{Var}(Y_i) \\
&\leq \sum_{k = 1}^{\infty}\frac{1}{n_k^2}\sum_{i = 1}^{n_k}\mathrm{E}(Y_i^2) \\
&= \sum_{k = 1}^{\infty}\frac{1}{n_k^2}\sum_{i = 1}^{n_k} \mathrm{E}\left(X_1^2 \mathbf{1}_{\left\lbrace X_1 \leq i \right\rbrace }\right) \\
&= \sum_{i = 1}^{\infty}\mathrm{E}\left(X_1^2 \mathbf{1}_{\left\lbrace X_1 \leq i \right\rbrace }\right) \sum_{k: \, n_k \geq i}\frac{1}{n_k^2} \\
&\leq \frac{4}{1-a^{-2}}\mathrm{E}\left( \sum_{i = 1}^{\infty}\frac{X_1^2 \mathbf{1}_{\left\lbrace X_1 \leq i \right\rbrace }}{i^2} \right) \; .
\end{split}
$$

For $x \geq 0$, let $m = \max(1,\lceil x\rceil)$. Then, it holds that

$$ \label{eq:slln-integral}
\begin{split}
\sum_{i = 1}^{\infty}\frac{x^2 \mathbf{1}_{\left\lbrace x \leq i \right\rbrace }}{i^2}
&= x^2\sum_{i = m}^{\infty}i^{-2} \\
&\leq x^2\left(m^{-2}+\int_m^\infty t^{-2}\,\mathrm{d}t\right) \\
&\leq \frac{2x^2}{m} \leq 2x \; .
\end{split}
$$

Consequently, only a [first moment](/P/momraw-1st) is needed. Define $D_k = (T_{n_k}-\mathrm{E}(T_{n_k}))/n_k$. For $\epsilon > 0$, [Chebyshev's inequality](/P/cheb-ineq) then gives

$$ \label{eq:slln-cheb}
\begin{split}
\mathrm{Pr}(\lvert D_k\rvert \geq \epsilon)
&\leq \frac{\mathrm{Var}(T_{n_k})}{\epsilon^2 n_k^2} \; , \\
\sum_{k = 1}^{\infty}\mathrm{Pr}(\lvert D_k\rvert \geq \epsilon)
&\leq \frac{8\mu}{\epsilon^2(1-a^{-2})} \lt \infty \; .
\end{split}
$$

By the same tail bound as in $\eqref{eq:slln-last}$, only finitely many of these deviations occur [almost surely](/D/almost-sure). Intersecting the probability-one events for $\epsilon = 1/j$ with $j = 1, 2, \ldots$, gives $D_k \to 0$ almost surely. From $\eqref{eq:slln-expectation}$,

$$ \label{eq:slln-subsequence}
\frac{T_{n_k}}{n_k} = D_k + \frac{\mathrm{E}(T_{n_k})}{n_k}
\to 0 + \mu \quad \text{almost surely} \; .
$$

For $n_k \leq n \lt n_{k+1}$, we have $T_{n_k} \leq T_n \leq T_{n_{k+1}}$ by non-negativity. Bounding the denominator in the opposite direction gives

$$ \label{eq:slln-squeeze}
\frac{T_{n_k}}{n_k}\frac{n_k}{n_{k+1}}
\leq \frac{T_n}{n}
\leq \frac{T_{n_{k+1}}}{n_{k+1}}\frac{n_{k+1}}{n_k} \; .
$$

Since $n_k/a^k \to 1$, the two ratios of [sample sizes](/D/samp-size) tend to $1/a$ and $a$. Hence, almost surely

$$ \label{eq:slln-limits}
\frac{\mu}{a} \leq \liminf_{n \to \infty}\frac{T_n}{n}
\leq \limsup_{n \to \infty}\frac{T_n}{n} \leq a\mu \; .
$$

Intersect these events for $a = 1 + 1/j$ with $j = 1,2,\ldots$. This countable intersection still has probability one. Letting $j \to \infty$ forces both limits to equal $\mu$. Equation $\eqref{eq:slln-finite}$ transfers the limit to $\bar{X}$.

For general $X_i$, the sequences $X_i^+ = \max(X_i, 0)$ and $X_i^- = \max(-X_i, 0)$ each retain pairwise independence and identical distributions. Both have finite means, because $X_i^+ + X_i^- = \lvert X_i\rvert$. On the intersection of their two probability-one events, subtracting the limits gives $\bar{X} \to \mathrm{E}(X_1^+)-\mathrm{E}(X_1^-) = \mu$.