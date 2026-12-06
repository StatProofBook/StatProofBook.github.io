---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-06 19:06:00

title: "Univariate time series"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
definition: "Univariate time series"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Expectations, Stationarity, and Ergodicity"
    in: "Time Series Analysis"
    pages: "section 3.1, pp. 43-44"

def_id: "D259"
shortcut: "ts"
username: "kjpetrykowski"
---


**Definition:** A univariate time series is a sequence of real-valued [random variables](/D/rvar) indexed by time and defined on the same probability space. For equally spaced observations, the time index $t$ takes integer values:

$$ \label{eq:ts}
\ldots, Y_{t-1}, Y_t, Y_{t+1}, \ldots \; , \quad t \in \mathbb{Z} \; .
$$

Here, $Y_t$ denotes the random variable at time $t$ and $y_t$ its [observed value](/D/data). The series may also start at a fixed time such as $t=0$. The lag $j$ is the time difference between $t$ and $t-j$. For $j>0$, $Y\_{t-j}$ and $Y\_{t+j}$, when defined, refer to an earlier and a later time, respectively.
