---
layout: proof
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-08 20:38:00

title: "Autocovariance of a moving average process"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
theorem: "Autocovariance of an MA(q) process"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Moving Average Processes"
    in: "Time Series Analysis"
    pages: "section 3.3, pp. 50-51"

proof_id: "P626"
shortcut: "ma-acov"
username: "kjpetrykowski"
---


**Theorem:** Let $q$ be a positive integer and let $Y_t$ be a [moving average process](/D/ma) of order $q$,

$$ \label{eq:ma}
Y_t = \mu + \sum_{i=0}^q \theta_i \varepsilon_{t-i} \; , \quad \theta_0=1 \; ,
$$

where $\mu$ and the coefficients $\theta_i$ are constants and $\varepsilon_t$ is [white noise](/D/wn) with variance $\sigma^2$. For any integer lag $j$ occurring in the series, let $h=\lvert j\rvert$. Then, $Y_t$ is [covariance-stationary](/D/ts-stat) and its [autocovariance](/D/acov) at lag $j$ is

$$ \label{eq:ma-acov}
\gamma_j =
\begin{cases}
\displaystyle \sigma^2 \sum_{k=0}^{q-h} \theta_{k+h}\theta_k
      & 0 \leq h \leq q \\
0     & h>q \; .
\end{cases}
$$


**Proof:** Consider first two times $t$ and $t-h$ in the series, with $h\geq 0$. Since $Y_t$ and $Y\_{t-h}$ both have [mean $\mu$](/P/ma-mean), subtracting their mean in \eqref{eq:ma} gives

$$ \label{eq:ma-acov-center}
\begin{split}
Y_t-\mu &= \sum_{i=0}^q \theta_i\varepsilon_{t-i} \; , \\
Y_{t-h}-\mu &= \sum_{k=0}^q \theta_k\varepsilon_{t-h-k} \; .
\end{split}
$$

Write $\gamma\_{h,t}$ for the [covariance](/D/cov) of $Y_t$ and $Y\_{t-h}$. Each term indexed by $i$ in the first sum is multiplied by every term indexed by $k$ in the second. By [linearity of the expected value](/P/mean-lin), we obtain

$$ \label{eq:ma-acov-expand}
\begin{split}
\gamma_{h,t} &= \mathrm{E}[(Y_t-\mu)(Y_{t-h}-\mu)] \\
&= \sum_{i=0}^q \sum_{k=0}^q \theta_i \theta_k
\mathrm{E}(\varepsilon_{t-i}\varepsilon_{t-h-k}) \; .
\end{split}
$$

For white noise, the expected product is zero unless the two time indices agree. They agree precisely when

$$ \label{eq:ma-acov-match}
t-i=t-h-k \Leftrightarrow i=h+k \; .
$$

The summation indices $i$ and $k$ both range from $0$ to $q$. Substituting $i=h+k$ into $i\leq q$ gives $k\leq q-h$. Thus, the matching pairs satisfy

$$ \label{eq:ma-acov-range}
i = h+k \; , \quad 0 \leq k \leq q-h \; .
$$

If $h>q$, the upper bound $q-h$ is negative, so there are no matching pairs and the covariance is zero. If $h\leq q$, each matching product is $\varepsilon\_{t-h-k}^2$, with expectation $\sigma^2$. Substituting \eqref{eq:ma-acov-range} into \eqref{eq:ma-acov-expand} gives

$$ \label{eq:ma-acov-sum}
\begin{split}
\gamma_{h,t}
&= \sum_{k=0}^{q-h} \theta_{h+k}\theta_k
   \mathrm{E}(\varepsilon_{t-h-k}^2) \\
&= \sigma^2 \sum_{k=0}^{q-h} \theta_{h+k}\theta_k \; .
\end{split}
$$

For a negative lag $-h$, [symmetry of the covariance](/P/cov-symm) gives

$$ \label{eq:ma-acov-negative}
\begin{split}
\gamma_{-h,t} &= \mathrm{Cov}(Y_t,Y_{t+h}) \\
              &= \mathrm{Cov}(Y_{t+h},Y_t) = \gamma_{h,t+h} \; .
\end{split}
$$

Since $t=(t+h)-h$, this is the autocovariance at lag $h$ and time $t+h$. Its value is independent of time by the calculation above. Thus, the autocovariance is given by \eqref{eq:ma-acov}. Since the mean is constant and the [variance is finite](/P/ma-var), the process is covariance-stationary.
