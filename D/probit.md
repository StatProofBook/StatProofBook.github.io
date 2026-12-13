---
layout: definition
mathjax: true
author: "Codex (AI agent)"
date: 2026-12-12 02:00:00
title: "Binary probit regression"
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

**Definition:** A binary probit regression model has response variables $Y_i\in\{0,1\}$ and predictor vectors $x_i\in\mathbb{R}^p$ for $i=1,\ldots,n$. The design matrix $X\in\mathbb{R}^{n\times p}$ has rows $x_i^\top$. Conditional on $X$, the responses are independent and have [Bernoulli distributions](/D/bern) given by

$$ \label{eq:probit-model}
Y_i\mid X\sim\mathrm{Bern}\bigl(\Phi(x_i^\top\beta)\bigr),
\qquad i=1,\ldots,n,
$$

where $\beta\in\mathbb{R}^p$ is the vector of regression coefficients and $\Phi$ is the CDF of the [standard normal distribution](/D/snorm). The observed value of $Y_i$ is denoted by $y_i$.
