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

Since $WVW^\mathrm{T}=I_n$ has rank $n$, the square matrix $W$ must have rank $n$ and is therefore invertible.

Multiplying \eqref{eq:W-def} from the left by $W^{-1}$ and from the right by $(W^\mathrm{T})^{-1}$ gives

$$ \label{eq:W-inverse}
\begin{split}
V &= W^{-1}(W^\mathrm{T})^{-1} \\
\Rightarrow \quad
V^{-1} &= W^\mathrm{T}W \; .
\end{split}
$$

Hence, the weighted residual sum of squares in the original coordinates equals the [residual sum of squares](/D/rss) in the whitened coordinates

$$ \label{eq:W-rss}
r^\mathrm{T}V^{-1}r
=r^\mathrm{T}W^\mathrm{T}Wr
=(Wr)^\mathrm{T}(Wr)
=\lVert Wr\rVert^2 \; .
$$

Furthermore, since $W$ is invertible, multiplication by $W$ preserves the rank of the design matrix

$$ \label{eq:W-design-rank}
\mathrm{rk}(\tilde X)
=\mathrm{rk}(WX)
=\mathrm{rk}(X)
=p \; .
$$

Here, $\tilde X=WX$ denotes the transformed design matrix.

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

For a fixed real $n\times n$ matrix $A$, the [normal quadratic-form theorem](/P/mvn-cochran) gives the noncentral chi-squared law

$$ \label{eq:mvn-cochran}
\begin{gathered}
x\sim\mathcal{N}(\mu,\sigma^2 I_n),\quad \sigma>0,\\
A^\mathrm{T}=A,\quad A^2=A,\quad k=\mathrm{rk}(A)>0
\end{gathered}
\quad\Rightarrow\quad
\frac{x^\mathrm{T} A x}{\sigma^2}\sim
\chi^2\!\left(k,\frac{\mu^\mathrm{T} A\mu}{\sigma^2}\right).
$$

By \eqref{eq:W-inverse}, the weighted least-squares objective can be rewritten as

$$ \label{eq:wls-objective}
\begin{split}
(y-Xb)^\mathrm{T}V^{-1}(y-Xb)
&=\lVert W(y-Xb)\rVert^2 \\
&=\lVert \tilde y-\tilde Xb\rVert^2 \; .
\end{split}
$$

Therefore, weighted least squares in the original coordinates is equivalent to ordinary least squares in the whitened coordinates.

Define the $p\times p$ Gram matrix $G=\tilde X^\mathrm{T}\tilde X$. By \eqref{eq:W-design-rank}, the columns of $\tilde X$ are linearly independent. Thus, for any nonzero $b\in\mathbb{R}^p$,

$$ \label{eq:gram-positive}
b^\mathrm{T}Gb
=\lVert \tilde Xb\rVert^2>0 \; .
$$

Consequently, $G$ is positive definite and invertible.

The [least-squares estimate](/P/mlr-wls) and the projection matrix in the whitened coordinates are

$$ \label{eq:whitened-estimate}
\hat\beta=G^{-1}\tilde X^\mathrm{T}\tilde y,
\qquad
\tilde P=\tilde XG^{-1}\tilde X^\mathrm{T} \; .
$$

Defining the residual-forming matrix as $\tilde R=I_n-\tilde P$, the whitened residual vector becomes

$$ \label{eq:rss-y-s1}
\begin{split}
Wr
&=\tilde y-\tilde X\hat\beta \\
&=\tilde y-\tilde XG^{-1}\tilde X^\mathrm{T}\tilde y \\
&=(I_n-\tilde P)\tilde y \\
&=\tilde R\tilde y \; .
\end{split}
$$

The matrix $G$ is symmetric, and hence so is $G^{-1}$. Therefore, $\tilde P$ is symmetric. Moreover,

$$ \label{eq:P-idempotence}
\begin{split}
\tilde P^2
&=\tilde XG^{-1}\tilde X^\mathrm{T}
  \tilde XG^{-1}\tilde X^\mathrm{T} \\
&=\tilde XG^{-1}GG^{-1}\tilde X^\mathrm{T} \\
&=\tilde XG^{-1}\tilde X^\mathrm{T} \\
&=\tilde P \; .
\end{split}
$$

It follows that the [residual-forming matrix](/D/rfmat)
$\tilde R=I_n-\tilde P$ is also symmetric and idempotent

$$ \label{eq:R-properties}
\begin{split}
\tilde R^\mathrm{T}
&=I_n-\tilde P^\mathrm{T}
=\tilde R \; , \\
\tilde R^2
&=(I_n-\tilde P)^2 \\
&=I_n-2\tilde P+\tilde P^2 \\
&=I_n-\tilde P
=\tilde R \; .
\end{split}
$$

