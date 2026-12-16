---
layout: proof
mathjax: true

author: "fkaleo"
affiliation: ""
e_mail: ""
date: 2026-11-30 10:07:00

title: "Distribution of a Gaussian quadratic form for an orthogonal projection"
chapter: "Probability Distributions"
section: "Multivariate continuous distributions"
topic: "Multivariate normal distribution"
theorem: "Distribution of a quadratic form for an orthogonal projection"

sources:
  - authors: "Shao, Jun"
    year: 2015
    title: "Stat 609: Mathematical Statistics, Lecture 15"
    in: "University of Wisconsin–Madison"
    pages: "pp. 11-12, Theorem N3, sufficiency"
    url: "https://pages.stat.wisc.edu/~shao/stat609/stat609-15.pdf"

proof_id: "P593"
shortcut: "mvn-cochran"
username: "fkaleo"
---


**Theorem:** Let $X$ have a [multivariate normal distribution](/D/mvn) with mean $\mu \in \mathbb{R}^n$ and covariance matrix $\sigma^2 I_n$, where $\sigma>0$. Let $A$ be a fixed real symmetric and idempotent $n \times n$ matrix, i.e. $A^\mathrm{T}=A$ and $A^2=A$.

If $r=\mathrm{rk}(A)>0$, then

$$ \label{eq:mvn-cochran}
\frac{X^\mathrm{T}AX}{\sigma^2}
\sim \chi^2(r,\lambda),
\quad
\lambda=\frac{\mu^\mathrm{T} A \mu}{\sigma^2} \; .
$$

Here $\chi^2(r,\lambda)$ denotes the noncentral chi-squared distribution with $r$ degrees of freedom and noncentrality parameter $\lambda$. Specifically, it is the distribution of

$$ \label{eq:ncchi2-def}
(Z_1 + \sqrt{\lambda})^2 + \sum_{i=2}^{r} Z_i^2 \; ,
$$

where $Z_1,\ldots,Z_r$ are independent standard normal random variables. If $r=0$, the quadratic form is identically zero.


**Proof:** If $r=0$, then $A=0$, and the result is immediate. Hence, suppose that $r>0$.

Let $u_1,\ldots,u_r$ be an orthonormal basis of the range of $A$ and define the $n \times r$ matrix $U$ by

$$ \label{eq:mvn-cochran-basis}
U=[u_1,\ldots,u_r],
\quad U^\mathrm{T}U=I_r \; .
$$

Since each $u_i$ belongs to the range of $A$, there exists a vector $v_i$ such that $u_i=Av_i$. By idempotence,

$$ \label{eq:mvn-cochran-action}
Au_i=A^2v_i=Av_i=u_i
\quad \Rightarrow \quad AU=U \; .
$$

Moreover, by symmetry,

$$ \label{eq:mvn-cochran-symmetry}
U^\mathrm{T}A=(AU)^\mathrm{T}=U^\mathrm{T} \; .
$$

For any $x \in \mathbb{R}^n$, the vector $Ax$ belongs to the column space of $U$. Since the columns of $U$ are orthonormal, its coordinates in this basis are given by $U^\mathrm{T}Ax$. Consequently,

$$ \label{eq:mvn-cochran-projection}
Ax=UU^\mathrm{T}Ax=UU^\mathrm{T}x
\quad \Rightarrow \quad
A=UU^\mathrm{T} \; .
$$

Now define the $r$-dimensional random vector $Y=U^\mathrm{T}X/\sigma$. By the [linear transformation theorem for the multivariate normal distribution](/P/mvn-ltt),

$$ \label{eq:mvn-cochran-Y-dist}
\begin{split}
Y
&\sim \mathcal{N}\left(
\frac{U^\mathrm{T}\mu}{\sigma},
\frac{U^\mathrm{T}(\sigma^2 I_n)U}{\sigma^2}
\right) \\
&=\mathcal{N}(d,I_r),
\quad d=\frac{U^\mathrm{T}\mu}{\sigma} \; .
\end{split}
$$

Thus, the centered random vector $Z=Y-d$ follows $\mathcal{N}(0,I_r)$. Using the factorization of $A$ in \eqref{eq:mvn-cochran-projection}, we obtain

