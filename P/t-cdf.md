---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-19 22:10:33

title: "Cumulative distribution function of the t-distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "t-distribution"
theorem: "Cumulative distribution function"

sources:
  - authors: "R Core Team"
    year: 2026
    title: "The Student t Distribution"
    in: "R Documentation, package stats"
    pages: "Details, retrieved on 2026-12-19"
    url: "https://stat.ethz.ch/R-manual/R-devel/library/stats/html/TDist.html"
  - authors: "Askey, R. A. and Roy, R."
    year: 2010
    title: "Gamma Function"
    in: "NIST Digital Library of Mathematical Functions"
    pages: "eq. 5.12.1"
    url: "https://dlmf.nist.gov/5.12#E1"

proof_id: "P598"
shortcut: "t-cdf"
username: "yuyu-yu-yu"
---


**Theorem:** Let $T$ follow a [t-distribution](/D/t) with $\nu>0$ [degrees of freedom](/D/dof). Write $a=\nu/2$ and $z(x)=\nu/(\nu+x^2)$. The [cumulative distribution function](/D/cdf) of $T$ is

$$ \label{eq:t-cdf}
F_T(x)=
\begin{cases}
\frac{1}{2} I_{z(x)}(a,1/2) & \text{if } x<0 \; , \\
\frac{1}{2} & \text{if } x=0 \; , \\
1-\frac{1}{2} I_{z(x)}(a,1/2) & \text{if } x>0 \; ,
\end{cases}
$$

where $I_z(a,b)=\mathrm{B}(z;a,b)/\mathrm{B}(a,b)$ is the regularized incomplete beta function.


**Proof:** The [density of the t-distribution](/P/t-pdf) can be written as

$$ \label{eq:t-cdf-density}
f_T(t) = \frac{1}{\sqrt{\nu}\,\mathrm{B}(a,1/2)}
\left(1+\frac{t^2}{\nu}\right)^{-a-1/2} \; ,
$$

since $\mathrm{B}(a,1/2)=\Gamma(a)\sqrt{\pi}/\Gamma(a+1/2)$. The density is even, so each half-line has probability $1/2$ and $F_T(0)=1/2$.

For $x>0$, [integrate the density](/P/cdf-pdf) over the upper tail. On this half-line the substitution $u=\nu/(\nu+t^2)$ is one-to-one. Solving for $t$ gives

$$ \label{eq:t-cdf-change}
t^2=\nu\frac{1-u}{u} \; , \qquad
t=\sqrt{\nu}\,(1-u)^{1/2}u^{-1/2} \; .
$$

Differentiating $t^2=\nu/u-\nu$ gives

$$ \label{eq:t-cdf-jacobian}
2t\frac{\mathrm{d}t}{\mathrm{d}u}=-\frac{\nu}{u^2}
\quad\Longrightarrow\quad
\frac{\mathrm{d}t}{\mathrm{d}u}
=-\frac{\sqrt{\nu}}{2}u^{-3/2}(1-u)^{-1/2} \; .
$$

As $t$ increases from $x$ to infinity, $u$ decreases from $z(x)$ to zero. Since $1+t^2/\nu=1/u$, reversing the limits yields

$$ \label{eq:t-cdf-tail}
\begin{split}
\mathrm{Pr}(T>x)
&= \int_x^\infty f_T(t) \, \mathrm{d}t \\
&= \frac{1}{2\mathrm{B}(a,1/2)}
\int_0^{z(x)} u^{a+1/2}u^{-3/2}(1-u)^{-1/2} \, \mathrm{d}u \\
&= \frac{1}{2\mathrm{B}(a,1/2)}
\int_0^{z(x)} u^{a-1}(1-u)^{-1/2} \, \mathrm{d}u \\
&= \frac{1}{2}I_{z(x)}(a,1/2) \; .
\end{split}
$$

Taking the complement proves the positive branch of \eqref{eq:t-cdf}. For $x<0$, symmetry, continuity and $z(-x)=z(x)$ give

$$ \label{eq:t-cdf-negative}
F_T(x)=\mathrm{Pr}(T\geq -x)=\mathrm{Pr}(T>-x)
=\frac{1}{2} I_{z(x)}(a,1/2) \; .
$$
