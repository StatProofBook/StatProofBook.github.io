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

To determine whether it exists, suppose first that a nonzero $d$ satisfies $z_i^\top d\geq 0$ for every $i$. At least one inequality is strict by full column rank. Moving from any $\beta$ in direction $d$ strictly increases $\ell$, so no finite point attains the supremum. Conversely, assume there is no such $d$. For any sequence $\|\beta_k\|\to\infty$, pass to a subsequence on which $\beta_k/\|\beta_k\|$ converges to a unit vector $d$. Some $z_i^\top d<0$, hence along that subsequence $z_i^\top\beta_k\to-\infty$. Its log-likelihood term tends to $-\infty$; all other terms are nonpositive. Applying this argument to any allegedly unbounded upper level set gives a contradiction. The nonempty upper level set $\{\beta:\ell(\beta)\geq\ell(0)\}$ is therefore closed and bounded, and continuity gives a finite maximum there. $\square$

For computation with a full-rank design, let $Z$ have rows $z_i^\top$, $r_i=\lambda(z_i^\top\beta)$, and $W=\mathrm{diag}\{w(z_i^\top\beta)\}$. A Newton direction solves $(Z^\top WZ)\Delta=Z^\top r$ and updates $\beta$ along $\Delta$. For an intercept alone with $0<\bar y<1$, the score reduces to $\Phi(\widehat\beta)=\bar y$. When $\bar y$ is zero or one, the separation criterion above explains why there is no finite estimate.
