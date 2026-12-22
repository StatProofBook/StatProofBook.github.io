---
layout: proof
mathjax: true

author: "Haru"
date: 2026-12-09 10:20:00

title: "Total variation distance between two exponential distributions"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Exponential distribution"
theorem: "Total variation distance"
sources:

proof_id: "P617"
shortcut: "exp-tv"
username: "choyoworks"
---

**Theorem:** Let $P_\lambda$ and $P_\mu$ be [exponential laws](/D/exp) with positive rates $\lambda$ and $\mu$. Define $d_{\mathrm{TV}}(P,Q)=\sup_A|P(A)-Q(A)|$, with the supremum over measurable sets. If $\lambda=\mu$, then $d_{\mathrm{TV}}=0$. Otherwise, writing $r=\max(\lambda,\mu)/\min(\lambda,\mu)>1$, we have
$$
  d_{\mathrm{TV}}(P_\lambda,P_\mu)
   = (1-r^{-1})\,r^{-1/(r-1)}.
$$
The supremum is attained by the interval from zero to the unique density crossing, or by its complement.

**Proof:**

By symmetry assume $0<\lambda<\mu$. On $[0,\infty)$, the ratio of the two densities, in the order $\mu,\lambda$, is
$$
  \frac{\mu e^{-\mu x}}{\lambda e^{-\lambda x}}
   = r e^{-(\mu-\lambda)x}.
$$
It decreases through one at $a=\log(r)/(\mu-\lambda)>0$. Thus $p_\mu-p_\lambda$ is nonnegative on $[0,a]$ and nonpositive on $(a,\infty)$. Both densities vanish on the negative half-line.

Set $B=[0,a]$ and $h=p_\mu-p_\lambda$. For every measurable $A$,
$$
\begin{aligned}
P_\mu(A)-P_\lambda(A)
 &= \int_{A\cap B}h(x)\,\mathrm{d}x
    +\int_{A\setminus B}h(x)\,\mathrm{d}x \\
 &\leq \int_B h(x)\,\mathrm{d}x .
\end{aligned}
$$
The second integral is nonpositive, and the first integrates a nonnegative function over a subset of $B$. Also,
$$
P_\lambda(A)-P_\mu(A)
  =P_\mu(A^c)-P_\lambda(A^c)
  \leq \int_B h(x)\,\mathrm{d}x ,
$$
since both probability measures assign mass one to the entire line. Hence the same bound holds for the absolute difference. At $A=B$ the first inequality is an equality, so the bound is the total variation distance.

Now integrate both densities on $B$:
$$
\begin{aligned}
d_{\mathrm{TV}}(P_\lambda,P_\mu)
 &=\int_0^a \bigl(\mu e^{-\mu x}-\lambda e^{-\lambda x}\bigr)\,\mathrm{d}x \\
 &=\left[-e^{-\mu x}+e^{-\lambda x}\right]_{x=0}^{x=a} \\
 &= e^{-\lambda a}-e^{-\mu a} \\
 &= e^{-\lambda a}\bigl(1-e^{-(\mu-\lambda)a}\bigr) .
\end{aligned}
$$
From $\mu=\lambda r$ we have $\mu-\lambda=\lambda(r-1)$. Therefore
$$
e^{-\lambda a}
 = \exp\!\left(-\frac{\log r}{r-1}\right)=r^{-1/(r-1)},
\qquad
e^{-(\mu-\lambda)a}=e^{-\log r}=r^{-1}.
$$
Substitution gives the formula. When the rates are equal, the two probability measures agree on every measurable set, so the total variation distance is zero.
