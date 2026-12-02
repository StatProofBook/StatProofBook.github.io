---
layout: proof
mathjax: true

author: "kaito41418-ux (AI-assisted)"
affiliation: ""
e_mail: ""
date: 2026-12-02 09:42:01

title: "Probability density function of the arcsine distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Arcsine distribution"
theorem: "Probability density function"

sources:
  - authors: "Kyle Siegrist"
    year: "n.d."
    title: "The Arcsine Distribution"
    in: "Probability, Mathematical Statistics, and Stochastic Processes"
    pages: "retrieved on 2026-12-02"
    url: "https://www.randomservices.org/random/special/Arcsine.html"

proof_id: "P610"
shortcut: "arcsin-pdf"
username: "kaito41418-ux"
---

**Theorem:** Let $X$ have the [arcsine distribution](/D/arcsin) on $[a,b]$, where $a<b$. A version of its [probability density function](/D/pdf) is

$$ \label{eq:arcsin-pdf}
f_X(x)=
\begin{cases}
\dfrac{1}{\pi\sqrt{(x-a)(b-x)}} & a<x<b,\\[6pt]
0 & \text{otherwise}.
\end{cases}
$$

In particular, the standard density is $1/(\pi\sqrt{x(1-x)})$ for $0<x<1$.

**Proof:** Let $\Theta$ be uniform on $(0,\pi)$ and set $V=(1-\cos\Theta)/2$. The map from angle to $v$ increases strictly from $0$ to $1$. Its derivative at the angle corresponding to $v$ is

$$ \label{eq:arcsin-jacobian}
\frac{\sin\Theta}{2}
= \frac{\sqrt{1-(1-2v)^2}}{2}
= \sqrt{v(1-v)}.
$$

Changing variables in the uniform probability element $\mathrm{d}\theta/\pi$ therefore gives $V$ the density $1/(\pi\sqrt{v(1-v)})$ on $(0,1)$. This integrates to one because it is the image of the full uniform probability measure. It has the same kernel as the [beta density](/P/beta-pdf) with shape parameters $1/2,1/2$, so the two normalized densities agree. Thus $V$ has the standard arcsine distribution.

Now $X$ has the same distribution as $a+(b-a)V$. For $a<x<b$ put $v=(x-a)/(b-a)$. Since $b-a>0$, the density becomes

$$ \label{eq:arcsin-scale}
\frac{f_V(v)}{b-a}
=\frac{1}{\pi(b-a)\sqrt{\dfrac{x-a}{b-a}\dfrac{b-x}{b-a}}}
=\frac{1}{\pi\sqrt{(x-a)(b-x)}}.
$$

There is no mass outside the interval or at either endpoint: hitting an endpoint would require one particular angle, which has probability zero. Assigning the density value zero at both endpoints gives \eqref{eq:arcsin-pdf}.
