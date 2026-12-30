---
layout: proof
mathjax: true

author: "fangluyang7-debug"
affiliation: ""
e_mail: ""
date: 2026-12-14 23:44:00

title: "Variance inflation factor for a slope in multiple linear regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Multiple linear regression"
theorem: "Variance inflation factor"

sources:
  - authors: "Pennsylvania State University, Department of Statistics"
    year: 2026
    title: "Multicollinearity & Other Regression Pitfalls"
    in: "STAT 501: Regression Methods, Lesson 12"
    url: "https://online.stat.psu.edu/stat501/Lesson12"

proof_id: "P590"
shortcut: "mlr-vif"
username: "fangluyang7-debug"
---


**Theorem:** In the [multiple linear regression](/D/mlr)

$$ \label{eq:vif-model}
y=W\gamma+x\beta+\varepsilon, \qquad
\mathrm{E}(\varepsilon)=0,\quad
\mathrm{Cov}(\varepsilon)=\sigma^2 I_n,\quad \sigma^2>0,
$$

let $[W,x]$ be fixed and have full column rank. Assume that $W$ contains an intercept. Write $S_{xx}=\sum_{i=1}^n(x_i-\bar x)^2$ and let $R_x^2$ be the [coefficient of determination](/D/rsq) in the auxiliary regression of $x$ on $W$. Then the [ordinary least squares](/P/mlr-ols) estimate of $\beta$ has variance

$$ \label{eq:vif-result}
\mathrm{Var}(\hat\beta)=\frac{\sigma^2}{S_{xx}}\cdot\frac{1}{1-R_x^2}.
$$

Thus, relative to a design with the same $S_{xx}$ and noise variance but with the centered predictor orthogonal to $W$, the variance is multiplied by the variance inflation factor $1/(1-R_x^2)$.


**Proof:** Let $u$ be the part of $x$ left after fitting $W$:

$$ \label{eq:vif-residual}
a=(W^\mathrm{T}W)^{-1}W^\mathrm{T}x,\qquad u=x-Wa.
$$

The normal equations give $W^\mathrm{T}u=0$. Consequently $u^\mathrm{T}x=u^\mathrm{T}(Wa+u)=u^\mathrm{T}u$. This quantity is strictly positive, since $x$ is outside the column space of $W$.

The residual $y-W\hat\gamma-x\hat\beta$ is orthogonal to every column of $[W,x]$, hence also to their linear combination $u$. Multiplying by $u^\mathrm{T}$ and using \eqref{eq:vif-model} gives the scalar [partial regression identity](/P/mlr-fwl)

$$ \label{eq:vif-slope}
\hat\beta=\frac{u^\mathrm{T}y}{u^\mathrm{T}u}
=\beta+\frac{u^\mathrm{T}\varepsilon}{u^\mathrm{T}u}.
$$

Only the last numerator is random. Its variance is $u^\mathrm{T}(\sigma^2 I_n)u$, so

$$ \label{eq:vif-variance}
\mathrm{Var}(\hat\beta)
=\frac{\sigma^2 u^\mathrm{T}u}{(u^\mathrm{T}u)^2}
=\frac{\sigma^2}{u^\mathrm{T}u}.
$$

The intercept ensures that $x$ is nonconstant by full rank. It also makes the constant fit $\bar x\mathbf{1}$ available in the auxiliary regression. Least squares therefore gives $0<u^\mathrm{T}u\leq S_{xx}$. By definition,

$$ \label{eq:vif-rsq}
R_x^2=1-\frac{u^\mathrm{T}u}{S_{xx}}, \qquad 0\leq R_x^2<1.
$$

Substitution into \eqref{eq:vif-variance} proves \eqref{eq:vif-result}. If $x-\bar x\mathbf{1}$ is orthogonal to $W$, the constant fit already satisfies the auxiliary normal equations. In this case $u=x-\bar x\mathbf{1}$ and the variance reduces to $\sigma^2/S_{xx}$.
