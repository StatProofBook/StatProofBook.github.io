---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-06 19:34:00

title: "Autocovariance"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
definition: "Autocovariance"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Expectations, Stationarity, and Ergodicity"
    in: "Time Series Analysis"
    pages: "section 3.1, pp. 44-45"

def_id: "D260"
shortcut: "acov"
username: "kjpetrykowski"
---


**Definition:** Let $Y_t$ be a [time series](/D/ts) with finite [second moments](/D/mom-raw) and let $\mu_t = \mathrm{E}(Y_t)$ be its [mean](/D/mean) at time $t$. For any two times $t$ and $t-j$ in the series, the autocovariance at lag $j$ is the [covariance](/D/cov) of $Y_t$ and $Y\_{t-j}$:

$$ \label{eq:acov}
\begin{split}
\gamma_{j,t} &= \mathrm{Cov}(Y_t,Y_{t-j}) \\
             &= \mathrm{E}[(Y_t-\mu_t)(Y_{t-j}-\mu_{t-j})] \; .
\end{split}
$$

At lag zero, both variables are $Y_t$, so $\gamma\_{0,t}$ is the [variance of $Y_t$](/P/cov-var).