Using \eqref{eq:W-rss} and \eqref{eq:rss-y-s1}, the weighted residual sum of squares can be expressed as a quadratic form

$$ \label{eq:rss-y-s2}
\begin{split}
\frac{r^\mathrm{T}V^{-1}r}{\sigma^2}
&=\frac{(Wr)^\mathrm{T}(Wr)}{\sigma^2} \\
&=\frac{(\tilde R\tilde y)^\mathrm{T}
              (\tilde R\tilde y)}{\sigma^2} \\
&=\frac{\tilde y^\mathrm{T}
              \tilde R^\mathrm{T}\tilde R\tilde y}
             {\sigma^2} \; .
\end{split}
$$

By the symmetry and idempotence of $\tilde R$,

$$ \label{eq:rss-y-s3}
\frac{r^\mathrm{T}V^{-1}r}{\sigma^2}
=\frac{\tilde y^\mathrm{T}\tilde R\tilde y}{\sigma^2}
\; .
$$

We now determine the rank of $\tilde R$ and the noncentrality parameter of this quadratic form.

Since $\tilde R$ is a real symmetric matrix, it admits an orthonormal basis of eigenvectors. If $\rho$ is an eigenvalue with eigenvector $v\neq 0$, idempotence implies

$$ \label{eq:R-eigenvalues}
\rho^2v=\tilde R^2v=\tilde Rv=\rho v
\quad \Rightarrow \quad
\rho^2=\rho \; .
$$

Hence, every eigenvalue is either zero or one. The rank is the number of nonzero eigenvalues, while the trace is their sum. Consequently,

$$ \label{eq:R-rk-tr}
\mathrm{rk}(\tilde R)=\mathrm{tr}(\tilde R) \; .
$$

Using the cyclic property of the trace, we obtain

$$ \label{eq:R-rank}
\begin{split}
\mathrm{rk}(\tilde R)
&=\mathrm{tr}(I_n-\tilde P) \\
&=\mathrm{tr}(I_n)
  -\mathrm{tr}(\tilde XG^{-1}\tilde X^\mathrm{T}) \\
&=n-\mathrm{tr}(G^{-1}\tilde X^\mathrm{T}\tilde X) \\
&=n-\mathrm{tr}(G^{-1}G) \\
&=n-\mathrm{tr}(I_p) \\
&=n-p \; .
\end{split}
$$

Next, multiplication of the residual-forming matrix by the transformed design matrix gives

$$ \label{eq:R-X-zero}
\begin{split}
\tilde R\tilde X
&=(I_n-\tilde P)\tilde X \\
&=\tilde X-\tilde XG^{-1}
                    \tilde X^\mathrm{T}\tilde X \\
&=\tilde X-\tilde XG^{-1}G \\
&=\tilde X-\tilde X \\
&=0_{n\times p} \; .
\end{split}
$$

Recall from \eqref{eq:y-tilde-dist} that
$\tilde y\sim\mathcal{N}(\tilde X\beta,\sigma^2 I_n)$.

For $n>p$, the matrix $\tilde R$ has positive rank $n-p$ and satisfies all the assumptions of the [normal quadratic-form theorem](/P/mvn-cochran).

Applying \eqref{eq:mvn-cochran} with $A=\tilde R$ and $\mu=\tilde X\beta$ yields

$$ \label{eq:rss-dist}
\frac{r^\mathrm{T}V^{-1}r}{\sigma^2}
\sim \chi^2(n-p,\lambda),
\qquad
\lambda=\frac{\beta^\mathrm{T}\tilde X^\mathrm{T}
                       \tilde R\tilde X\beta}{\sigma^2}
\; .
$$

By \eqref{eq:R-X-zero}, the noncentrality parameter is

$$ \label{eq:rss-ncp}
\lambda
=\frac{\beta^\mathrm{T}\tilde X^\mathrm{T}
                0_{n\times p}\beta}{\sigma^2}
=0 \; .
$$

A noncentral chi-squared distribution with zero noncentrality parameter is a central chi-squared distribution. Thus, for $n>p$,

$$ \label{eq:rss-dist-qed}
\frac{r^\mathrm{T}V^{-1}r}{\sigma^2}
\sim \chi^2(n-p) \; .
$$

If $n=p$, then $\tilde X$ is a square invertible matrix. By \eqref{eq:R-X-zero}, we have $\tilde R=0$. Hence $Wr=0$, and the invertibility of $W$ implies $r=0$.
