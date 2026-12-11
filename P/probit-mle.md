---
layout: proof
mathjax: true

author: "Codex (AI agent)"
date: 2026-11-30 05:36:40

title: "Maximum likelihood estimation for the binary probit model"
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

proof_id: "P574"
shortcut: "probit-mle"
username: "916daigo"
---

**Theorem:** Consider a [binary probit regression model](/D/probit) with observed responses $y_i$. Let $z_i=(2y_i-1)x_i$ and $\lambda(t)=\phi(t)/\Phi(t)$, where $\phi$ and $\Phi$ are the standard normal density and CDF. Any finite maximum likelihood estimate satisfies

$$ \label{eq:probit-mle-score}
\sum_{i=1}^n z_i\lambda(z_i^\top\widehat\beta)=0.
$$

If the design matrix $X$ has full column rank, any solution is the unique maximum. Under the same rank assumption, a finite maximum exists if and only if for every nonzero $d\in\mathbb{R}^p$ at least one $i$ has $z_i^\top d<0$.

**Proof:** Conditional independence and the Bernoulli probabilities give the likelihood

$$
L(\beta)=\prod_{i=1}^n \Phi(x_i^\top\beta)^{y_i}
          [1-\Phi(x_i^\top\beta)]^{1-y_i}.
$$

For $y_i=1$ the factor is $\Phi(x_i^\top\beta)=\Phi(z_i^\top\beta)$. For $y_i=0$, the identity $1-\Phi(t)=\Phi(-t)$ gives the factor $\Phi(-x_i^\top\beta)=\Phi(z_i^\top\beta)$. Thus

$$
\begin{split}
\ell(\beta)
 &= \log\left[\prod_{i=1}^n \Phi(z_i^\top\beta)\right]\\
 &= \sum_{i=1}^n \log\Phi(z_i^\top\beta),\\
\nabla\ell(\beta)
 &= \sum_{i=1}^n \frac{\phi(z_i^\top\beta)}{\Phi(z_i^\top\beta)}z_i\\
 &= \sum_{i=1}^n z_i\lambda(z_i^\top\beta).
\end{split}
$$

The first derivative uses the chain rule and $\nabla(z_i^\top\beta)=z_i$. It vanishes at every finite maximum. By the quotient rule and $\phi'(t)=-t\phi(t)$,

$$
\begin{split}
\lambda'(t)
 &= \frac{\phi'(t)\Phi(t)-\phi(t)\Phi'(t)}{\Phi(t)^2}\\
 &= \frac{-t\phi(t)\Phi(t)-\phi(t)^2}{\Phi(t)^2}\\
 &= -\lambda(t)[t+\lambda(t)].
\end{split}
$$

Since $\int_{-\infty}^t u\phi(u)\,\mathrm du=-\phi(t)$, we have

$$
t\Phi(t)+\phi(t)=\int_{-\infty}^t(t-u)\phi(u)\,\mathrm du>0.
$$

Dividing by $\Phi(t)>0$ gives $t+\lambda(t)>0$. Hence $w(t)=-\lambda'(t)>0$. Differentiating the score term by term yields

$$
\begin{split}
\nabla^2\ell(\beta)
 &= \sum_{i=1}^n \lambda'(z_i^\top\beta)z_i z_i^\top\\
 &= -\sum_{i=1}^n w(z_i^\top\beta)z_i z_i^\top,\\
v^\top\nabla^2\ell(\beta)v
 &= -\sum_{i=1}^n w(z_i^\top\beta)(z_i^\top v)^2.
\end{split}
$$

For each nonzero $v$, full column rank ensures that $x_i^\top v\ne 0$ for some $i$. Multiplication by $2y_i-1\in\{-1,1\}$ preserves that nonzero product. The quadratic form is therefore strictly negative, proving strict concavity and the characterization of the unique maximum whenever it exists.


It remains to show when the log-likelihood attains its maximum. First suppose that some nonzero $d$ satisfies $z_i^\top d\geq 0$ for all $i$. At least one of these products is positive by full column rank. On the ray $\beta+t d$, every term $\log\Phi(z_i^\top\beta+t z_i^\top d)$ is nondecreasing in $t$, and the term with positive product is strictly increasing. Thus every finite candidate can be improved.

Conversely, assume every nonzero direction has a negative product with at least one $z_i$. Write $K=\{\beta:\ell(\beta)\geq\ell(0)\}$. If $K$ were unbounded, we could choose $\beta_k\in K$ with $\|\beta_k\|\to\infty$. The unit sphere is compact, so along a subsequence the directions $\beta_k/\|\beta_k\|$ converge to some unit vector $d$. Choose an index $i$ for which $z_i^\top d<0$ and set $c=-z_i^\top d/2>0$. For all sufficiently large $k$ in that subsequence,

$$
z_i^\top\beta_k\leq -c\|\beta_k\|\longrightarrow -\infty .
$$

The corresponding term $\log\Phi(z_i^\top\beta_k)$ tends to $-\infty$. All other terms are nonpositive, so $\ell(\beta_k)$ eventually falls below $\ell(0)$, contradicting $\beta_k\in K$.

The set $K$ is therefore bounded. It contains $0$ and is closed by continuity of $\ell$. Hence $\ell$ attains a maximum on $K$. Its value is at least $\ell(0)$, and every point outside $K$ has smaller value. This gives a global maximum, unique by strict concavity. $\square$

For computation with a full-rank design, let $Z$ have rows $z_i^\top$, $r_i=\lambda(z_i^\top\beta)$, and $W=\mathrm{diag}\{w(z_i^\top\beta)\}$. A Newton direction solves $(Z^\top WZ)\Delta=Z^\top r$ and updates $\beta$ along $\Delta$.

For an intercept alone, let $\bar y=n^{-1}\sum_i y_i$. Using $\phi(-t)=\phi(t)$ and $\Phi(-t)=1-\Phi(t)$, the score is

$$
\begin{split}
\ell'(\beta)
 &= n\bar y\,\lambda(\beta)-n(1-\bar y)\lambda(-\beta)\\
 &= n\phi(\beta)\left[\frac{\bar y}{\Phi(\beta)}-\frac{1-\bar y}{1-\Phi(\beta)}\right]\\
 &= n\phi(\beta)\frac{\bar y-\Phi(\beta)}{\Phi(\beta)[1-\Phi(\beta)]}.
\end{split}
$$

For $0<\bar y<1$, setting the score to zero gives $\Phi(\widehat\beta)=\bar y$. When $\bar y$ is zero or one, the separation criterion above rules out a finite estimate.
