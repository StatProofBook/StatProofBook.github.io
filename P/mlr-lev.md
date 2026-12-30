---
layout: proof
mathjax: true

author: "fangluyang7-debug"
affiliation: ""
e_mail: ""
date: 2026-12-14 23:43:00

title: "Leverage and Mahalanobis distance in multiple linear regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Multiple linear regression"
theorem: "Leverage and Mahalanobis distance"

sources:
  - authors: "SAS Institute Inc."
    year: 2013
    title: "The QUANTREG Procedure: Leverage Point and Outlier Detection"
    in: "SAS/STAT 12.3 User's Guide"
    url: "https://support.sas.com/documentation/cdl/en/statug/66103/HTML/default/statug_qreg_details16.htm"

proof_id: "P589"
shortcut: "mlr-lev"
username: "fangluyang7-debug"
---


**Theorem:** Consider a [multiple linear regression](/D/mlr) with an intercept. Let $X=[\mathbf{1},Z]$ have full column rank, where $\mathbf{1}$ is the vector of $n$ ones and $Z$ has rows $z_i^\mathrm{T}$ with $z_i\in\mathbb{R}^q$, $q\geq 1$. Write

$$ \label{eq:lev-sample}
\bar z=\frac{1}{n}\sum_{j=1}^n z_j, \qquad
S=\frac{1}{n-1}\sum_{j=1}^n (z_j-\bar z)(z_j-\bar z)^\mathrm{T}.
$$

Let $h_i$ be diagonal entry $i$ of the [projection matrix](/P/mlr-mat) $H=X(X^\mathrm{T}X)^{-1}X^\mathrm{T}$. The leverage $h_i$ is determined by the squared Mahalanobis distance $d_i^2$ of the predictor vector from its sample mean:

$$ \label{eq:lev-result}
h_i=\frac{1}{n}+\frac{d_i^2}{n-1}, \qquad
d_i^2=(z_i-\bar z)^\mathrm{T}S^{-1}(z_i-\bar z).
$$


**Proof:** Center every predictor while retaining the intercept. With $C=Z-\mathbf{1}\bar z^\mathrm{T}$, the new design is

$$ \label{eq:lev-change}
W=[\mathbf{1},C]=XB, \qquad
B=\begin{pmatrix}1&-\bar z^\mathrm{T}\\0&I_q\end{pmatrix}.
$$

The triangular matrix $B$ has ones on its diagonal and is invertible. Hence $W$ has full column rank and the same column space as $X$. For example, any linear combination $Xb$ can be written as $W(B^{-1}b)$. Their orthogonal projections therefore agree.

Since each column of $C$ sums to zero, the intercept is orthogonal to every centered predictor. By \eqref{eq:lev-sample},

$$ \label{eq:lev-block}
W^\mathrm{T}W=
\begin{pmatrix}n&0\\0&C^\mathrm{T}C\end{pmatrix}
=\begin{pmatrix}n&0\\0&(n-1)S\end{pmatrix}.
$$

Both diagonal blocks are invertible because $W$ has full column rank. Inverting them separately gives

$$ \label{eq:lev-projection}
\begin{split}
H&=W(W^\mathrm{T}W)^{-1}W^\mathrm{T}\\
 &=\frac{1}{n}\mathbf{1}\mathbf{1}^\mathrm{T}
   +\frac{1}{n-1}CS^{-1}C^\mathrm{T}.
\end{split}
$$

Row $i$ of $C$ is $(z_i-\bar z)^\mathrm{T}$. Taking diagonal entry $i$ in \eqref{eq:lev-projection} gives \eqref{eq:lev-result}. The constant $1/n$ comes from the intercept, while the factor $1/(n-1)$ reflects the divisor used in $S$.
