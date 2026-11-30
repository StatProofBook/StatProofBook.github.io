---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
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

proof_id: "P594"
shortcut: "erlang-gam"
username: "apolmig"
---


**Theorem:** If $T_k$ has the [Erlang distribution](/D/erlang) with positive integer order $k$ and rate $\lambda>0$, then $T_k$ has the [gamma distribution](/D/gam) with shape $k$ and rate $\lambda$.

**Proof:** Realize $T_k$ as the time of the $k$-th arrival in a homogeneous Poisson process of rate $\lambda$. The count $N(t)$ by time $t>0$ has the [Poisson distribution](/D/poiss) with mean $\lambda t$. Waiting longer than $t$ for the $k$-th arrival means that at most $k-1$ arrivals occurred by $t$. The [Poisson mass function](/P/poiss-pmf) therefore gives

$$ \label{eq:erlang-survival}
\Pr(T_k>t)=\Pr(N(t)\leq k-1)=e^{-\lambda t}\sum_{j=0}^{k-1}\frac{(\lambda t)^j}{j!}.
$$

Set $u=\lambda t$. Differentiating the finite sum in \eqref{eq:erlang-survival} gives the same sum with the last term removed. Thus

$$ \label{eq:erlang-gam-derivative}
\frac{\mathrm d}{\mathrm du}\left(e^{-u}\sum_{j=0}^{k-1}\frac{u^j}{j!}\right)
=e^{-u}\left(\sum_{j=0}^{k-2}\frac{u^j}{j!}-\sum_{j=0}^{k-1}\frac{u^j}{j!}\right)
=-e^{-u}\frac{u^{k-1}}{(k-1)!},
$$

where the first sum is empty if $k=1$. By the chain rule, the negative derivative of the survival probability with respect to $t$ is

$$ \label{eq:erlang-gam-density}
f_{T_k}(t)=\frac{\lambda^k}{(k-1)!}\,t^{k-1}e^{-\lambda t},\qquad t>0 .
$$

Since $\Gamma(k)=(k-1)!$, this is the [gamma density](/P/gam-pdf) with shape $k$ and rate $\lambda$. At $k=1$ it is the [exponential density](/P/exp-pdf).
