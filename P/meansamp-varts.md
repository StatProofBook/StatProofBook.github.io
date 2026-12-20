---
layout: proof
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-19 23:59:00

title: "Variance of the sample mean of a covariance-stationary time series"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
theorem: "Variance of the sample mean of a stationary time series"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Limit Theorems for Serially Dependent Observations"
    in: "Time Series Analysis"
    pages: "section 7.2, pp. 186-187"

proof_id: "P633"
shortcut: "meansamp-varts"
username: "kjpetrykowski"
---


**Theorem:** Let $Y_t$ be a [covariance-stationary time series](/D/ts-stat) with mean $\mu$ and [autocovariances](/D/acov) $\gamma_j=\mathrm{Cov}(Y_t,Y\_{t-j})$. For $n \geq 1$ consecutive observations, let the [sample mean](/D/mean-samp) be

$$ \label{eq:ts-mean}
\bar{Y}_n = \frac{1}{n}\sum_{t=1}^n Y_t \; .
$$

Then, its [variance](/D/var) is

$$ \label{eq:ts-varmean}
\mathrm{Var}(\bar{Y}_n) =
\frac{\gamma_0}{n}+\frac{2}{n^2}\sum_{j=1}^{n-1}(n-j)\gamma_j \; ,
$$

where the sum is zero for $n=1$.


**Proof:** Each $Y_t$ has mean $\mu$. By [linearity of the expected value](/P/mean-lin),

$$ \label{eq:ts-mean-exp}
\mathrm{E}(\bar{Y}_n) = \frac{1}{n}\sum_{t=1}^n \mathrm{E}(Y_t)
                      = \frac{n\mu}{n} = \mu \; .
$$

Subtracting $\mu$ from \eqref{eq:ts-mean} and multiplying by $n$ gives

$$ \label{eq:ts-centered}
n(\bar{Y}_n-\mu) = \sum_{t=1}^n (Y_t-\mu) \; .
$$

Let $V_n=\mathrm{Var}(\bar{Y}\_n)$. Squaring both sides of \eqref{eq:ts-centered}, taking expectations and using the [definition of the variance](/D/var), we obtain

$$ \label{eq:ts-varmean-expand}
\begin{split}
n^2 V_n
&= \mathrm{E}\left[\left(\sum_{t=1}^n (Y_t-\mu)\right)^2\right] \\
&= \sum_{t=1}^n\sum_{s=1}^n
   \mathrm{E}[(Y_t-\mu)(Y_s-\mu)] \\
&= \sum_{t=1}^n\sum_{s=1}^n \gamma_{t-s} \; .
\end{split}
$$

The last equality follows from the [definition of autocovariance](/D/acov), since the lag of the pair $(Y_t,Y_s)$ is $t-s$. The $n$ pairs with $t=s$ each contribute $\gamma_0$. For a fixed positive lag $j<n$, the indices with $t-s=j$ satisfy

$$ \label{eq:ts-lag-pairs}
t=s+j \; , \quad s=1,\ldots,n-j \; .
$$

There are $n-j$ such pairs. Reversing each pair gives another $n-j$ terms at lag $-j$. By [symmetry of the autocovariance](/P/acov-symm), $\gamma\_{-j}=\gamma_j$. Together, the two lags contribute

$$ \label{eq:ts-paired-lags}
\begin{split}
&(n-j)\gamma_j + (n-j)\gamma_{-j} \\
&\quad = (n-j)(\gamma_j+\gamma_j) \\
&\quad = 2(n-j)\gamma_j \; .
\end{split}
$$

Adding the contributions for $j=1,\ldots,n-1$ to the $n$ terms at lag zero in \eqref{eq:ts-varmean-expand} gives

$$ \label{eq:ts-varmean-result}
n^2 V_n = n\gamma_0 + 2\sum_{j=1}^{n-1}(n-j)\gamma_j \; .
$$

Dividing both sides by $n^2$ gives \eqref{eq:ts-varmean}.
