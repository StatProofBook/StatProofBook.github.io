---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-12 19:20:00

title: "First-order autoregressive process"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
definition: "First-order autoregressive process"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Autoregressive Processes"
    in: "Time Series Analysis"
    pages: "section 3.4, p. 53"

def_id: "D265"
shortcut: "ar1"
username: "kjpetrykowski"
---


**Definition:** Let $\varepsilon_t$ be [white noise](/D/wn) and let $c$ and $\phi$ be real constants. A first-order autoregressive process, denoted by $\mathrm{AR}(1)$, is a [time series](/D/ts) of the form

$$ \label{eq:ar1}
Y_t = c + \phi Y_{t-1} + \varepsilon_t \; .
$$

Here, $c$ is the intercept and $\phi$ is the coefficient of the preceding value $Y\_{t-1}$.
