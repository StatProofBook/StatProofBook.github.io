---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-11-29 20:30:00

title: "Point-wise confidence interval for the regression line in simple linear regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Simple linear regression"
theorem: "Confidence interval for mean response"

sources:
  - authors: "Pennsylvania State University, Department of Statistics"
    year: "2026"
    title: "SLR Estimation & Prediction"
    in: "STAT 501: Regression Methods"
    pages: "Section 3.2, Confidence Interval for the Mean Response"
    url: "https://online.stat.psu.edu/stat501/Lesson03"

proof_id: "P584"
shortcut: "slr-meanci"
username: "yuyu-yu-yu"
---


**Theorem:** In a [simple linear regression](/D/slr), suppose $y_i=\beta_0+\beta_1 x_i+\varepsilon_i$ for $i=1,\dots,n$ with $n>2$, fixed predictor values $x_i$ and independent errors $\varepsilon_i \sim \mathcal{N}(0,\sigma^2)$ with $\sigma>0$.

Write $s_x^2=\sum_i(x_i-\bar{x})^2>0$ and let $\hat{m}(x)=\hat{\beta}_0+\hat{\beta}_1 x$ be the [least-squares](/P/slr-ols) [regression line](/D/regline) and [estimate the error variance](/P/resvar-unbp) by

$$ \label{eq:slr-mean-sig}
\hat{\sigma}^2=\frac{1}{n-2}\sum_{i=1}^n\bigl(y_i-\hat{m}(x_i)\bigr)^2 \; .
$$

For a prespecified $x_0$ and $0<\alpha<1$, the following interval has coverage $1-\alpha$ for the mean response $m(x_0)=\beta_0+\beta_1 x_0$:

$$ \label{eq:slr-mean-ci}
\hat{m}(x_0) \pm t_{n-2,\,1-\alpha/2}\,\hat{\sigma} \sqrt{\frac{1}{n}+\frac{(x_0-\bar{x})^2}{s_x^2}} \; .
$$

Here $t_{\nu,p}$ denotes the $p$-[quantile](/D/qf) of the [t-distribution](/D/t) with $\nu$ [degrees of freedom](/D/dof).


**Proof:** Center the predictor values, writing $d_i=x_i-\bar{x}$. The [least-squares formulas](/P/slr-ols) give

$$ \label{eq:slr-mean-pred}
\begin{split}
   \hat{m}(x_0)
&= \hat{\beta}_0 + \hat{\beta}_1 x_0 \\
&= \bar{y} - \hat{\beta}_1 \bar{x} + \hat{\beta}_1 x_0 \\
&= \bar{y} + (x_0-\bar{x}) \hat{\beta}_1 \; .
\end{split}
$$

Since $\sum_i d_i=0$ and $\sum_i d_i x_i=\sum_i d_i(d_i+\bar{x})=s_x^2$, the slope is

$$ \label{eq:slr-mean-slope}
\begin{split}
\hat{\beta}_1
&=\frac{1}{s_x^2}\sum_{i=1}^n d_i y_i \\
&=\frac{1}{s_x^2}\sum_{i=1}^n d_i(\beta_0+\beta_1 x_i+\varepsilon_i) \\
&=\beta_1+\frac{1}{s_x^2}\sum_{i=1}^n d_i\varepsilon_i \; .
\end{split}
$$

Substituting this expression and $\bar{y}=\beta_0+\beta_1\bar{x}+\frac{1}{n}\sum_{i=1}^n\varepsilon_i$ gives

$$ \label{eq:slr-mean-error}
\begin{split}
\hat{m}(x_0)-m(x_0)
&=(\bar{y}-\beta_0-\beta_1\bar{x})+(x_0-\bar{x})(\hat{\beta}_1-\beta_1) \\
&=\frac{1}{n}\sum_{i=1}^n\varepsilon_i
+\frac{x_0-\bar{x}}{s_x^2}\sum_{i=1}^n d_i\varepsilon_i \; .
\end{split}
$$

Choose an orthonormal basis of $\mathbb R^n$ whose first two vectors are $u_1=(1,\dots,1)^\mathrm{T}/\sqrt n$ and $u_2=(d_1,\dots,d_n)^\mathrm{T}/\sqrt{s_x^2}$. These vectors are orthogonal, since $\sum_i d_i=0$. In this basis, the coordinates $Z_j=u_j^\mathrm{T}\varepsilon/\sigma$ are [independent](/P/mvn-ind) [standard normals](/D/snorm): The orthogonal change of basis preserves the [identity covariance](/P/mvn-ltt) of the [jointly normal vector](/D/mvn) $\varepsilon/\sigma$. Thus, \eqref{eq:slr-mean-error} becomes

$$ \label{eq:slr-mean-normal}
\begin{split}
   \frac{\hat{m}(x_0)-m(x_0)}{\sigma}
&= \frac{Z_1}{\sqrt n}+\frac{x_0-\bar{x}}{\sqrt{s_x^2}}Z_2 \sim \mathcal{N}(0,h_0) \\
   \text{with} \quad h_0
&= \frac1n+\frac{(x_0-\bar{x})^2}{s_x^2} \; .
\end{split}
$$

The vectors of fitted values form the span of $u_1,u_2$. Least squares projects the data vector onto that span. The true mean vector also lies in the span, so subtracting the fit leaves just the components of the error orthogonal to $u_1,u_2$. [Taking their squared length gives](/P/mlr-rssdist)

$$ \label{eq:slr-mean-rss}
Q=\frac{(n-2)\hat{\sigma}^2}{\sigma^2}
=\sum_{j=3}^n Z_j^2\sim\chi^2(n-2) \; .
$$

Set $Z=(\hat{m}(x_0)-m(x_0))/(\sigma\sqrt{h_0})$. By \eqref{eq:slr-mean-normal}, $Z$ is standard normal and depends only on $Z_1,Z_2$. By \eqref{eq:slr-mean-rss}, $Q$ depends only on $Z_3,\ldots,Z_n$. Thus, $Z$ and $Q$ are independent. Using the [normal and chi-squared representation of the t-distribution](/D/t) gives

$$ \label{eq:slr-mean-pivot}
\begin{split}
T&=\frac{Z}{\sqrt{Q/(n-2)}} \\
 &=\frac{\hat{m}(x_0)-m(x_0)}{\sigma\sqrt{h_0}}\frac{\sigma}{\hat{\sigma}} \\
 &=\frac{\hat{m}(x_0)-m(x_0)}{\hat{\sigma}\sqrt{h_0}}\sim t(n-2) \; .
\end{split}
$$

Write $c=t_{n-2,1-\alpha/2}$. The event $-c\leq T\leq c$ has probability $1-\alpha$ by symmetry of the [t-distribution](/D/t). Since $\hat{\sigma}\sqrt{h_0}>0$ [almost surely](/D/almost-sure), this event is equivalent to

$$ \label{eq:slr-mean-cover}
\hat{m}(x_0)-c\hat{\sigma}\sqrt{h_0}\leq m(x_0)\leq\hat{m}(x_0)+c\hat{\sigma}\sqrt{h_0}
$$

which proves \eqref{eq:slr-mean-ci}.