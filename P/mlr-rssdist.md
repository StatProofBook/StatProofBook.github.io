---
layout: proof
mathjax: true

author: "Joram Soch"
affiliation: "BCCN Berlin"
e_mail: "joram.soch@bccn-berlin.de"
date: 2022-12-13 07:08:00

title: "Distribution of residual sum of squares in multiple linear regression with weighted least squares"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Multiple linear regression"
theorem: "Distribution of residual sum of squares"

sources:
  - authors: "Koch, Karl-Rudolf"
    year: 2007
    title: "Estimation of the Variance Factor in Traditional Statistics"
    in: "Introduction to Bayesian Statistics"
    pages: "Springer, Berlin/Heidelberg, 2007, ch. 4.2.3, eq. 4.37"
    url: "https://www.springer.com/de/book/9783540727231"
    doi: "10.1007/978-3-540-72726-2"
  - authors: "Penny, William"
    year: 2006
    title: "Estimating error variance"
    in: "Mathematics for Brain Imaging"
    pages: "ch. 2.2, pp. 49-51, eqs. 2.4-2.8"
    url: "https://ueapsylabs.co.uk/sites/wpenny/mbi/mbi_course.pdf"
  - authors: "Wikipedia"
    year: 2022
    title: "Ordinary least squares"
    in: "Wikipedia, the free encyclopedia"
    pages: "retrieved on 2022-12-13"
    url: "https://en.wikipedia.org/wiki/Ordinary_least_squares#Estimation"
  - authors: "ocram"
    year: 2022
    title: "Why is RSS distributed chi square times n-p?"
    in: "StackExchange CrossValidated"
    pages: "retrieved on 2022-12-21"
    url: "https://stats.stackexchange.com/a/20230"

proof_id: "P390"
shortcut: "mlr-rssdist"
username: "JoramSoch"
---


**Theorem:** Assume a [linear regression model](/D/mlr) with correlated observations

$$ \label{eq:mlr}
y = X\beta + \varepsilon, \; \varepsilon \sim \mathcal{N}(0, \sigma^2 V)
$$

where $\sigma>0$, $V$ is a known symmetric positive-definite matrix, and the fixed $n\times p$ design matrix $X$ has full column rank. Let $\hat{\beta}$ be the [weighted least-squares estimate](/P/mlr-wls) with weight matrix $V^{-1}$, and let $r=y-X\hat{\beta}$ be the residual vector in the original coordinates. For $n>p$, the weighted residual sum of squares divided by $\sigma^2$ has a [chi-squared distribution](/D/chi2) with $n-p$ [degrees of freedom](/D/dof).

$$ \label{eq:mlr-rss-dist}
\frac{r^\mathrm{T} V^{-1}r}{\sigma^2} \sim \chi^2(n-p) \; .
$$

If $n=p$, the fit is exact and $r=0$.


**Proof:** Choose a square whitening matrix $W$, for example $V^{-1/2}$, satisfying

$$ \label{eq:W-def}
W V W^\mathrm{T} = I_n \; .
$$

Since $WVW^\mathrm{T}=I_n$ has full rank, $W$ is invertible. Solving for $V$ and inverting gives $V^{-1}=W^\mathrm{T}W$. Hence $r^\mathrm{T}V^{-1}r=\lVert Wr\rVert^2$, the [residual sum of squares](/D/rss) in whitened coordinates.

Left-multiplying the regression model in \eqref{eq:mlr} with $W$ gives

$$ \label{eq:mlr-W-s1}
Wy = WX\beta + W\varepsilon, \; W\varepsilon \sim \mathcal{N}(0, \sigma^2 W V W^\mathrm{T})
$$

which can be rewritten as

$$ \label{eq:mlr-W-s2}
\tilde{y} = \tilde{X}\beta + \tilde{\varepsilon}, \; \tilde{\varepsilon} \sim \mathcal{N}(0, \sigma^2 I_n)
$$

where $\tilde{y} = Wy$, $\tilde{X} = WX$ and $\tilde{\varepsilon} = W\varepsilon$. This [implies the distribution](/P/mvn-ltt)

