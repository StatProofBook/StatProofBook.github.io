---
layout: proof
mathjax: true

author: "ns-fboucault"
affiliation: ""
e_mail: ""
date: 2026-11-30 03:37:00

title: "Probability density function of the Wishart distribution"
chapter: "Probability Distributions"
section: "Matrix-variate continuous distributions"
topic: "Wishart distribution"
theorem: "Probability density function"

sources:
  - authors: "Ogasawara, Haruhiko"
    year: 2023
    title: "On Some Known Derivations and New Ones for the Wishart Distribution: A Didactic"
    in: "Journal of Behavioral Data Science"
    pages: "vol. 3, no. 1, pp. 34–58, Theorems 1 and 2"
    url: "https://jbds.isdsa.org/public/journals/1/html/v3n1/ogasawara/"
    doi: "10.35566/jbds/v3n1/ogasawara"

proof_id: "P598"
shortcut: "wish-pdf"
username: "ns-fboucault"
---


**Theorem:** Let the $n$ rows of $Y$ be independent $\mathcal N_p(0,V)$ vectors, where $V$ is symmetric positive definite and $n\ge p\ge1$ are integers. The scatter matrix $X=Y^\mathrm{T}Y$ has the [Wishart distribution](/D/wish) $\mathcal W(V,n)$ with scale $V$ and $n$ degrees of freedom. Its density with respect to Lebesgue measure $\mathrm dx=\prod_{1\le i\le j\le p}\mathrm dx_{ij}$ on real symmetric matrices is zero outside the positive-definite cone. On that cone it is

$$ \label{eq:wish-pdf}
f_X(x)=\frac{\lvert x\rvert^{(n-p-1)/2}\exp[-\operatorname{tr}(V^{-1}x)/2]}
{2^{np/2}\lvert V\rvert^{n/2}\Gamma_p(n/2)} \; ,
$$

where vertical bars denote determinants and $\Gamma_p(a)=\pi^{p(p-1)/4}\prod_{j=1}^p\Gamma(a+(1-j)/2)$ for $a>(p-1)/2$.


**Proof:** First take $V=I_p$ and write $f_p$ for the density in dimension $p$. For $p=1$, $X$ is a sum of $n$ independent squared standard normals, so its [chi-squared density](/P/chi2-pdf) gives \eqref{eq:wish-pdf}.

For $p\ge2$, write $Y=[Z\;z]$ and partition its Gram matrix as

$$ \label{eq:wish-block}
X=\begin{pmatrix}A&b\\ b^\mathrm{T}&c\end{pmatrix},
\qquad A=Z^\mathrm{T}Z,\quad b=Z^\mathrm{T}z,\quad c=z^\mathrm{T}z .
$$

Each new standard Gaussian column almost surely avoids the span of its predecessors whenever that span is proper. Thus $Y$ has rank $\min(n,p)$ almost surely and $A$ is positive definite. Conditional on $Z$, resolve $z$ into orthonormal coordinates along the column space of $Z$ and its orthogonal complement. These coordinates are independent standard normals. The first group gives $b\sim\mathcal N_{p-1}(0,A)$. Since $ZA^{-1}Z^\mathrm{T}$ projects onto the column space, the squared length in the complement is $s=c-b^\mathrm{T}A^{-1}b\sim\chi^2_{n-p+1}$, independent of $b$. These laws depend on $Z$ only through $A$.

At fixed $A,b$, changing $s$ to $c$ is a translation. Multiplying the two conditional densities by $f_{p-1}(A)$ therefore gives, for $A$ positive definite and $s>0$,

$$ \label{eq:wish-recursion}
f_p(X)=f_{p-1}(A)\,
\frac{s^{(n-p-1)/2}\exp(-c/2)}
{(2\pi)^{(p-1)/2}\lvert A\rvert^{1/2}\,2^{(n-p+1)/2}\Gamma((n-p+1)/2)} .
$$

Block elimination gives $\lvert X\rvert=\lvert A\rvert s$, and $\operatorname{tr}X=\operatorname{tr}A+c$. The product defining $\Gamma_p(a)$ gives $\Gamma_p(a)=\pi^{(p-1)/2}\Gamma_{p-1}(a)\Gamma(a+(1-p)/2)$. Substitution into \eqref{eq:wish-recursion} proves \eqref{eq:wish-pdf} by induction for identity scale.

For general $V$, put $C=V^{1/2}$. The rows of $YC^{-1}$ are standard normal, so $S=C^{-1}XC^{-1}$ has the identity-scale law. If $c_i$ are the eigenvalues of $C$, the map $S\mapsto CSC$ on symmetric matrices multiplies coordinate $ij$ in an eigenbasis of $C$ by $c_i c_j$. Its Jacobian is $\prod_{i\le j}c_i c_j=\lvert C\rvert^{p+1}$. Now $\lvert S\rvert=\lvert X\rvert/\lvert V\rvert$ and $\operatorname{tr}S=\operatorname{tr}(V^{-1}X)$, giving \eqref{eq:wish-pdf}.

For real $\nu>p-1$, the same recursion with $n=\nu$ uses normalized gamma densities for the squared lengths, each with shape half its degrees of freedom and scale $2$. This defines the real-parameter extension. The Gaussian scatter construction itself uses an integer row count. For $n<p$ its rank is $n$ almost surely by the same rank argument, so its law is singular with respect to $\mathrm dx$.
