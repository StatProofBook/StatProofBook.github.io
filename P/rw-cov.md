---
layout: proof
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-17 19:34:00

title: "Covariance of a random walk without drift"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
theorem: "Covariance of a random walk"

sources:
  - authors: "Enders, Walter"
    year: 2015
    title: "The Random Walk Model"
    in: "Applied Econometric Time Series"
    pages: "Fourth edition, section 4.1, pp. 184-185"
  - authors: "Hamilton, James D."
    year: 1994
    title: "The Functional Central Limit Theorem"
    in: "Time Series Analysis"
    pages: "section 17.3, p. 483"

proof_id: "P632"
shortcut: "rw-cov"
username: "kjpetrykowski"
---


**Theorem:** Let $Y_t$ be a [random walk without drift](/D/rw) starting at a fixed value $Y_0=y_0$:

$$ \label{eq:rw}
Y_t = Y_{t-1}+\varepsilon_t \; , \quad t=1,2,\ldots \; .
$$

Suppose the increments $\varepsilon_t$ are [independent and identically distributed](/D/iid) with mean zero and finite variance $\sigma^2>0$. Then, for any non-negative integers $s$ and $t$, the [covariance](/D/cov) is

$$ \label{eq:rw-cov}
\mathrm{Cov}(Y_s,Y_t) = \sigma^2 \min(s,t) \; .
$$


**Proof:** In the sum of the first $t$ differences, each intermediate value appears once with a plus sign and once with a minus sign. Thus,

$$ \label{eq:rw-sum}
\begin{split}
Y_t-y_0 &= \sum_{i=1}^{t}(Y_i-Y_{i-1}) \\
        &= \sum_{i=1}^{t}\varepsilon_i \; .
\end{split}
$$

The sum is zero for $t=0$. Since each increment has mean zero, [linearity of the expected value](/P/mean-lin) gives

$$ \label{eq:rw-mean}
\mathrm{E}(Y_t) = y_0+\sum_{i=1}^{t}\mathrm{E}(\varepsilon_i) = y_0 \; .
$$

By the [definition of covariance](/D/cov), we can now substitute \eqref{eq:rw-sum} at times $s$ and $t$. Multiplying the two sums and taking expectations gives

$$ \label{eq:rw-expand}
\begin{split}
&\mathrm{Cov}(Y_s,Y_t) \\
&\quad = \mathrm{E}[(Y_s-y_0)(Y_t-y_0)] \\
&\quad = \mathrm{E}\left[\left(\sum_{i=1}^s \varepsilon_i\right)
                \left(\sum_{k=1}^t \varepsilon_k\right)\right] \\
&\quad = \sum_{i=1}^s\sum_{k=1}^t
   \mathrm{E}(\varepsilon_i\varepsilon_k) \; .
\end{split}
$$

For $i \ne k$, independence implies [zero covariance](/P/cov-ind). Since both means are zero, the [expected product equals the covariance](/P/cov-mean). For $i=k$, the product is the square of a single increment. Hence,

$$ \label{eq:rw-products}
\mathrm{E}(\varepsilon_i\varepsilon_k) =
\begin{cases}
\sigma^2 & \text{if } i=k \\
0 & \text{if } i\ne k \; .
\end{cases}
$$

In \eqref{eq:rw-expand}, the index $i$ runs up to $s$ and $k$ runs up to $t$. Thus, $i=k$ is possible only for the first $m=\min(s,t)$ increments. Each contributes $\sigma^2$, so

$$ \label{eq:rw-result}
\begin{split}
\mathrm{Cov}(Y_s,Y_t) &= \sum_{i=1}^{m}\sigma^2 = m\sigma^2 \\
                       &= \sigma^2\min(s,t) \; .
\end{split}
$$

Setting $s=t$ gives the [variance](/P/cov-var) $\mathrm{Var}(Y_t)=t\sigma^2$. Since this depends on $t$, the random walk is not [covariance-stationary](/D/ts-stat).
