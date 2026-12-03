---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
date: 2026-11-30 01:51:01

title: "Prediction interval for a new response in simple linear regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Simple linear regression"
theorem: "Prediction interval for a new response"

sources:
  - authors: "Penn State Department of Statistics"
    year: 2026
    title: "Prediction Interval for a New Response"
    in: "STAT 501, Regression Methods"
    pages: "Lesson 3.3, accessed 2026-11-30"
    url: "https://online.stat.psu.edu/stat501/Lesson03#prediction-interval-for-a-new-response"

proof_id: "P585"
shortcut: "slr-predint"
username: "apolmig"
---


**Theorem:** Consider the [simple linear regression model](/D/slr) $Y_i=\beta_0+\beta_1x_i+\varepsilon_i$ at fixed predictor values $x_1,\ldots,x_n$. Assume $n\geq3$, $S_{xx}=\sum_{i=1}^n(x_i-\bar x)^2>0$, and independent errors with distribution $\mathcal N(0,\sigma^2)$, $\sigma^2>0$. At a prespecified $x_0$, let $Y_0=\beta_0+\beta_1x_0+\varepsilon_0$ be a new response with an independent error from the same distribution.

Let $\hat y_0=\hat\beta_0+\hat\beta_1x_0$ be the [least-squares prediction](/P/slr-ols2), and let $s^2$ be the [residual sum of squares](/D/rss) divided by $n-2$. For $0<\alpha<1$, an interval with coverage $1-\alpha$ for $Y_0$ is

$$ \label{eq:slr-predint}
\hat y_0 \ \pm\ t_{n-2,\,1-\alpha/2}\,s
\sqrt{1+\frac{1}{n}+\frac{(x_0-\bar x)^2}{S_{xx}}},
$$

where $t_{\nu,p}$ is the $p$-quantile of [Student's $t$ distribution](/D/t) with $\nu$ degrees of freedom.

**Proof:** Put $z_i=x_i-\bar x$ and $z_0=x_0-\bar x$. The least-squares slope is $\sum_i z_iY_i/S_{xx}$ and the fitted line passes through $(\bar x,\bar Y)$. Thus $\hat y_0=\sum_i w_iY_i$, with

$$ \label{eq:slr-predint-weights}
w_i=\frac{1}{n}+\frac{z_0 z_i}{S_{xx}},
\qquad
h_0=\sum_i w_i^2=\frac{1}{n}+\frac{z_0^2}{S_{xx}}.
$$

The second equality follows by expanding the square and using $\sum_i z_i=0$ and $\sum_i z_i^2=S_{xx}$. These identities likewise give $\sum_i w_i=1$ and $\sum_i w_i x_i=x_0$. Consequently the model means cancel in the prediction error, leaving

$$ \label{eq:slr-predint-error}
Y_0-\hat y_0=\varepsilon_0-\sum_i w_i\varepsilon_i
\sim \mathcal N\!\left(0,\sigma^2(1+h_0)\right).
$$

The term $1$ comes from the variance of the independent new error $\varepsilon_0$.

Let $H$ be the orthogonal projection onto the span of the constant vector and $z=(z_1,\ldots,z_n)^\top$. These two vectors are nonzero and orthogonal, so $H$ has rank two. The model mean belongs to this span. Subtracting the fitted values therefore leaves the residual vector $e=(I_n-H)\varepsilon$, where $\varepsilon=(\varepsilon_1,\ldots,\varepsilon_n)^\top$. Since $I_n-H$ is symmetric and idempotent, [Cochran's theorem](/P/snorm-cochran) applied to $H$ and $I_n-H$ gives

$$ \label{eq:slr-predint-residual}
\frac{(n-2)s^2}{\sigma^2}
=\frac{e^\top e}{\sigma^2}
=\frac{\varepsilon^\top(I_n-H)\varepsilon}{\sigma^2}
\sim \chi^2(n-2).
$$

The weight vector $w$ belongs to the range of $H$ by \eqref{eq:slr-predint-weights}. Hence the cross-covariance of $e$ and $w^\top\varepsilon$ is $\sigma^2(I_n-H)w=0$. They are jointly Gaussian and thus independent. The fresh error is independent of the full training sample, so the numerator in \eqref{eq:slr-predint-error} is independent of $s^2$.

Dividing its standardized normal variable by the square root of the independent chi-squared variable in \eqref{eq:slr-predint-residual} divided by $n-2$ yields

$$ \label{eq:slr-predint-pivot}
\frac{Y_0-\hat y_0}{s\sqrt{1+h_0}}\sim t(n-2).
$$

The central $1-\alpha$ probability of this symmetric distribution lies between $-t_{n-2,\,1-\alpha/2}$ and $t_{n-2,\,1-\alpha/2}$. Solving these two inequalities for $Y_0$ gives \eqref{eq:slr-predint}.
