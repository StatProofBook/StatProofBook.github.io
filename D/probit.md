---
layout: definition
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-12 02:00:00

title: "Probit model"
chapter: "Statistical Models"
section: "Categorical data"
topic: "Probit model"
definition: "Definition"

sources:
  - authors: "StataCorp"
    year: 2025
    title: "probit -- Probit regression"
    in: "Stata Base Reference Manual, Methods and formulas"
    url: "https://www.stata.com/manuals/rprobit.pdf"

def_id: "D256"
shortcut: "probit"
username: "916daigo"
---


**Definition:** A binary probit regression model has response variables $Y_i \in \{0,1\}$ and predictor vectors $x_i \in \mathbb{R}^p$ for $i = 1,\ldots,n$. The design matrix $X \in \mathbb{R}^{n\times p}$ has rows $x_i^\mathrm{T}$ for $i = 1,\ldots,n$. Conditional on $X$, the responses are [independent](/D/ind) and have [Bernoulli distributions](/D/bern) given by

$$ \label{eq:probit-model}
Y_i \vert X \sim \mathrm{Bern}\left( \Phi(x_i^\mathrm{T} \beta) \right),
\quad i = 1,\ldots,n \; ,
$$

where $\beta \in \mathbb{R}^p$ is the vector of [regression coefficients](/D/mlr) and $\Phi$ is the [cumulative distribution function](/D/cdf) of the [standard normal distribution](/D/snorm). The [observed value](/D/data) of $Y_i$ is denoted by $y_i$.
