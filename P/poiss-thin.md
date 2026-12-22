---
layout: proof
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-22 22:00:00

title: "Independent splitting of the Poisson distribution"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Poisson distribution"
theorem: "Independent splitting"

sources:
  - authors: "H. Pishro-Nik"
    year: 2014
    title: "Introduction to Probability, Statistics, and Random Processes"
    in: "Kappa Research LLC, Section 11.1.3"
    url: "https://www.probabilitycourse.com/chapter11/11_1_3_merging_and_splitting_poisson_processes.php"

proof_id: "P599"
shortcut: "poiss-thin"
username: "916daigo"
---


**Theorem:** Let $N$ have a [Poisson distribution](/D/poiss) with parameter $\lambda>0$. Given $N=n$, let $A$ have a [binomial distribution](/D/bin) with $n$ trials and fixed success probability $0<p<1$. Set $B=N-A$. Then $A$ and $B$ are [independent](/D/ind), with

$$ \label{eq:poiss-thin}
A\sim\mathrm{Poiss}(\lambda p), \qquad
B\sim\mathrm{Poiss}(\lambda(1-p)) \; .
$$

**Proof:** Fix non-negative integers $a,b$. The events $\{A=a,B=b\}$ and $\{N=a+b,A=a\}$ coincide. Using the [Poisson](/P/poiss-pmf) and [binomial](/P/bin-pmf) mass functions, we obtain

$$ \label{eq:poiss-thin-joint}
\begin{aligned}
\mathrm{Pr}(A=a,B=b)
&=\mathrm{Pr}(N=a+b)\,\mathrm{Pr}(A=a\mid N=a+b)\\
&=e^{-\lambda}\frac{\lambda^{a+b}}{(a+b)!}
  \binom{a+b}{a}p^a(1-p)^b\\
&=\left(e^{-\lambda p}\frac{(\lambda p)^a}{a!}\right)
  \left(e^{-\lambda(1-p)}\frac{(\lambda(1-p))^b}{b!}\right) \; .
\end{aligned}
$$

Each parenthesis sums to one over its own index. Summing over $b$ therefore gives the first factor as the marginal mass of $A$, and summing over $a$ gives the second as the marginal mass of $B$. The joint mass is their product, proving independence.

At the endpoints the pairs are $(0,N)$ for $p=0$ and $(N,0)$ for $p=1$. Independence still holds because one component is constant.

The [conditional allocation theorem](/P/poissexp-condtot) gives the reverse calculation for positive rates. Here the total and the conditional allocation are specified first. Independence holds before conditioning on the total.
