---
layout: proof
mathjax: true

author: "Pier Nine QA"
date: 2026-12-12 21:15:00

title: "Exact confidence interval for the ratio of two Poisson rates with fixed exposures"
chapter: "Statistical Models"
section: "Count data"
topic: "Poisson distribution with exposure values"
theorem: "Exact confidence interval for a rate ratio"

sources:
  - authors: "Fay, M. P."
    year: 2010
    title: "Two-sided Exact Tests and Matching Confidence Intervals for Discrete Data"
    in: "The R Journal"
    pages: "vol. 2, iss. 1, pp. 53–58, sec. 5"
    url: "https://journal.r-project.org/articles/RJ-2010-008/index.html"
    doi: "10.32614/RJ-2010-008"
  - authors: "Clopper, C. J. and Pearson, E. S."
    year: 1934
    title: "The use of confidence or fiducial limits illustrated in the case of the binomial"
    in: "Biometrika"
    pages: "vol. 26, iss. 4, pp. 404–413"
    doi: "10.1093/biomet/26.4.404"

proof_id: "P587"
shortcut: "poissexp-ratioci"
---


**Theorem:** Let $Y_1$ and $Y_2$ be [independent](/D/ind) counts, each following a [Poisson model with fixed exposure](/D/poissexp) and its own rate,

$$ \label{eq:poissexp-ratioci-model}
Y_i \sim \mathrm{Poiss}(\lambda_i x_i), \quad x_i > 0, \quad i = 1,2 \; .
$$

The exposures may differ. Let $\lambda_1,\lambda_2 \geq 0$ with $\lambda_1+\lambda_2>0$. We extend the [Poisson distribution](/D/poiss) to mean zero by assigning probability one to zero. Write $\rho=\lambda_1/\lambda_2$, with $\rho=\infty$ when $\lambda_2=0$.

For $0<\alpha<1$, put $a=\alpha/2$ and let $Q_q(r,s)$ be the $q$-[quantile](/D/qf) of the [beta distribution](/D/beta) with parameters $r,s$. For observed counts $(k,\ell)$ define

$$ \label{eq:poissexp-ratioci-limits}
\begin{split}
L(k,\ell) &= \begin{cases}
0, & k=0, \\
Q_a(k,\ell+1), & k>0,
\end{cases} \\
U(k,\ell) &= \begin{cases}
1, & \ell=0, \\
Q_{1-a}(k+1,\ell), & \ell>0 \; .
\end{cases}
\end{split}
$$

With $g(q)=(x_2/x_1)\,q/(1-q)$ for $0\leq q<1$ and $g(1)=\infty$, an exact confidence interval for $\rho$ is

$$ \label{eq:poissexp-ratioci-interval}
C(k,\ell)=\left[g\big(L(k,\ell)\big),\,g\big(U(k,\ell)\big)\right] \; .
$$

As in the [exact binomial interval](/P/bin-ci), the interval is closed and its finite-sample coverage is at least $1-\alpha$. The lower limit is zero if $k=0$ and the upper limit is infinite if $\ell=0$. Thus $C(0,0)=[0,\infty]$ includes both endpoints of the extended parameter space.


**Proof:** Put $\mu_i=\lambda_i x_i$, $\mu=\mu_1+\mu_2$, $p=\mu_1/\mu$ and $N=Y_1+Y_2$. First suppose both rates are positive. For $0\leq k\leq n$, independence and the [Poisson probability mass function](/P/poiss-pmf) give

$$ \label{eq:poissexp-ratioci-factor}
\begin{split}
\mathrm{Pr}(Y_1=k,N=n)
&= \mathrm{Pr}(Y_1=k,Y_2=n-k) \\
&= e^{-\mu}\frac{\mu_1^k\mu_2^{n-k}}{k!(n-k)!} \\
&= \frac{e^{-\mu}\mu^n}{n!}\binom{n}{k}p^k(1-p)^{n-k} \; .
\end{split}
$$

Summing over $k$ gives $\mathrm{Pr}(N=n)=e^{-\mu}\mu^n/n!$ since the [binomial masses](/P/bin-pmf) sum to one. Dividing \eqref{eq:poissexp-ratioci-factor} by this positive probability gives the [conditional distribution](/D/dist-cond)

$$ \label{eq:poissexp-ratioci-bin}
Y_1 \mid N=n \sim \mathrm{Bin}(n,p), \qquad
p=\frac{\lambda_1 x_1}{\lambda_1 x_1+\lambda_2 x_2}, \quad n\geq 1 \; .
$$

If $\lambda_1=0$, then $Y_1=0$ and $N=Y_2$ almost surely. If $\lambda_2=0$, then $Y_1=N$ almost surely. Thus $N$ still has mean $\mu$ and a Poisson distribution, and \eqref{eq:poissexp-ratioci-bin} holds with $p=0$ and $p=1$, respectively.

For $n\geq 1$, $Y_2=n-Y_1$ given $N=n$. Hence \eqref{eq:poissexp-ratioci-limits} gives precisely the [Clopper–Pearson limits](/P/bin-ci) for $p$ with $n$ trials. Since $g'(q)=x_2/[x_1(1-q)^2]>0$ for $0<q<1$ and $g(q)$ tends to infinity as $q$ approaches one, $g$ is strictly increasing on $[0,1]$. For $\lambda_2>0$,

$$ \label{eq:poissexp-ratioci-transform}
g(p)=\frac{x_2}{x_1}\frac{\mu_1}{\mu_2}
=\frac{\lambda_1}{\lambda_2}=\rho \; .
$$

For $\lambda_2=0$ we have $g(p)=g(1)=\rho$. Thus, writing $C=C(Y_1,Y_2)$, for every $n\geq 1$,

$$ \label{eq:poissexp-ratioci-conditional}
\begin{split}
\mathrm{Pr}(\rho\in C\mid N=n)
&=\mathrm{Pr}\big(L(Y_1,Y_2)\leq p\leq U(Y_1,Y_2)\mid N=n\big) \\
&\geq 1-\alpha \; .
\end{split}
$$

When $N=0$, both counts vanish and coverage is one. The [law of total probability](/P/prob-tot) therefore gives

$$ \label{eq:poissexp-ratioci-coverage}
\begin{split}
\mathrm{Pr}(\rho\in C)
&=e^{-\mu}+\sum_{n=1}^{\infty}\mathrm{Pr}(N=n)\,\mathrm{Pr}(\rho\in C\mid N=n) \\
&\geq e^{-\mu}+(1-e^{-\mu})(1-\alpha) \\
&=1-\alpha+\alpha e^{-\mu}\geq 1-\alpha \; .
\end{split}
$$
