---
layout: proof
mathjax: true
author: "thejamesmack666-arch"
username: "thejamesmack666-arch"
date: 2026-12-19 17:25:00
title: "Conditional distribution of the exponential component of an ex-Gaussian random variable"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "ex-Gaussian distribution"
theorem: "Conditional distribution of the exponential component"
sources:
  - authors: "Thomas J. Faulkenberry"
    year: 2023
    title: "Definition of the ex-Gaussian distribution"
    in: "The Book of Statistical Proofs"
    url: "https://statproofbook.github.io/D/exg.html"
proof_id: "P596"
shortcut: "exg-cond"
---

**Theorem:** In the [ex-Gaussian model](/D/exg), let $X=A+B$, where $A$ is normal with mean $\mu$ and variance $\sigma^2>0$, and $B$ is independent of $A$ and exponential with rate $\lambda>0$. For $x\in\mathbb R$ set $m=x-\mu-\lambda\sigma^2$. Write $\phi$ and $\Phi$ for the standard normal density and distribution function. Then the conditional density of $B$ given $X=x$ is

$$ \label{eq:exg-cond}
f_{B\mid X}(b\mid x)=
\begin{cases}
\dfrac{\phi((b-m)/\sigma)}{\sigma\Phi(m/\sigma)}, & b\geq 0,\\
0, & b<0.
\end{cases}
$$

Thus the conditional law is normal with location $m$ and scale $\sigma$, truncated below at zero.

**Proof:** The inverse transformation from $(B,X)$ to $(A,B)$ is $(b,x)\mapsto(x-b,b)$ and has absolute Jacobian determinant one. By independence, for $b\geq 0$,

$$ \label{eq:exg-cond-joint}
f_{B,X}(b,x)=\frac{\lambda}{\sigma\sqrt{2\pi}}
\exp\left(-\lambda b-\frac{(x-\mu-b)^2}{2\sigma^2}\right).
$$

Completing the square in $b$ gives

$$ \label{eq:exg-cond-square}
-\lambda b-\frac{(x-\mu-b)^2}{2\sigma^2}
=-\frac{(b-m)^2}{2\sigma^2}-\lambda(x-\mu)+\frac{\lambda^2\sigma^2}{2}.
$$

The last two terms depend only on $x$ and the parameters. Dividing the joint density by its integral over $b$ therefore cancels their exponential factor as well as $\lambda$. The remaining normalizing integral is

$$ \label{eq:exg-cond-norm}
\int_0^\infty \frac{1}{\sigma}\phi\left(\frac{b-m}{\sigma}\right)\,\mathrm db
=1-\Phi(-m/\sigma)=\Phi(m/\sigma)>0.
$$

The joint density vanishes for $b<0$, which completes the proof of $\eqref{eq:exg-cond}$.
