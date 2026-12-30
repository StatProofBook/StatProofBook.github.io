---
layout: proof
mathjax: true

author: "Artemis Data Desk (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-13 03:56:32

title: "Characterization of the Poisson distribution by independent thinning"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Poisson distribution"
theorem: "Characterization by independent thinning"

sources:
  - authors: "Mukherjee, Soumendu Sundar"
    year: 2021
    title: "Some Characterization Results on Classical and Free Poisson Thinning"
    in: "arXiv:2101.04105"
    url: "https://arxiv.org/abs/2101.04105"

proof_id: "P646"
shortcut: "poiss-thin"
username: "theyounganimation-rgb"
---


**Theorem:** Let $N$ take values in $\mathbb{N}_0$ with $\mathrm{Pr}(N>0)>0$. Given $N=n$, retain each of the $n$ items independently with the same probability $0<p<1$. Let $R$ count retained items and $D=N-R$ discarded items. Then $R$ and $D$ are [independent](/D/ind) if and only if $N$ is [Poisson distributed](/D/poiss). For $N\sim\mathrm{Poiss}(\lambda)$ the two rates are $p\lambda$ and $(1-p)\lambda$.

**Proof:** Write $a_n=\mathrm{Pr}(N=n)$ and $q=1-p$. By the [binomial mass function](/P/bin-pmf), for $r,d\in\mathbb{N}_0$,

$$ \label{eq:poiss-thin-joint}
\mathrm{Pr}(R=r,D=d)=a_{r+d}\frac{(r+d)!}{r!d!}p^r q^d \; .
$$

If $a_n=e^{-\lambda}\lambda^n/n!$, substitution yields

$$ \label{eq:poiss-thin-factor}
\mathrm{Pr}(R=r,D=d)=\frac{e^{-p\lambda}(p\lambda)^r}{r!}\frac{e^{-q\lambda}(q\lambda)^d}{d!} \; .
$$

Each factor is a normalized [Poisson mass function](/P/poiss-pmf), giving the forward assertion.

Conversely suppose the two counts are independent. The probabilities of retaining none and discarding none are respectively $\mathrm{E}(q^N)>0$ and $\mathrm{E}(p^N)>0$. Their product is $a_0$, hence $a_0>0$. Independence also makes the product of opposite corners in any rectangle of the joint mass table equal. Use rows $r,0$ and columns $1,0$:

$$ \label{eq:poiss-thin-corners}
\mathrm{Pr}(R=r,D=1)a_0=\mathrm{Pr}(R=r,D=0)\mathrm{Pr}(R=0,D=1) \; .
$$

By \eqref{eq:poiss-thin-joint} this reduces, after cancelling $p^rq>0$, to $(r+1)a_{r+1}a_0=a_ra_1$. Setting $\lambda=a_1/a_0$ and iterating gives $a_r=a_0\lambda^r/r!$. If $\lambda=0$, all mass is at zero, contrary to the assumption. Summing over $r$ gives $1=a_0e^\lambda$, proving the Poisson law.
