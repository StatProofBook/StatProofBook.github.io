---
layout: proof
mathjax: true

author: "fangluyang7-debug"
affiliation: ""
e_mail: ""
date: 2026-12-14 23:45:00

title: "Distributions of studentized residuals in multiple linear regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Multiple linear regression"
theorem: "Internally and externally studentized residuals"

sources:
  - authors: "Pennsylvania State University, Department of Statistics"
    year: 2026
    title: "Influential Points"
    in: "STAT 501: Regression Methods, Lesson 11"
    url: "https://online.stat.psu.edu/stat501/Lesson11"

proof_id: "P591"
shortcut: "mlr-studres"
username: "fangluyang7-debug"
---


**Theorem:** In [multiple linear regression](/D/mlr), let $y=X\beta+\varepsilon$, where the fixed $n\times p$ matrix $X$ has rank $p$, $\nu=n-p\geq 2$ and $\varepsilon\sim\mathcal{N}(0,\sigma^2 I_n)$ with $\sigma>0$. Write $H=X(X^\mathrm{T}X)^{-1}X^\mathrm{T}$, $M=I_n-H$ and $r=My$. Fix an index $i$ before observing $y$ and suppose $h_i=H_{ii}<1$. Define the two variance estimates

$$ \label{eq:studres-scales}
s^2=\frac{\lVert r\rVert^2}{\nu}, \qquad
s_{(-i)}^2=\frac{1}{\nu-1}\min_{b\in\mathbb{R}^p}
\sum_{j\neq i}(y_j-x_j^\mathrm{T}b)^2,
$$

where $x_j^\mathrm{T}$ is row $j$ of $X$. The internally and externally studentized residuals, respectively, are

$$ \label{eq:studres-def}
R_i=\frac{r_i}{s\sqrt{1-h_i}},\qquad
T_i=\frac{r_i}{s_{(-i)}\sqrt{1-h_i}}.
$$

They satisfy the following [beta](/D/beta) and [t](/D/t) distribution laws:

$$ \label{eq:studres-laws}
\frac{R_i^2}{\nu}\sim\mathrm{Beta}\left(\frac12,\frac{\nu-1}{2}\right),
\qquad T_i\sim t(\nu-1).
$$


**Proof:** Let $e_i$ be the $i$-th unit vector. The [residual-forming matrix](/P/mlr-mat) $M$ is [symmetric](/P/mlr-symm) and [idempotent](/P/mlr-idem). Therefore $\lVert Me_i\rVert^2=e_i^\mathrm{T}Me_i=1-h_i>0$. The unit vector $u_1=Me_i/\sqrt{1-h_i}$ lies in the orthogonal complement of the columns of $X$. Extend it to an orthonormal basis $u_1,\ldots,u_\nu$ of that complement.

Define $Z_j=u_j^\mathrm{T}\varepsilon/\sigma$. These coordinates are jointly normal with zero mean and identity covariance by orthonormality. Hence they are independent standard normals. Since $MX=0$ and $M$ projects onto this complement,

$$ \label{eq:studres-coordinates}
r=\sigma\sum_{j=1}^\nu u_j Z_j, \qquad
\frac{r_i}{\sqrt{1-h_i}}=u_1^\mathrm{T}r=\sigma Z_1.
$$

To see what deletion removes, introduce a free coefficient $a$ for the single row $i$. For each fixed $b$, setting $a=y_i-x_i^\mathrm{T}b$ makes that row's residual zero without changing any other residual. Thus

$$ \label{eq:studres-delete}
\begin{split}
(\nu-1)s_{(-i)}^2
 &=\min_{b,a}\lVert y-Xb-a e_i\rVert^2\\
 &=\min_a\lVert M(y-a e_i)\rVert^2\\
 &=\min_a\lVert r-a\sqrt{1-h_i}\,u_1\rVert^2\\
 &=\sigma^2\sum_{j=2}^\nu Z_j^2 .
\end{split}
$$

The second line first fits $X$ for fixed $a$. In the last line the minimizing $a$ cancels precisely the component along $u_1$.

Put $Q=\sum_{j=2}^\nu Z_j^2$. Then $Q\sim\chi^2(\nu-1)$ is independent of $Z_1$, and $\nu s^2=\sigma^2(Z_1^2+Q)$. Both scales are positive almost surely because $\nu-1\geq 1$. Substitution gives

$$ \label{eq:studres-ratios}
\frac{R_i^2}{\nu}=\frac{Z_1^2}{Z_1^2+Q},\qquad
T_i=\frac{Z_1}{\sqrt{Q/(\nu-1)}}.
$$

The first law in \eqref{eq:studres-laws} follows from the [ratio of independent chi-squared variables to their sum](/P/beta-chi2), since $Z_1^2\sim\chi^2(1)$. The second follows from the [definition of the t-distribution](/D/t).
