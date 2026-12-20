---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-06 19:59:00

title: "Covariance stationarity"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
definition: "Covariance stationarity"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Expectations, Stationarity, and Ergodicity"
    in: "Time Series Analysis"
    pages: "section 3.1, pp. 45-46"
  - authors: "Enders, Walter"
    year: 2015
    title: "Stationarity"
    in: "Applied Econometric Time Series"
    pages: "Fourth edition, section 2.3, p. 52"

def_id: "D261"
shortcut: "ts-stat"
username: "kjpetrykowski"
---


**Definition:** A [time series](/D/ts) $Y_t$ with finite [second moments](/D/mom-raw) is called covariance-stationary, or weakly stationary, if its [mean](/D/mean) is constant and its [autocovariance](/D/acov) depends only on the lag. Thus, for all pairs of times $t$ and $t-j$ in the series,

$$ \label{eq:ts-stat}
\begin{split}
\mathrm{E}(Y_t) &= \mu \; , \\
\mathrm{Cov}(Y_t,Y_{t-j}) &= \gamma_j \; .
\end{split}
$$

Since the autocovariance does not depend on $t$, we write $\gamma_j$ for $\gamma\_{j,t}$. In particular, the [variance](/D/var) $\gamma_0$ is the same at every time $t$.
