---
layout: proof
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-11-30 05:36:40

title: "Maximum likelihood estimation for the probit model"
chapter: "Statistical Models"
section: "Categorical data"
topic: "Probit model"
theorem: "Maximum likelihood estimation"

sources:
  - authors: "Taboga, Marco"
    year: 2021
    title: "Probit classification model - Maximum likelihood"
    in: "StatLect"
    url: "https://www.statlect.com/fundamentals-of-statistics/probit-model-maximum-likelihood"
  - authors: "StataCorp"
    year: 2025
    title: "probit -- Probit regression"
    in: "Stata Base Reference Manual, Methods and formulas"
    url: "https://www.stata.com/manuals/rprobit.pdf"

proof_id: "P587"
shortcut: "probit-mle"
username: "916daigo"
---


**Theorem:** Consider a [binary probit regression model](/D/probit) with [observed responses](/D/data) $y_i$. Let $z_i = (2y_i - 1) x_i$ and $\lambda(t) = \phi(t)/\Phi(t)$, where $\phi$ and $\Phi$ are the [density](/D/pdf) and [cumulative distribution function](/D/cdf) of the [standard normal distribution](/D/snorm), respectively. Any finite [maximum likelihood estimate](/D/mle) satisfies

$$ \label{eq:probit-mle-score}
\sum_{i = 1}^{n} z_i \, \lambda(z_i^\mathrm{T} \hat{\beta}) = 0_{p \times 1} \; .
$$

If the design matrix $X$ has full column rank, any solution is the unique maximum. Under the same rank assumption, a finite maximum exists, if and only if, for every non-zero $d\in\mathbb{R}^p$, at least one $i$ has $z_i^\mathrm{T} d<0$.


**Proof:** [Conditional independence](/D/ind-cond) and the [Bernoulli probabilities](/P/bern-pmf) give the [likelihood function](/D/lf)

$$
L(\beta) = \prod_{i = 1}^{n} \Phi(x_i^\mathrm{T} \beta)^{y_i}
           [1-\Phi(x_i^\mathrm{T} \beta)]^{1-y_i} \; .
$$

For $y_i=1$ the factor is $\Phi(x_i^\mathrm{T} \beta)=\Phi(z_i^\mathrm{T} \beta)$. For $y_i=0$, the identity $1-\Phi(t)=\Phi(-t)$ gives the factor $\Phi(-x_i^\mathrm{T} \beta)=\Phi(z_i^\mathrm{T} \beta)$. Thus,

$$
\begin{split}
\ell(\beta)
 &= \ln\left[\prod_{i = 1}^{n} \Phi(z_i^\mathrm{T} \beta)\right]\\
 &= \sum_{i = 1}^{n} \ln \Phi(z_i^\mathrm{T} \beta),\\
\nabla\ell(\beta)
 &= \sum_{i = 1}^{n} \frac{\phi(z_i^\mathrm{T} \beta)}{\Phi(z_i^\mathrm{T} \beta)} z_i\\
 &= \sum_{i = 1}^{n} z_i \lambda(z_i^\mathrm{T} \beta) \; .
\end{split}
$$

The first derivative uses the chain rule and $\nabla(z_i^\mathrm{T} \beta)=z_i$. It vanishes at every finite maximum. By the quotient rule and $\phi'(t)=-t\phi(t)$,

$$
\begin{split}
\lambda'(t)
 &= \frac{\phi'(t)\Phi(t)-\phi(t)\Phi'(t)}{\Phi(t)^2}\\
 &= \frac{-t\phi(t)\Phi(t)-\phi(t)^2}{\Phi(t)^2}\\
 &= -\lambda(t)[t+\lambda(t)] \; .
\end{split}
$$

Using $\phi'(u) = -u \phi(u)$ and $\phi(u) \to 0$ as $u \to -\infty$, we have

$$
\begin{split}
t \Phi(t) + \phi(t)
 &= t \Phi(t) + [\phi(u)]_{-\infty}^{t} \\
 &= \int_{-\infty}^{t} t \phi(u) \, \mathrm{d}u - \int_{-\infty}^{t} u \phi(u) \, \mathrm{d}u \\
 &= \int_{-\infty}^{t} (t - u) \phi(u) \, \mathrm{d}u \\
 &> 0 \; .
