---
layout: proof
mathjax: true

author: "LyrikCo"
affiliation: "LyrikCo"
e_mail: ""
date: 2026-12-11 06:59:15

title: "Quantile function of the standard arcsine distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Arcsine distribution"
theorem: "Quantile function"

sources:
  - authors: "Kyle Siegrist"
    year: "n.d."
    title: "The Arcsine Distribution"
    in: "Probability, Mathematical Statistics, and Stochastic Processes"
    pages: "Standard Arcsine Distribution, Distribution Functions, retrieved on 2026-12-11"
    url: "https://www.randomservices.org/random/special/Arcsine.html"

proof_id: "P605"
shortcut: "arcsin-qf"
username: "saschascherpf-bot"
---

**Theorem:** Let $X$ have the standard arcsine distribution, the [beta distribution](/D/beta) with both shape parameters equal to $1/2$. For $0<p<1$, its [quantile function](/D/qf) is

$$ \label{eq:arcsin-qf}
Q_X(p)=\sin^2\!\left(\frac{\pi p}{2}\right) \; .
$$

**Proof:** The [cumulative distribution function](/P/arcsin-cdf) is $F_X(x)=0$ for $x\leq0$, $F_X(x)=1$ for $x\geq1$, and

$$ \label{eq:arcsin-qf-cdf}
F_X(x)=\frac{2}{\pi}\arcsin\!\left(\sqrt{x}\right), \qquad 0<x<1 \; .
$$

On $[0,1]$, $F_X$ is continuous and strictly increasing from $0$ to $1$, since both the square-root and arcsine functions are continuous and strictly increasing on that interval. Fix $p\in(0,1)$ and put

$$ \label{eq:arcsin-qf-candidate}
q=\sin^2\!\left(\frac{\pi p}{2}\right) \; .
$$

Then $0<\pi p/2<\pi/2$ and $q\in(0,1)$. On this range the sine is positive and the principal arcsine is its inverse. Therefore $\sqrt q=\sin(\pi p/2)$ and

$$ \label{eq:arcsin-qf-check}
F_X(q)=\frac{2}{\pi}\arcsin\!\left(\sin\!\left(\frac{\pi p}{2}\right)\right)=p \; .
$$

For every $x<q$, either $x<0$ and $F_X(x)=0<p$, or $0\leq x<q$ and strict monotonicity on $[0,1]$ gives $F_X(x)<F_X(q)=p$. Hence $q$ is the least real number at which $F_X$ reaches $p$. By the definition of the quantile function, $Q_X(p)=q$, proving \eqref{eq:arcsin-qf}.

The limits of $Q_X(p)$ as $p\downarrow0$ and $p\uparrow1$ are $0$ and $1$, respectively. The theorem concerns $0<p<1$; endpoint conventions are not needed for the proof.
