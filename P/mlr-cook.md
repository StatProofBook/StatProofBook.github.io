---
layout: proof
mathjax: true

author: "fangluyang7-debug"
affiliation: ""
e_mail: ""
date: 2026-12-14 23:23:00

title: "Cook's distance in multiple linear regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Multiple linear regression"
theorem: "Cook's distance"

sources:
  - authors: "Cook, R. Dennis"
    year: 1977
    title: "Detection of Influential Observation in Linear Regression"
    in: "Technometrics"
    pages: "vol. 19, no. 1, pp. 15-18"
    doi: "10.1080/00401706.1977.10489493"
    url: "https://doi.org/10.1080/00401706.1977.10489493"

proof_id: "P588"
shortcut: "mlr-cook"
username: "fangluyang7-debug"
---


**Theorem:** In [multiple linear regression](/D/mlr), let $X \in \mathbb{R}^{n \times p}$ have full column rank with $n>p\geq 1$. Write $x_i^\mathrm{T}$ for row $i$ of $X$. For the [ordinary least squares](/P/mlr-ols) fit of $y \in \mathbb{R}^n$, define

$$ \label{eq:cook-fit}
A=X^\mathrm{T}X, \quad \hat{\beta}=A^{-1}X^\mathrm{T}y, \quad
r=y-X\hat{\beta}, \quad s^2=\frac{r^\mathrm{T}r}{n-p}.
$$

Suppose $s^2>0$. Fix an observation $i$ with leverage $h_i=x_i^\mathrm{T}A^{-1}x_i<1$. Let $\hat{\beta}_{(-i)}$ denote the least-squares estimate after deleting observation $i$. Cook's distance measures how much this deletion changes the fitted values at **all** $n$ original design points. It can be computed from the full fit alone:

$$ \label{eq:cook-result}
D_i := \frac{\lVert X\hat{\beta}-X\hat{\beta}_{(-i)}\rVert_2^2}{p s^2}
= \frac{r_i^2}{p s^2}\frac{h_i}{(1-h_i)^2}.
$$


**Proof:** Each observation contributes $x_j x_j^\mathrm{T}$ to the normal matrix and $x_j y_j$ to the right-hand side of the normal equations. Removing the $i$-th contributions gives

$$ \label{eq:cook-deleted}
(A-x_i x_i^\mathrm{T})\hat{\beta}_{(-i)}
= X^\mathrm{T}y - x_i y_i.
$$

First check uniqueness. If $(A-x_i x_i^\mathrm{T})v=0$, then $v=A^{-1}x_i(x_i^\mathrm{T}v)$. Multiplying by $x_i^\mathrm{T}$ yields $(1-h_i)x_i^\mathrm{T}v=0$. Thus $x_i^\mathrm{T}v=0$ and hence $v=0$. The deleted normal matrix is therefore invertible.

Put $\delta=\hat{\beta}-\hat{\beta}_{(-i)}$. Subtracting \eqref{eq:cook-deleted} from the product of the deleted normal matrix with the full estimate gives

$$ \label{eq:cook-diff}
\begin{split}
(A-x_i x_i^\mathrm{T})\delta
&= A\hat{\beta}-x_i x_i^\mathrm{T}\hat{\beta}-X^\mathrm{T}y+x_i y_i \\
&= x_i(y_i-x_i^\mathrm{T}\hat{\beta}) = x_i r_i.
\end{split}
$$

The right-hand side points along $x_i$. To solve this system, observe that

$$ \label{eq:cook-direction}
(A-x_i x_i^\mathrm{T})A^{-1}x_i
= x_i-x_i(x_i^\mathrm{T}A^{-1}x_i)=(1-h_i)x_i.
$$

By uniqueness, $\delta=A^{-1}x_i r_i/(1-h_i)$. Thus the change at design point $j$ is $x_j^\mathrm{T}A^{-1}x_i r_i/(1-h_i)$. Summing its square over the original design, including point $i$, and using symmetry of $A^{-1}$ yields

$$ \label{eq:cook-norm}
\begin{split}
\lVert X\delta\rVert_2^2
&=\frac{r_i^2}{(1-h_i)^2}
  x_i^\mathrm{T}A^{-1}\left(\sum_{j=1}^n x_j x_j^\mathrm{T}\right)A^{-1}x_i \\
&=\frac{r_i^2}{(1-h_i)^2}x_i^\mathrm{T}A^{-1}A A^{-1}x_i \\
&=\frac{r_i^2 h_i}{(1-h_i)^2}.
\end{split}
$$

Dividing by $p s^2$ proves \eqref{eq:cook-result}.
