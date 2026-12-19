---
layout: proof
mathjax: true
author: "thejamesmack666-arch"
username: "thejamesmack666-arch"
date: 2026-12-19 17:25:00
title: "Comparison probability for two independent ex-Gaussian random variables"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "ex-Gaussian distribution"
theorem: "Comparison probability"
sources:
  - authors: "Thomas J. Faulkenberry"
    year: 2023
    title: "Definition of the ex-Gaussian distribution"
    in: "The Book of Statistical Proofs"
    url: "https://statproofbook.github.io/D/exg.html"
proof_id: "P597"
shortcut: "exg-comp"
---

**Theorem:** Let $X_1,X_2$ be independent [ex-Gaussian random variables](/D/exg) with normal means $\mu_i$, normal standard deviations $\sigma_i>0$ and exponential rates $\lambda_i>0$. Put $s=\sqrt{\sigma_1^2+\sigma_2^2}$, $z=(\mu_2-\mu_1)/s$ and $a_i=s\lambda_i$. With $\Phi$ the standard normal distribution function, define $H(a,t)=\exp(a^2/2-at)\Phi(t-a)$. Then

$$ \label{eq:exg-comp}
\Pr(X_1\leq X_2)=\Phi(z)+
\frac{\lambda_1 H(a_2,-z)-\lambda_2 H(a_1,z)}{\lambda_1+\lambda_2}.
$$

**Proof:** Take mutually independent normal and exponential components $A_i,B_i$ with $X_i=A_i+B_i$. Let $D=B_1-B_2$ and $G=(A_2-A_1)/s$. Then $G$ is normal with mean $z$ and unit variance, independent of $D$. We seek $\Pr(D\leq sG)$.

For $d\geq 0$, conditioning on $B_2$ gives

$$ \label{eq:exg-comp-tail}
\Pr(D>d)=\int_0^\infty e^{-\lambda_1(d+b)}\lambda_2 e^{-\lambda_2 b}\,\mathrm db
=\frac{\lambda_2}{\lambda_1+\lambda_2}e^{-\lambda_1 d}.
$$

Interchanging indices gives the opposite tail. Since $D$ is continuous, writing $L=\lambda_1+\lambda_2$ yields

$$ \label{eq:exg-comp-cases}
\Pr(D\leq sg)=
\begin{cases}
1-(\lambda_2/L)e^{-a_1g}, & g\geq 0,\\
(\lambda_1/L)e^{a_2g}, & g<0.
\end{cases}
$$

For the standard normal density $\phi$, completing the square gives
$e^{-au}\phi(u-t)=e^{a^2/2-at}\phi(u-t+a)$. Hence

$$ \label{eq:exg-comp-integral}
\int_0^\infty e^{-au}\phi(u-t)\,\mathrm du
=e^{a^2/2-at}\Phi(t-a)=H(a,t).
$$

Averaging the two cases over $G$, the constant term contributes $\Pr(G\geq 0)=\Phi(z)$. The positive half-line gives the correction $-(\lambda_2/L)H(a_1,z)$. Substituting $u=-g$ on the negative half-line gives $(\lambda_1/L)H(a_2,-z)$, proving $\eqref{eq:exg-comp}$.
