---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-08 18:58:00

title: "White noise"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
definition: "White noise"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "White Noise"
    in: "Time Series Analysis"
    pages: "section 3.2, pp. 47-48"
  - authors: "Enders, Walter"
    year: 2015
    title: "Stochastic Difference Equation Models"
    in: "Applied Econometric Time Series"
    pages: "Fourth edition, section 2.1, p. 49"

def_id: "D263"
shortcut: "wn"
username: "kjpetrykowski"
---


**Definition:** A [time series](/D/ts) $\varepsilon_t$ is called white noise, if it has [mean](/D/mean) zero, constant finite [variance](/D/var) $\sigma^2>0$ and [covariance](/D/cov) zero at distinct times:

$$ \label{eq:wn}
\begin{split}
\mathrm{E}(\varepsilon_t) &= 0 \; , \\
\mathrm{E}(\varepsilon_t\varepsilon_s) &=
\begin{cases}
\sigma^2 & \text{if } t=s \\
0 & \text{if } t\ne s \; .
\end{cases}
\end{split}
$$

Since both means are zero, the [expected product equals the covariance](/P/cov-mean). Independence is a stronger condition than zero covariance. If the variables are also [independent](/D/ind) and [normally distributed](/D/norm), the series is called Gaussian white noise.
