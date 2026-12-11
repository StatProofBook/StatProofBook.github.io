---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
date: 2026-11-29 20:30:00

title: "Pointwise confidence interval for the regression line in simple linear regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Simple linear regression"
theorem: "Confidence interval for the mean response"

sources:
  - authors: "Pennsylvania State University, Department of Statistics"
    year: "n.d."
    title: "SLR Estimation & Prediction"
    in: "STAT 501: Regression Methods"
    pages: "Section 3.2, Confidence Interval for the Mean Response"
    url: "https://online.stat.psu.edu/stat501/Lesson03"

proof_id: "P573"
shortcut: "slr-mean-ci"
username: "yuyu-yu-yu"
---

**Theorem:** In a [simple linear regression](/D/slr), suppose $y_i=\beta_0+\beta_1 x_i+\varepsilon_i$ for $i=1,\dots,n$, with fixed predictors, $n>2$, and independent $\mathcal N(0,\sigma^2)$ errors, where $\sigma>0$. Write $S_{xx}=\sum_i(x_i-\bar x)^2>0$. Let $\hat m(x)=\hat\beta_0+\hat\beta_1x$ be the [least-squares line](/P/slr-ols) and let $s^2=\sum_i(y_i-\hat m(x_i))^2/(n-2)$.

For a prespecified $x_0$, the following interval has coverage $1-\alpha$ for the mean response $m(x_0)=\beta_0+\beta_1x_0$, where $0<\alpha<1$:

$$ \label{eq:slr-mean-ci}
\hat m(x_0) \ \pm\ t_{n-2,\,1-\alpha/2}\,s
\sqrt{\frac{1}{n}+\frac{(x_0-\bar x)^2}{S_{xx}}}.
$$

Here $t_{\nu,p}$ denotes the $p$-quantile of the [Student $t$ distribution](/D/t) with $\nu$ degrees of freedom.

**Proof:** Center the predictors, writing $d_i=x_i-\bar x$. The [least-squares formulas](/P/slr-ols) give $\hat m(x_0)=\bar y+(x_0-\bar x)\hat\beta_1$ and $\hat\beta_1=\sum_i d_i y_i/S_{xx}$. Substituting the model and using $\sum_i d_i=0$ and $\sum_i d_i x_i=S_{xx}$ gives

$$ \label{eq:slr-mean-error}
\hat m(x_0)-m(x_0)
=\frac{1}{n}\sum_i\varepsilon_i
+\frac{x_0-\bar x}{S_{xx}}\sum_i d_i\varepsilon_i.
$$

Choose an orthonormal basis of $\mathbb R^n$ whose first two vectors are $u_1=(1,\dots,1)^\mathrm{T}/\sqrt n$ and $u_2=(d_1,\dots,d_n)^\mathrm{T}/\sqrt{S_{xx}}$. These vectors are orthogonal since $\sum_i d_i=0$. In this basis the coordinates $Z_j=u_j^\mathrm{T}\varepsilon/\sigma$ are independent standard normals: the orthogonal change of basis preserves the identity covariance of the jointly normal vector $\varepsilon/\sigma$. Thus \eqref{eq:slr-mean-error} becomes

$$ \label{eq:slr-mean-normal}
\frac{\hat m(x_0)-m(x_0)}{\sigma}
=\frac{Z_1}{\sqrt n}+\frac{x_0-\bar x}{\sqrt{S_{xx}}}Z_2
\ \sim\ \mathcal N(0,h_0), \qquad
h_0=\frac1n+\frac{(x_0-\bar x)^2}{S_{xx}}.
$$

The vectors of fitted values form the span of $u_1,u_2$. Least squares projects the data vector onto that span. The true mean vector also lies in the span, so subtracting the fit leaves just the components of the error orthogonal to $u_1,u_2$. Taking their squared length gives

$$ \label{eq:slr-mean-rss}
\frac{(n-2)s^2}{\sigma^2}=\sum_{j=3}^n Z_j^2\sim\chi^2(n-2).
$$

The right-hand side uses coordinates independent of $Z_1,Z_2$. Dividing the standard normal from \eqref{eq:slr-mean-normal} by the square root of the independent chi-square variate from \eqref{eq:slr-mean-rss} divided by its degrees of freedom yields

$$ \label{eq:slr-mean-pivot}
\frac{\hat m(x_0)-m(x_0)}{s\sqrt{h_0}}\sim\mathrm t(n-2).
$$

By symmetry this pivot falls between $-t_{n-2,1-\alpha/2}$ and $t_{n-2,1-\alpha/2}$ with probability $1-\alpha$. Solving these inequalities for $m(x_0)$ gives \eqref{eq:slr-mean-ci}.
