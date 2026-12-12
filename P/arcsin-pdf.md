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

**Proof:** By the [definition](/D/arcsin), we can write $X=a+(b-a)U$ in distribution, where $U$ has the standard arcsine distribution. For $a<x<b$, set $v=(x-a)/(b-a)$. Since $b-a>0$, the event $a+(b-a)U\le x$ is exactly the event $U\le v$. The [standard arcsine distribution function](/P/arcsin-cdf) therefore gives

$$ \label{eq:arcsin-scaled-cdf}
F_X(x)=F_U(v)=\frac{2}{\pi}\arcsin\sqrt{v}.
$$

Differentiate on the open interval. The derivative of $\arcsin z$ is $1/\sqrt{1-z^2}$ and $\mathrm{d}v/\mathrm{d}x=1/(b-a)$. Applying the chain rule to each of the three functions gives

$$ \label{eq:arcsin-scale}
\frac{\mathrm{d}F_X}{\mathrm{d}x}
=\frac{2}{\pi}\frac{1}{\sqrt{1-v}}\frac{1}{2\sqrt{v}}\frac{1}{b-a}
=\frac{1}{\pi\sqrt{(x-a)(b-x)}}.
$$

For the last equality, use $(b-a)^2 v(1-v)=(x-a)(b-x)$. The distribution function is constant outside $[a,b]$. Its interior limits are $0$ at $a$ and $1$ at $b$, so there is no jump, and hence no point mass, at either endpoint. Integrating the displayed derivative over interior subintervals and taking the endpoint limits recovers the entire distribution function. The density can therefore be set to zero at the two endpoints, as in \eqref{eq:arcsin-pdf}.

<!-- The supplementary Lean proof starts from Beta(1/2,1/2) and checks the density as an equality of measures. Source, axiom audit, and reproduction instructions: https://github.com/kaito41418-ux/StatProofBook.github.io/tree/164a70bf72f80782683602469efa167038065f7e/verification/arcsine -->