\end{split}
$$

Dividing by $\Phi(t)>0$ gives $t+\lambda(t)>0$. Hence $w(t)=-\lambda'(t)>0$. Differentiating the score term by term yields

$$
\begin{split}
\nabla^2\ell(\beta)
 &= \sum_{i = 1}^{n} \lambda'(z_i^\mathrm{T} \beta)z_i z_i^\mathrm{T} \\
 &= -\sum_{i = 1}^{n} w(z_i^\mathrm{T} \beta)z_i z_i^\mathrm{T} \; ,\\
v^\mathrm{T} \nabla^2\ell(\beta)v
 &= -\sum_{i = 1}^{n} w(z_i^\mathrm{T} \beta)(z_i^\mathrm{T} v)^2 \; .
\end{split}
$$

For each non-zero $v$, full column rank ensures that $x_i^\mathrm{T} v\neq 0$ for some $i$. Multiplication by $2y_i-1 \in \left\lbrace -1,1 \left\lbrace$ preserves that non-zero product. The quadratic form is therefore strictly negative, proving strict concavity and the characterization of the unique maximum whenever it exists.

It remains to show when the log-likelihood attains its maximum. First suppose that some non-zero $d$ satisfies $z_i^\mathrm{T} d\geq 0$ for all $i$. At least one of these products is positive by full column rank. On the ray $\beta+t d$, every term $\ln \Phi(z_i^\mathrm{T} \beta+t z_i^\mathrm{T} d)$ is nondecreasing in $t$, and the term with positive product is strictly increasing. Thus, every finite candidate can be improved.

Conversely, assume every non-zero direction has a negative product with at least one $z_i$. Write $K=\{\beta:\ell(\beta)\geq\ell(0)\}$. If $K$ were unbounded, we could choose $\beta_k\in K$ with $\|\beta_k\|\to\infty$. The unit sphere is compact, so along a subsequence the directions $\beta_k/\|\beta_k\|$ converge to some unit vector $d$. Choose an index $i$ for which $z_i^\mathrm{T} d<0$ and set $c=-z_i^\mathrm{T} d/2>0$. For all sufficiently large $k$ in that subsequence,

$$
z_i^\mathrm{T} \beta_k\leq -c\|\beta_k\|\longrightarrow -\infty .
$$

The corresponding term $\ln \Phi(z_i^\mathrm{T} \beta_k)$ tends to $-\infty$. All other terms are nonpositive, so $\ell(\beta_k)$ eventually falls below $\ell(0)$, contradicting $\beta_k\in K$.

The set $K$ is therefore bounded. It contains $0$ and is closed by continuity of $\ell$. Hence $\ell$ attains a maximum on $K$. Its value is at least $\ell(0)$, and every point outside $K$ has smaller value. This gives a global maximum, unique by strict concavity.

For computation with a full-rank design, let $Z$ have rows $z_i^\mathrm{T}$, $r_i=\lambda(z_i^\mathrm{T} \beta)$, and $W=\mathrm{diag}\{w(z_i^\mathrm{T} \beta)\}$. Using the score and Hessian above, a Newton direction $\Delta$ solves

$$ \label{eq:probit-newton}
(Z^\mathrm{T} WZ) \Delta = Z^\mathrm{T} r \; .
$$

The next iterate is $\beta + \Delta$. For an intercept alone, let $\bar{y} = \frac{1}{n} \sum_{i = 1}^{n} y_i$. Using $\phi(-t)=\phi(t)$ and $\Phi(-t)=1-\Phi(t)$, the score is

$$
\begin{split}
\ell'(\beta)
 &= n\bar{y}\,\lambda(\beta)-n(1-\bar{y})\lambda(-\beta)\\
 &= n\phi(\beta)\left[\frac{\bar{y}}{\Phi(\beta)}-\frac{1-\bar{y}}{1-\Phi(\beta)}\right]\\
 &= n\phi(\beta)\frac{\bar{y}-\Phi(\beta)}{\Phi(\beta)[1-\Phi(\beta)]}.
\end{split}
$$

For $0 < \bar{y} < 1$, setting the score to zero gives $\Phi(\hat{\beta}) = \bar{y}$. When $\bar{y}$ is zero or one, the separation criterion above rules out a finite estimate.
