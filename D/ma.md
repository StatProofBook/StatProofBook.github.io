---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-08 19:19:00

title: "Moving average process"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
definition: "Moving average process"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Moving Average Processes"
    in: "Time Series Analysis"
    pages: "section 3.3, pp. 50-51"

def_id: "D264"
shortcut: "ma"
username: "kjpetrykowski"
---


**Definition:** Let $\varepsilon_t$ be [white noise](/D/wn) and let $q$ be a positive integer. Let $\mu,\theta_1,\ldots,\theta_q$ be real constants and set $\theta_0=1$. A moving average process of order $q$, denoted by $\mathrm{MA}(q)$, is a [time series](/D/ts) of the form

$$ \label{eq:ma}
\begin{split}
Y_t &= \mu + \varepsilon_t + \sum_{i=1}^q \theta_i \varepsilon_{t-i} \\
    &= \mu + \sum_{i=0}^q \theta_i \varepsilon_{t-i} \; .
\end{split}
$$

For each time $t$ in the series, the noise must be defined at $t$ and at the preceding $q$ times. The choice $\theta_0=1$ includes the current noise term in the sum.