$$ \label{eq:y-tilde-dist}
\tilde{y} \sim \mathcal{N}(\tilde{X} \beta, \sigma^2 I_n) \; .
$$

For a fixed real $n\times n$ matrix $A$, [Cochran's theorem for a normal quadratic form](/P/mvn-cochran) gives the noncentral chi-squared law

$$ \label{eq:mvn-cochran}
\begin{gathered}
x\sim\mathcal{N}(\mu,\sigma^2 I_n),\quad \sigma>0,\\
A^\mathrm{T}=A,\quad A^2=A,\quad k=\mathrm{rk}(A)>0
\end{gathered}
\quad\Rightarrow\quad
\frac{x^\mathrm{T} A x}{\sigma^2}\sim
\chi^2\!\left(k,\frac{\mu^\mathrm{T} A\mu}{\sigma^2}\right).
$$

Weighted least squares minimizes $\lVert W(y-Xb)\rVert^2$ over $b$, so it is ordinary least squares for $\tilde y$ and $\tilde X$. The [whitened residual vector](/P/mlr-mat) is

$$ \label{eq:rss-y-s1}
\begin{array}{rlcl}
Wr & = \tilde{y} - \tilde{X} \hat{\beta} & \quad \text{where} \quad & \hat{\beta} = (\tilde{X}^\mathrm{T} \tilde{X})^{-1} \tilde{X}^\mathrm{T} \tilde{y} \\
& = (I_n - \tilde{P}) \tilde{y} & \quad \text{where} \quad & \tilde{P} = \tilde{X} (\tilde{X}^\mathrm{T} \tilde{X})^{-1} \tilde{X}^\mathrm{T} \\
& = \tilde{R} \tilde{y} & \quad \text{where} \quad & \tilde{R} = I_n - \tilde{P} \; .
\end{array}
$$

The weighted residual sum of squares therefore has the quadratic-form representation

$$ \label{eq:rss-y-s2}
\frac{r^\mathrm{T} V^{-1}r}{\sigma^2} = \frac{\lVert Wr\rVert^2}{\sigma^2} = \tilde{y}^\mathrm{T} \tilde{R}^\mathrm{T} \tilde{R} \tilde{y} / \sigma^2
$$

Because the [residual-forming matrix](/D/rfmat) $\tilde{R}$ is [symmetric](/P/mlr-symm) and [idempotent](/P/mlr-idem), we have $\tilde{R}^\mathrm{T} = \tilde{R}$ and $\tilde{R}^2 = \tilde{R}$, such that:

$$ \label{eq:rss-y-s3}
\frac{r^\mathrm{T} V^{-1}r}{\sigma^2} = \tilde{y}^\mathrm{T} \tilde{R} \tilde{y} / \sigma^2 \; .
$$

Since $\tilde{R}$ is idempotent, its rank is equal to its trace, such that:

$$ \label{eq:R-rk-tr}
\mathrm{rk}(\tilde{R}) = \mathrm{tr}(\tilde{R}) \; .
$$

For a design of full column rank, $\tilde R$ projects onto the orthogonal complement of the $p$-dimensional column space of $\tilde X$. Thus $\mathrm{rk}(\tilde R)=n-p$ and $\tilde R\tilde X=0$. When $n>p$, applying \eqref{eq:mvn-cochran} with mean $\tilde X\beta$ gives

$$ \label{eq:rss-dist}
\frac{r^\mathrm{T} V^{-1}r}{\sigma^2}
\sim \chi^2\!\left(n-p,\frac{(\tilde X\beta)^\mathrm{T}\tilde R(\tilde X\beta)}{\sigma^2}\right)
= \chi^2(n-p,0).
$$

For $n=p$ the full-rank design gives $\tilde R=0$ and zero residuals. For $n>p$ the noncentrality is zero, so the law is central and

$$ \label{eq:rss-dist-qed}
\frac{r^\mathrm{T} V^{-1}r}{\sigma^2} \sim \chi^2(n-p) \; .
$$