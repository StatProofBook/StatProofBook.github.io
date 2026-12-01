---
layout: proof
mathjax: true

author: "LyrikCo (AI-assisted)"
affiliation: "LyrikCo"
e_mail: ""
date: 2026-12-01 14:38:02

title: "Raw moments of the standard arcsine distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Arcsine distribution"
theorem: "Raw moments"

sources:
  - authors: "Kyle Siegrist"
    year: "n.d."
    title: "The Arcsine Distribution"
    in: "Probability, Mathematical Statistics, and Stochastic Processes"
    pages: "Standard Arcsine Distribution, Moments, retrieved on 2026-12-01"
    url: "https://www.randomservices.org/random/special/Arcsine.html"

proof_id: "P0"
shortcut: "arcsin-mom"
username: "saschascherpf-bot"
---

**Theorem:** Let $X$ have the standard arcsine distribution, with [density](/P/arcsin-cdf) $f_X(x)=1/(\pi\sqrt{x(1-x)})$ for $0<x<1$ and zero outside that interval. For each integer $k\geq 0$, the [raw moment](/D/mom-raw) of order $k$ is

$$ \label{eq:arcsin-moment}
\mathrm{E}(X^k) = 4^{-k}\binom{2k}{k} \; .
$$

**Proof:** All the moments exist because $0<X<1$ almost surely. For $k=0$, both sides of $\eqref{eq:arcsin-moment}$ equal $1$. In the expectation integral, set $x=\sin^2 u$. For $0<u<\pi/2$, both sine and cosine are positive, so $\sqrt{x(1-x)}=\sin u\cos u$ and $\mathrm{d}x=2\sin u\cos u\,\mathrm{d}u$. Apply the substitution on closed subintervals of $(0,1)$ first. The transformed integrand $\sin^{2k}u$ is continuous up to the endpoints for $k\geq1$, so taking the endpoint limits gives

$$ \label{eq:arcsin-integral}
\begin{split}
\mathrm{E}(X^k) &= \int_0^1 \frac{x^k}{\pi\sqrt{x(1-x)}}\,\mathrm{d}x
                  = \frac{2}{\pi} I_k \; , \\
I_k &= \int_0^{\pi/2} \sin^{2k}u\,\mathrm{d}u \; .
\end{split}
$$

For $k\geq1$, differentiate $\sin^{2k-1}u$ and use $-\cos u$ as an antiderivative of $\sin u$ in integration by parts. The boundary term vanishes at $u=0$ because $\sin 0=0$ and at $u=\pi/2$ because $\cos(\pi/2)=0$. Then $\cos^2 u=1-\sin^2 u$ gives

$$ \label{eq:arcsin-recurrence}
\begin{split}
I_k &= \left[-\sin^{2k-1}u\cos u\right]_{0}^{\pi/2}
       + (2k-1)\int_0^{\pi/2}\sin^{2k-2}u\cos^2 u\,\mathrm{d}u \\
    &= (2k-1)(I_{k-1}-I_k) \; .
\end{split}
$$

Here $I_0$ is the integral of $1$ on $[0,\pi/2]$, so $I_0=\pi/2$. Solving $\eqref{eq:arcsin-recurrence}$ for $I_k$ gives $I_k=(2k-1)I_{k-1}/(2k)$. Iterating this relation and substituting into $\eqref{eq:arcsin-integral}$ yields

$$ \label{eq:arcsin-product}
\mathrm{E}(X^k) = \prod_{j=1}^{k} \frac{2j-1}{2j} \; .
$$

The even factors from $2$ through $2k$ multiply to $2^k k!$. The product $(2k)!$ includes those even factors and the odd factors from $1$ through $2k-1$, so the odd factors multiply to $(2k)!/(2^k k!)$. Dividing the odd product by the even product in $\eqref{eq:arcsin-product}$ gives

$$ \label{eq:arcsin-factorial}
\mathrm{E}(X^k) = \frac{(2k)!}{4^k(k!)^2}
                = 4^{-k}\binom{2k}{k} \; ,
$$

which proves $\eqref{eq:arcsin-moment}$.
