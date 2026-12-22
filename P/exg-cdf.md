---
layout: proof
mathjax: true
author: "thejamesmack666-arch"
username: "thejamesmack666-arch"
date: 2026-12-19 15:40:00
title: "Cumulative distribution function of the ex-Gaussian distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "ex-Gaussian distribution"
theorem: "Cumulative distribution function"
sources:
  - authors: "Thomas J. Faulkenberry"
    year: 2023
    title: "Definition of the ex-Gaussian distribution"
    in: "The Book of Statistical Proofs"
    url: "https://statproofbook.github.io/D/exg.html"
proof_id: "P594"
shortcut: "exg-cdf"
---

**Theorem:** Let $X$ have an [ex-Gaussian distribution](/D/exg) with location $\mu \in \mathbb{R}$, Gaussian standard deviation $\sigma>0$ and exponential rate $\lambda>0$. For $x \in \mathbb{R}$, put $z=(x-\mu)/\sigma$ and $a=\lambda\sigma$. With $\Phi$ the standard normal cumulative distribution function,

$$ \label{eq:exg-cdf}
F_X(x)=\Phi(z)-\exp(a^2/2-az)\,\Phi(z-a).
$$

**Proof:** Write $X=\mu+\sigma Z+B$ with $Z$ standard normal and $B$ independent of $Z$ and exponentially distributed with rate $\lambda$. Conditional on $Z=u$, the event $X\leq x$ requires $B\leq\sigma(z-u)$. Its conditional probability vanishes for $u>z$. Integrating over the remaining values with standard normal density $\phi$ gives

$$ \label{eq:exg-cdf-int}
\begin{aligned}
F_X(x)&=\int_{-\infty}^z \left(1-\exp[-a(z-u)]\right)\phi(u)\,\mathrm{d}u\\
&=\Phi(z)-\exp(-az)\int_{-\infty}^z \exp(au)\phi(u)\,\mathrm{d}u.
\end{aligned}
$$

Completing the square yields

$$ \label{eq:exg-cdf-shift}
\exp(au)\phi(u)=\frac{\exp(a^2/2)}{\sqrt{2\pi}}\exp\left(-\frac{(u-a)^2}{2}\right)
=\exp(a^2/2)\phi(u-a).
$$

The last integral in $\eqref{eq:exg-cdf-int}$ therefore equals $\exp(a^2/2)\Phi(z-a)$, proving $\eqref{eq:exg-cdf}$.
