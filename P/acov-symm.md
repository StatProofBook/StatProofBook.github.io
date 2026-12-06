---
layout: proof
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-06 20:45:00

title: "Symmetry of the autocovariance of a covariance-stationary time series"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
theorem: "Symmetry of the autocovariance"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Expectations, Stationarity, and Ergodicity"
    in: "Time Series Analysis"
    pages: "section 3.1, p. 46"

proof_id: "P623"
shortcut: "acov-symm"
username: "kjpetrykowski"
---


**Theorem:** Let $Y_t$ be a [covariance-stationary time series](/D/ts-stat). For any two times $t$ and $t-j$ in the series, let $\gamma_j = \mathrm{Cov}(Y_t,Y\_{t-j})$ denote the [autocovariance](/D/acov) at lag $j$. Then, for every lag $j$ occurring in the series,

$$ \label{eq:acov-symm}
\gamma_{-j} = \gamma_j \; .
$$


**Proof:** Choose $t$ so that both $t$ and $t+j$ are in the series. At lag $-j$, the second variable is $Y\_{t-(-j)} = Y\_{t+j}$. By [symmetry of the covariance](/P/cov-symm), we have

$$ \label{eq:acov-reverse}
\begin{split}
\gamma_{-j} &= \mathrm{Cov}(Y_t,Y_{t+j}) \\
            &= \mathrm{Cov}(Y_{t+j},Y_t) \; .
\end{split}
$$

Put $s=t+j$. Then, $t=s-j$ and

$$ \label{eq:acov-shift}
\begin{split}
\mathrm{Cov}(Y_{t+j},Y_t) &= \mathrm{Cov}(Y_s,Y_{s-j}) \\
                          &= \gamma_j \; .
\end{split}
$$

The last equality follows from covariance stationarity, since the covariance depends only on the lag $j$. This proves \eqref{eq:acov-symm}.
