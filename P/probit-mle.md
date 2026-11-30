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

**Theorem:** Let $Y_i\in\{0,1\}$ be independent conditional on fixed $x_i\in\mathbb R^p$, with
$\Pr(Y_i=1\mid x_i)=\Phi(x_i^\top\beta)$, where $\Phi$ and $\phi$ are the standard normal distribution and density functions. Write $z_i=(2y_i-1)x_i$ and $\lambda(t)=\phi(t)/\Phi(t)$. Any finite maximum likelihood estimate satisfies

$$ \label{eq:probit-mle-score}
\sum_{i=1}^n z_i\lambda(z_i^\top\widehat\beta)=0.
$$

If the design matrix has full column rank, any solution is the unique maximum. A finite maximum exists in this case if and only if for every nonzero $d$ at least one $i$ has $z_i^\top d<0$.

**Proof:** By the symmetry $1-\Phi(t)=\Phi(-t)$, each observation contributes $\Phi(z_i^\top\beta)$ to the likelihood. Its log and first derivative are

$$
\ell(\beta)=\sum_i\log\Phi(z_i^\top\beta),\qquad
\nabla\ell(\beta)=\sum_i z_i\lambda(z_i^\top\beta).
$$

Differentiate the ratio defining $\lambda$. Since $\phi'(t)=-t\phi(t)$, we obtain
$\lambda'(t)=-\lambda(t)[t+\lambda(t)]$. The sign of the bracket follows from the identity

$$
t\Phi(t)+\phi(t)=\int_{-\infty}^t (t-u)\phi(u)\,du>0,
$$

where $\int_{-\infty}^t u\phi(u)\,du=-\phi(t)$. Thus $w(t)=-\lambda'(t)>0$, and the Hessian is

$$
\nabla^2\ell(\beta)=-\sum_i w(z_i^\top\beta)z_i z_i^\top .
$$

For every nonzero $v$, full column rank ensures that some $z_i^\top v$ is nonzero. The Hessian quadratic form is then strictly negative. This proves strict concavity and the score characterization of the unique finite maximum whenever it exists.

It remains to show when the log-likelihood attains its maximum. First suppose that some nonzero $d$ satisfies $z_i^\top d\geq 0$ for all $i$. At least one of these products is positive by full column rank. On the ray $\beta+t d$, every term $\log\Phi(z_i^\top\beta+t z_i^\top d)$ is nondecreasing in $t$, and the term with positive product is strictly increasing. Thus every finite candidate can be improved.

Conversely, assume every nonzero direction has a negative product with at least one $z_i$. Write $K=\{\beta:\ell(\beta)\geq\ell(0)\}$. If $K$ were unbounded, we could choose $\beta_k\in K$ with $\|\beta_k\|\to\infty$. The unit sphere is compact, so along a subsequence the directions $\beta_k/\|\beta_k\|$ converge to some unit vector $d$. Choose an index $i$ for which $z_i^\top d<0$ and set $c=-z_i^\top d/2>0$. For all sufficiently large $k$ in that subsequence,

$$
z_i^\top\beta_k\leq -c\|\beta_k\|\longrightarrow -\infty .
$$

The corresponding term $\log\Phi(z_i^\top\beta_k)$ tends to $-\infty$. All other terms are nonpositive, so $\ell(\beta_k)$ eventually falls below $\ell(0)$, contradicting $\beta_k\in K$.

The set $K$ is therefore bounded. It contains $0$ and is closed by continuity of $\ell$. Hence $\ell$ attains a maximum on $K$. Its value is at least $\ell(0)$, and every point outside $K$ has smaller value. This gives a global maximum, unique by strict concavity. $\square$

For computation with a full-rank design, let $Z$ have rows $z_i^\top$, $r_i=\lambda(z_i^\top\beta)$, and $W=\mathrm{diag}\{w(z_i^\top\beta)\}$. A Newton direction solves $(Z^\top WZ)\Delta=Z^\top r$ and updates $\beta$ along $\Delta$. For an intercept alone with $0<\bar y<1$, the score reduces to $\Phi(\widehat\beta)=\bar y$. When $\bar y$ is zero or one, the separation criterion above explains why there is no finite estimate.
