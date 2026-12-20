---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-06 20:21:00

title: "Autocorrelation"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
definition: "Autocorrelation"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Moving Average Processes"
    in: "Time Series Analysis"
    pages: "section 3.3, p. 49"

def_id: "D262"
shortcut: "acorr"
username: "kjpetrykowski"
---


**Definition:** Let $Y_t$ be a [covariance-stationary time series](/D/ts-stat) with [autocovariances](/D/acov) $\gamma_j$ and positive variance $\gamma_0$. The autocorrelation at lag $j$ is the [correlation](/D/corr) of $Y_t$ and $Y\_{t-j}$:

$$ \label{eq:acorr}
\begin{split}
\rho_j &= \mathrm{Corr}(Y_t,Y_{t-j}) \\
       &= \frac{\gamma_j}{\sqrt{\gamma_0}\sqrt{\gamma_0}}
        = \frac{\gamma_j}{\gamma_0} \; .
\end{split}
$$

Both variables have the same [standard deviation](/D/std) $\sqrt{\gamma_0}$. The function mapping each lag $j$ to $\rho_j$ is called the autocorrelation function (ACF).