$$ \label{eq:mvn-cochran-coordinates}
\begin{split}
\frac{X^\mathrm{T}AX}{\sigma^2}
&=\frac{X^\mathrm{T}UU^\mathrm{T}X}{\sigma^2} \\
&=\left(\frac{U^\mathrm{T}X}{\sigma}\right)^\mathrm{T}
  \left(\frac{U^\mathrm{T}X}{\sigma}\right) \\
&=Y^\mathrm{T}Y \\
&=\lVert Z+d\rVert^2 \; .
\end{split}
$$

To identify the distribution of this squared norm, we use the invariance of the standard multivariate normal distribution under orthogonal transformations.

If $d\neq 0$, choose an orthonormal basis $q_1,\ldots,q_r$ of $\mathbb{R}^r$ whose first vector is $q_1=d/\lVert d\rVert$. Let $O$ be the matrix whose rows are $q_1^\mathrm{T},\ldots,q_r^\mathrm{T}$.

By orthonormality,

$$ \label{eq:mvn-cochran-rotation}
O^\mathrm{T}O=OO^\mathrm{T}=I_r,
\quad Od=\lVert d\rVert e_1 \; , \; ,
$$

where $e_1$ is the first coordinate vector. If $d=0$, the same identities hold with $O=I_r$.

The matrix $O$ preserves Euclidean norms because, for every $z\in\mathbb{R}^r$,

$$ \label{eq:mvn-cochran-norm}
\begin{split}
\lVert Oz\rVert^2
&=z^\mathrm{T}O^\mathrm{T}Oz \\
&=z^\mathrm{T}z \\
&=\lVert z\rVert^2 \; .
\end{split}
$$

Furthermore, applying the linear transformation theorem to $Z\sim\mathcal{N}(0,I_r)$ gives

$$ \label{eq:mvn-cochran-invariance}
\begin{split}
OZ \sim \mathcal{N}(O\,0_r,OI_rO^\mathrm{T}) \\
&=\mathcal{N}(0,I_r) \; .
\end{split}
$$

Let $Z^{\ast}=OZ$. Since its covariance matrix is the identity matrix, its entries are [independent](/P/mvn-ind) standard normal random variables.

Combining \eqref{eq:mvn-cochran-coordinates},
\eqref{eq:mvn-cochran-rotation} and
\eqref{eq:mvn-cochran-norm}, we obtain

$$ \label{eq:mvn-cochran-squares}
\begin{split}
\frac{X^\mathrm{T}AX}{\sigma^2}
&=\lVert Z+d\rVert^2 \\
&=\lVert OZ+Od\rVert^2 \\
&=\lVert Z^{\ast}+\lVert d\rVert e_1\rVert^2 \\
&=(Z_1^{\ast}+\lVert d\rVert)^2
  +\sum_{i=2}^{r}(Z_i^{\ast})^2 \; .
\end{split}
$$

By the definition in \eqref{eq:ncchi2-def}, this is a noncentral chi-squared random variable with $r$ degrees of freedom and noncentrality parameter

$$ \label{eq:mvn-cochran-ncp}
\begin{split}
\lambda
&=\lVert d\rVert^2 \\
&=\frac{\mu^\mathrm{T}UU^\mathrm{T}\mu}{\sigma^2} \\
&=\frac{\mu^\mathrm{T} A \mu}{\sigma^2} \; .
\end{split}
$$

This proves \eqref{eq:mvn-cochran}.

Finally, since $A$ is symmetric and idempotent,

$$ \label{eq:mvn-cochran-central-condition}
\begin{split}
\lambda
&=\frac{\mu^\mathrm{T}A^\mathrm{T}A\mu}{\sigma^2} \\
&=\frac{\lVert A\mu\rVert^2}{\sigma^2} \; .
\end{split}
$$

Therefore, $\lambda=0$ if and only, if $A\mu=0$. In this case, \eqref{eq:mvn-cochran-squares} reduces to a sum of $r$ independent squared standard normal random variables, giving the [central chi-squared distribution](/D/chi2)

$$ \label{eq:mvn-cochran-central}
\frac{X^\mathrm{T}AX}{\sigma^2}
\sim \chi^2(r) \; .
$$
