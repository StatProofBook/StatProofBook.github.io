---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-17 19:10:00

title: "Random walk without drift"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
definition: "Random walk without drift"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "The Functional Central Limit Theorem"
    in: "Time Series Analysis"
    pages: "section 17.3, p. 483"
  - authors: "Enders, Walter"
    year: 2015
    title: "The Random Walk Model"
    in: "Applied Econometric Time Series"
    pages: "Fourth edition, section 4.1, p. 184"

def_id: "D266"
shortcut: "rw"
username: "kjpetrykowski"
---


**Definition:** Let $Y_0=y_0$ be fixed and let $\varepsilon_1,\varepsilon_2,\ldots$ be [independent and identically distributed](/D/iid) random variables with [mean](/D/mean) zero and finite [variance](/D/var) $\sigma^2>0$. A random walk without drift is a [time series](/D/ts) of the form

$$ \label{eq:rw}
Y_t = Y_{t-1} + \varepsilon_t \; , \quad t=1,2,\ldots \; .
$$

The change from one observation to the next, $Y_t-Y\_{t-1}=\varepsilon_t$, is called an increment. The increments have mean zero, so there is no drift.
