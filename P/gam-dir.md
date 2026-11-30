---
layout: proof
mathjax: true

author: "ns-fboucault"
date: 2026-11-30 08:48:00

title: "Dirichlet distribution from normalized independent gamma variables"
chapter: "Probability Distributions"
section: "Multivariate continuous distributions"
topic: "Dirichlet distribution"
theorem: "Relationship to the gamma distribution"

sources:
  - authors: "Paisley, John"
    year: 2022
    title: "Course Notes for EECS 9601: Advanced Probabilistic Machine Learning"
    in: "Columbia University"
    pages: "ch. 5, eqs. (5.2) and (5.3)"
    url: "https://www.columbia.edu/~jwp2128/Teaching/APML_lecture_notes.pdf"

proof_id: "P600"
shortcut: "gam-dir"
username: "ns-fboucault"
---


**Theorem:** Let $Y_1,\ldots,Y_k$ be independent [gamma random variables](/D/gam), where $k\ge 2$. Suppose $Y_i\sim\mathrm{Gam}(\alpha_i,\beta)$ with shapes $\alpha_i>0$ and common rate $\beta>0$. Write $\alpha=(\alpha_1,\ldots,\alpha_k)$ and $\alpha_0=\sum_{i=1}^k\alpha_i$. Define the total and the proportions by

$$ \label{eq:gam-dir-transform}
S=\sum_{i=1}^k Y_i,\qquad X_i=\frac{Y_i}{S},\qquad X=(X_1,\ldots,X_k).
$$

Then $X$ and $S$ are [independent](/D/ind), with laws

$$ \label{eq:gam-dir-laws}
X\sim\mathrm{Dir}(\alpha),\qquad S\sim\mathrm{Gam}(\alpha_0,\beta).
$$


**Proof:** Each $Y_i$ is positive almost surely, so $S>0$ and the proportions lie in the interior of the simplex. Use its first $k-1$ coordinates $u=(x_1,\ldots,x_{k-1})^{\mathsf T}$ and set $x_k=1-\sum_{i=1}^{k-1}x_i$. Their domain is

$$ \label{eq:gam-dir-simplex}
D=\left\{u\in(0,\infty)^{k-1}:\ \sum_{i=1}^{k-1}x_i<1\right\}.
$$

The inverse transformation $y_i=sx_i$ for $i=1,\ldots,k$ maps $D\times(0,\infty)$ bijectively onto the positive orthant. Both directions are continuously differentiable there. With input coordinates ordered as $(u,s)$, its derivative is

$$ \label{eq:gam-dir-jacobian}
J=\frac{\partial(y_1,\ldots,y_k)}{\partial(x_1,\ldots,x_{k-1},s)}
=\begin{pmatrix}
s I_{k-1} & u \\
-s\mathbf{1}^{\mathsf T} & x_k
\end{pmatrix},
$$

where $\mathbf{1}$ is the column of $k-1$ ones. Adding the first $k-1$ rows to the last preserves the determinant and gives last row $(0,\ldots,0,1)$, since $\sum_{i=1}^k x_i=1$. The resulting matrix is triangular, so $|\det J|=s^{k-1}$.

Let $U=(X_1,\ldots,X_{k-1})^{\mathsf T}$. By independence of the $Y_i$, the [gamma density](/P/gam-pdf) and the [change-of-variables formula](/P/pdf-invfct) give the following joint density with respect to $\mathrm{d}u\,\mathrm{d}s$ on $D\times(0,\infty)$.

$$ \label{eq:gam-dir-joint}
\begin{aligned}
f_{U,S}(u,s)
&=s^{k-1}\prod_{i=1}^k
  \frac{\beta^{\alpha_i}}{\Gamma(\alpha_i)}(s x_i)^{\alpha_i-1}e^{-\beta s x_i}\\
&=\left[\frac{\Gamma(\alpha_0)}{\prod_{i=1}^k\Gamma(\alpha_i)}
         \prod_{i=1}^k x_i^{\alpha_i-1}\right]
  \left[\frac{\beta^{\alpha_0}}{\Gamma(\alpha_0)}
         s^{\alpha_0-1}e^{-\beta s}\right].
\end{aligned}
$$

The first factor is the [Dirichlet density](/P/dir-pdf) in the free coordinates $u$. The second is the gamma density with shape $\alpha_0$ and rate $\beta$. Extending each density by zero outside its domain gives a product of marginal densities, so $U$ and $S$ are independent. Appending $X_k=1-\sum_{i=1}^{k-1}X_i$ recovers the full Dirichlet vector $X$ as a function of $U$, hence $X$ is also independent of $S$.
