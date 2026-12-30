---
layout: proof
mathjax: true

author: "BI1XLN (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-12 00:10:42

title: "Leave-one-out residuals in ordinary least squares regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Multiple linear regression"
theorem: "Leave-one-out residuals"

sources:
  - authors: "Frees, Edward W."
    year: 2009
    title: "Variable Selection"
    in: "Regression Modeling with Actuarial and Financial Applications"
    pages: "ch. 5, sec. 5.6.3, eqs. (5.8)-(5.10)"
    url: "https://users.ssc.wisc.edu/~ewfrees/ActuarialRegression2009/C5VarSelect.html"

proof_id: "P618"
shortcut: "mlr-press"
username: "Leonhard-BI1XLN"
---


**Theorem:** Let $X \in \mathbb{R}^{n \times p}$ have full column rank, with row $i$ denoted by $x_i^\mathrm{T}$, and let $y \in \mathbb{R}^n$. Write $\hat\beta$ for the [ordinary least-squares estimate](/P/mlr-ols), $e_i = y_i - x_i^\mathrm{T}\hat\beta$ for the residual at observation $i$, and $h_{ii}$ for the $i$th diagonal entry of the [projection matrix](/D/pmat) $H = X(X^\mathrm{T}X)^{-1}X^\mathrm{T}$.

Let $X_{-i}$ and $y_{-i}$ denote the data after deleting observation $i$. If $X_{-i}$ has full column rank, let $\hat\beta_{-i}$ be the least-squares estimate for those data. The prediction error for the omitted observation is

$$ \label{eq:mlr-press-deleted}
d_i = y_i - x_i^\mathrm{T}\hat\beta_{-i} = \frac{e_i}{1-h_{ii}} .
$$

If every deletion retains full column rank, the predicted residual sum of squares (PRESS) can therefore be computed from one fit.

$$ \label{eq:mlr-press-sum}
\mathrm{PRESS} = \sum_{i=1}^{n} d_i^2
               = \sum_{i=1}^{n} \left(\frac{e_i}{1-h_{ii}}\right)^2 .
$$


**Proof:** Fix $i$ and let $u_i$ be the $i$th coordinate vector in $\mathbb{R}^n$. Replace $y_i$ by its leave-one-out prediction $x_i^\mathrm{T}\hat\beta_{-i}$, leaving all other responses as observed. The resulting vector is $y^* = y-u_i d_i$. For any coefficient vector $b$, its residual sum of squares is

$$ \label{eq:mlr-press-replace}
\|y^*-Xb\|_2^2 = \|y_{-i}-X_{-i}b\|_2^2
                 + \big(x_i^\mathrm{T}\hat\beta_{-i}-x_i^\mathrm{T}b\big)^2 .
$$

At $b=\hat\beta_{-i}$ the first term attains its minimum and the second term vanishes. Thus $\hat\beta_{-i}$ is also the least-squares coefficient vector for $y^{\ast}$ and $X$. The fitted values for that regression are $Hy^{\ast}$. Taking their $i$th component gives

$$ \label{eq:mlr-press-refit}
x_i^\mathrm{T}\hat\beta_{-i} = (Hy^*)_i
                             = x_i^\mathrm{T}\hat\beta-h_{ii}d_i .
$$

Subtracting from $y_i$ yields $(1-h_{ii})d_i=e_i$. To see that the factor on the left is positive, let $R=I_n-H$. This [residual-forming matrix](/D/rfmat) is [symmetric](/P/mlr-symm) and [idempotent](/P/mlr-idem), so

$$ \label{eq:mlr-press-rank}
1-h_{ii} = u_i^\mathrm{T} R u_i = \|R u_i\|_2^2 .
$$

If this were zero, then $u_i=Hu_i$ would lie in the column space of $X$. Some $a$ would satisfy $Xa=u_i$, hence $X_{-i}a=0$. Full column rank of $X_{-i}$ would force $a=0$, contradicting $Xa=u_i$. Dividing by $1-h_{ii}>0$ proves \eqref{eq:mlr-press-deleted}. Squaring and summing over all observations gives \eqref{eq:mlr-press-sum}.
