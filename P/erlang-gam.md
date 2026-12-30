---
layout: proof
mathjax: true

author: "apolmig"
affiliation: ""
e_mail: ""
date: 2026-11-30 05:42:00

title: "The Erlang distribution is a gamma distribution with integer shape"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Erlang distribution"
theorem: "Special case of gamma distribution"

sources:
  - authors: "Robert G. Gallager"
    year: 2011
    title: "Poisson Processes"
    in: "Discrete Stochastic Processes, MIT OpenCourseWare"
    pages: "ch. 2, section 2.2.2, eq. 2.13"
    url: "https://ocw.mit.edu/courses/6-262-discrete-stochastic-processes-spring-2011/3a19ce0e02d0008877351bfa24f3716a_MIT6_262S11_chap02.pdf"

proof_id: "P606"
shortcut: "erlang-gam"
username: "apolmig"
---


**Theorem:** If $T_k$ has the [Erlang distribution](/D/erlang) with positive integer order $k$ and rate $\lambda>0$, then $T_k$ has the [gamma distribution](/D/gam) with shape $k$ and rate $\lambda$.


**Proof:** Realize $T_k$ as the time of the $k$-th arrival in a homogeneous Poisson process of rate $\lambda$. The count $N(t)$ by time $t>0$ has the [Poisson distribution](/D/poiss) with mean $\lambda t$. Waiting longer than $t$ for the $k$-th arrival means that at most $k-1$ arrivals occurred by $t$. The [Poisson mass function](/P/poiss-pmf) therefore gives

$$ \label{eq:erlang-survival}
\mathrm{Pr}(T_k>t)=\mathrm{Pr}(N(t)\leq k-1)=e^{-\lambda t}\sum_{j=0}^{k-1}\frac{(\lambda t)^j}{j!}.
$$

Put $u=\lambda t$ and $S(u)=e^{-u}\sum_{j=0}^{k-1}u^j/j!$. Apply the product rule, cancel $j$ against $j!$ in the derivative of the sum and shift the index to $l=j-1$,

$$ \label{eq:erlang-gam-derivative}
\begin{split}
S^{\prime}(u)
&=-e^{-u}\sum_{j=0}^{k-1}\frac{u^j}{j!}
+e^{-u}\sum_{j=1}^{k-1}\frac{j u^{j-1}}{j!}\\
&=e^{-u}\left[-\sum_{j=0}^{k-1}\frac{u^j}{j!}
+\sum_{j=1}^{k-1}\frac{u^{j-1}}{(j-1)!}\right]\\
&=e^{-u}\left[-\sum_{j=0}^{k-1}\frac{u^j}{j!}
+\sum_{l=0}^{k-2}\frac{u^l}{l!}\right]\\
&=-e^{-u}\frac{u^{k-1}}{(k-1)!}.
\end{split}
$$

All terms of degree below $k-1$ cancel. For $k=1$ the second sum is empty. Since $\mathrm{d}u/\mathrm{d}t=\lambda$, the density on $t>0$ is

$$ \label{eq:erlang-gam-density}
\begin{split}
f_{T_k}(t)&=\frac{\mathrm{d}}{\mathrm{d}t}[1-S(\lambda t)]\\
&=-\lambda S^{\prime}(\lambda t)
=\lambda e^{-\lambda t}\frac{(\lambda t)^{k-1}}{(k-1)!}\\
&=\frac{\lambda^k}{\Gamma(k)}t^{k-1}\exp[-\lambda t].
\end{split}
$$

Using $\Gamma(k)=(k-1)!$, we recognize the [gamma density](/P/gam-pdf) with shape $k$ and rate $\lambda$. At $k=1$ it reduces to the [exponential density](/P/exp-pdf).
