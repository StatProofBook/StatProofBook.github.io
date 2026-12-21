---
layout: proof
mathjax: true

author: "apolmig with Codex (AI agent)"
affiliation: ""
e_m ail: ""
date: 2026-11-30 01:51:01

title: "Prediction interval for a new response in simple linear regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Simple linear regression"
theorem: "Prediction interval for a new response"

sources:
  - authors: "Penn State Department of Statistics"
    year: "????"
    title: "Prediction Interval for a New Response"
    in: "STAT 501, Regression Methods"
    pages: "Lesson 3.3, accessed 2026-11-30"
    url: "https://online.stat.psu.edu/stat501/Lesson03#prediction-interval-for-a-new-response"

proof_id: "P596"
shortcut: "slr-predint"
username: "apolmig"
---


**Theorem:** In [simple linear regression](/D/slr), let $y_i=\beta_0+\beta_1 x_i+\varepsilon_i$ for $i = 1,\ldots,n$, with $n \geq 3$, fixed predictors and independent errors $\varepsilon_i\sim\mathcal{N}(0,\sigma^2)$, $\sigma > 0$. At a prespecified $x_0$, let $y_0=\beta_0+\beta_1 x_0+\varepsilon_0$, with $\varepsilon_0$ independent of the training errors and having the same law.

Write $s_x^2=\sum_{i = 1}^{n}(x_i-\bar{x})^2 > 0$. Let $\hat{m}(x)=\hat{\beta}_0+\hat{\beta}_1 x$ denote the [least-squares](/P/slr-ols) [regression line](/D/regline) and [estimate the error variance](/P/resvar-unbp) by

$$ \label{eq:pred-sigma}
\hat{\sigma}^2=\frac{1}{n-2}\sum_{i = 1}^{n}(y_i-\hat{m}(x_i))^2 \; .
$$

For $0 < \alpha < 1$, a prediction interval with coverage $1-\alpha$ for $y_0$ is

$$ \label{eq:slr-predint}
\hat{m}(x_0) \pm t_{n-2,1-\alpha/2}\,\hat{\sigma}
\sqrt{1+\frac{1}{n}+\frac{(x_0-\bar{x})^2}{s_x^2}}
$$

where $t_{\nu,p}$ denotes the $p$-[quantile](/D/qf) of [t-distribution](/D/t) with $\nu$ [degrees of freedom](/D/dof).


**Proof:** As in the [confidence interval for the mean response](/P/slr-meanci), let $d_i=x_i-\bar{x}$, including $d_0=x_0-\bar{x}$. All sums below run over the training observations. Since $\sum_i d_i = 0$, the slope is $\hat{\beta}_1=\sum_i d_i(y_i-\bar{y})/s_x^2=\sum_i d_i y_i/s_x^2$. Thus,

$$ \label{eq:pred-weights}
\begin{split}
\hat{m}(x_0)&=\bar{y}-\hat{\beta}_1\bar{x}+\hat{\beta}_1 x_0\\
&=\frac{1}{n}\sum_i y_i+\frac{d_0}{s_x^2}\sum_i d_i y_i\\
&=\sum_i w_i y_i,\quad \text{with} \quad w_i = \frac{1}{n}+\frac{d_0 d_i}{s_x^2} \; .
\end{split}
$$

The weights reproduce both columns of the design. We also need their squared norm:

$$ \label{eq:pred-design}
\begin{split}
\sum_i w_i& = 1+\frac{d_0}{s_x^2}\sum_i d_i = 1,\\
\sum_i w_i x_i&=\bar{x}+\frac{d_0}{s_x^2}\sum_i d_i(d_i+\bar{x})
=\bar{x}+\frac{d_0}{s_x^2}s_x^2=x_0,\\
\sum_i w_i^2&=\frac{n}{n^2}+\frac{2d_0}{n s_x^2}\sum_i d_i+
\frac{d_0^2}{(s_x^2)^2}\sum_i d_i^2
=\frac{1}{n}+\frac{d_0^2}{s_x^2} \; .
\end{split}
$$

Write $E=y_0-\hat{m}(x_0)$. Substituting the model and using independence gives

$$ \label{eq:pred-error}
\begin{split}
E&=\beta_0(1-\sum_i w_i)+\beta_1(x_0-\sum_i w_i x_i)
+\varepsilon_0-\sum_i w_i\varepsilon_i\\
&=\varepsilon_0-\sum_i w_i\varepsilon_i,\\
\mathrm{E}(E)& = 0-\sum_i w_i\,0 = 0,\\
\mathrm{Var}(E)&=\mathrm{Var}(\varepsilon_0)+\sum_i w_i^2\mathrm{Var}(\varepsilon_i)\\
&=\sigma^2\left(1+\frac{1}{n}+\frac{d_0^2}{s_x^2}\right)=\sigma^2 c^2
\end{split}
$$

where $c > 0$. The extra $1$ in $c^2$ comes from the new observation's own error.

Let $d$, $w$, $y$ and $\varepsilon$ collect the corresponding training values as column vectors. The vectors $1_n$ and $d$ are nonzero and orthogonal, so the fitted and residual projections are

$$ \label{eq:pred-projection}
H = \frac{1_n1_n^\mathrm{T}}{n}+\frac{dd^\mathrm{T}}{s_x^2},
\quad R = I_n-H,\quad
\mathrm{rank}(H) = 2,\quad \mathrm{rank}(R) = n-2 \; .
$$

Both projections are symmetric and idempotent. Since $R1_n=Rd = 0$, the residual vector is $Ry=R\varepsilon$. The two projections sum to $I_n$ and their ranks sum to $n$. Thus, the [residual sum of squares result](/P/mlr-rssdist) with identity weights gives

$$ \label{eq:pred-chi}
V=\frac{(n-2)\hat{\sigma}^2}{\sigma^2}
=\frac{\varepsilon^\mathrm{T}R\varepsilon}{\sigma^2}\sim\chi^2_{n-2} \; .
$$

Since $w$ is a linear combination of $1_n$ and $d$,

$$ \label{eq:pred-cov}
\begin{split}
\mathrm{Cov}(R\varepsilon,E)
&=R\,\mathrm{Cov}(\varepsilon,\varepsilon_0)
-R\,\mathrm{Cov}(\varepsilon,\varepsilon)w\\
& = 0-\sigma^2 Rw = 0 \; .
\end{split}
$$

The pair $(R\varepsilon,E)$ is jointly Gaussian as a linear transformation of all the errors. Its zero cross-covariance gives independence. In particular $Z=E/(\sigma c)\sim\mathcal{N}(0,1)$ is independent of $V$, a function of $R\varepsilon$. Therefore, by the [normal and chi-squared representation of the t-distribution](/D/t), the pivot is

$$ \label{eq:pred-t}
T=\frac{Z}{\sqrt{V/(n-2)}}=\frac{y_0-\hat{m}(x_0)}{\hat{\sigma}c}\sim t_{n-2} \; .
$$

Let $t=t_{n-2,1-\alpha/2}$. Symmetry gives $\mathrm{Pr}(-t\leq T\leq t) = 1-\alpha$. Since $\hat{\sigma}c > 0$ almost surely,

$$ \label{eq:pred-interval}
\begin{split}
-t\leq T\leq t
&\iff -t\hat{\sigma}c\leq y_0-\hat{m}(x_0)\leq t\hat{\sigma}c\\
&\iff \hat{m}(x_0)-t\hat{\sigma}c\leq y_0\leq\hat{m}(x_0)+t\hat{\sigma}c \; .
\end{split}
$$

This gives the stated coverage over the training and new responses at the fixed predictor values.
