---
layout: proof
mathjax: true

author: "LyrikCo"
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
    year: "????"
    title: "The Arcsine Distribution"
    in: "Probability, Mathematical Statistics, and Stochastic Processes"
    pages: "retrieved on 2026-12-01"
    url: "https://www.randomservices.org/random/special/Arcsine.html"

proof_id: "P593"
shortcut: "arcsin-momraw"
username: "saschascherpf-bot"
---


**Theorem:** Let $X$ have the standard arcsine distribution, i.e. the [beta distribution](/D/beta) with both shape parameters equal to $1/2$. Then, for every non-negative integer $k$, the expectation of $X^k$ is

$$ \label{eq:arcsin-moment}
\mathrm{E}(X^k) = 4^{-k}\binom{2k}{k} \; .
$$

For $k \geq 1$, this is the [raw moment](/D/mom-raw) of order $k$; for $k=0$, it is the zeroth moment.


**Proof:** The [probability density function of the arcsine distribution](/P/arcsin-pdf) is

$$ \label{eq:arcsin-pdf}
f_X(x) = 1/\left[ \pi\sqrt{x(1-x)} \right]
\quad \text{for} \quad
0 < x < 1
$$ 

and zero outside that interval. Since $0<X<1$ [almost surely](/D/almost-sure), $0 \leq X^k \leq 1$ for every $k \geq 0$, so the expectations in this theorem are finite. For $k=0$, both sides of \eqref{eq:arcsin-moment} equal $1$. For the rest of the proof, let $k \geq 1$.

In the expectation integral, set $x=\sin^2 u$. For $0<u<\pi/2$, both sine and cosine are positive, so $\sqrt{x(1-x)}=\sin u \cos u$ and $\mathrm{d}x=2\sin u \cos u\,\mathrm{d}u$. Apply this substitution first on closed subintervals strictly inside $(0,1)$. The transformed integrand $\sin^{2k} u$ extends continuously to $[0,\pi/2]$, so the endpoint limits give

$$ \label{eq:arcsin-integral}
\begin{split}
\mathrm{E}(X^k)
&= \int_0^1 \frac{x^k}{\pi\sqrt{x(1-x)}}\,\mathrm{d}x \\
&= \frac{2}{\pi} \int_0^{\pi/2} \sin^{2k} u \,\mathrm{d}u \\
&= \frac{2}{\pi} I_k \\ \text{with} \quad I_j
&= \int_0^{\pi/2} \sin^{2j} u \,\mathrm{d}u \quad \left( j \geq 0 \right) \; .
\end{split}
$$

For $k \geq 1$, integration by parts on $[0,\pi/2]$ is valid, because the functions involved are smooth there. Let $g(u)=\sin^{2k-1} u$ and $h'(u)=\sin u$, so $g'(u)=(2k-1)\sin^{2k-2} u \cos u$ and $h(u)=-\cos u$. The boundary term has value zero at each endpoint:

$$ \label{eq:arcsin-boundary}
\begin{split}
\left[-\sin^{2k-1} u \cos u\right]_0^{\pi/2}
&= -\sin^{2k-1}(\pi/2)\cos(\pi/2)
   + \sin^{2k-1}(0)\cos(0) \\
&= -(1)(0)+(0)(1)= 0 \; .
\end{split}
$$

At $u=0$, the second product is zero, because $2k-1 \geq 1$; at $u=\pi/2$, the first product is zero, because $\cos(\pi/2)=0$. Integration by parts and $\cos^2 u=1-\sin^2 u$ therefore give

$$ \label{eq:arcsin-parts}
\begin{split}
I_k &= \left[-\sin^{2k-1} u \cos u\right]_0^{\pi/2}
       +(2k-1)\int_0^{\pi/2}\sin^{2k-2} u \cos^2 u\,\mathrm{d}u \\
    &= (2k-1)\int_0^{\pi/2}\sin^{2k-2} u(1-\sin^2 u)\,\mathrm{d}u \\
    &= (2k-1)(I_{k-1}-I_k) \; .
\end{split}
$$

Rearranging this identity gives the recurrence

$$ \label{eq:arcsin-recurrence}
I_k = \frac{2k-1}{2k}I_{k-1} \quad \text{for} \quad k \geq 1 \; .
$$

The initial value is $I_0=\pi/2$. Iterating \eqref{eq:arcsin-recurrence} and substituting in \eqref{eq:arcsin-integral} yields

$$ \label{eq:arcsin-product}
\mathrm{E}(X^k) = \prod_{j=1}^{k} \frac{2j-1}{2j} \; .
$$

The even factors from $2$ through $2k$ multiply to $2^k k!$. Since $(2k)!$ is the product of those even factors and the odd factors from $1$ through $2k-1$, the odd factors multiply to $(2k)!/(2^k k!)$. Dividing the odd product by the even product in \eqref{eq:arcsin-product} gives

$$ \label{eq:arcsin-factorial}
\mathrm{E}(X^k) = \frac{(2k)!}{4^k(k!)^2}
                = 4^{-k}\binom{2k}{k}
$$

which proves \eqref{eq:arcsin-moment}.