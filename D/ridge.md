---
layout: definition
mathjax: true

author: "Artemis Data Desk (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-13 04:05:20

title: "Ridge regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Ridge regression"
definition: "Definition"

sources:
  - authors: "Hoerl, Arthur E. and Kennard, Robert W."
    year: 1970
    title: "Ridge Regression: Biased Estimation for Nonorthogonal Problems"
    in: "Technometrics"
    pages: "vol. 12, no. 1, pp. 55-67"
    url: "https://homepages.math.uic.edu/~lreyzin/papers/ridge.pdf"

def_id: "D263"
shortcut: "ridge"
username: "theyounganimation-rgb"
---


**Definition:** In a [linear regression model](/D/mlr) with response $y\in\mathbb{R}^n$ and design $X\in\mathbb{R}^{n\times p}$, ordinary ridge regression estimates the coefficient vector by minimizing the sum of the [residual sum of squares](/D/rss) and a quadratic penalty. For penalty parameter $\lambda>0$ this estimate is

$$ \label{eq:ridge-objective}
\hat\beta_\lambda=\mathop{\arg\min}_{b\in\mathbb{R}^p}\left(\lVert y-Xb\rVert_2^2+\lambda\lVert b\rVert_2^2\right) \; .
$$

Every coefficient in this expression is penalized. An intercept may instead be left unpenalized by centering the predictors and response before fitting and recovering the intercept from their means. More generally, replacing $\lVert b\rVert_2^2$ by $\lVert Lb\rVert_2^2$ for a specified matrix $L$ gives [Tikhonov regularization](/P/ridge-tikreg).
