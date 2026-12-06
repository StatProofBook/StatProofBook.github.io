---
layout: proof
mathjax: true

author: "Tendermain (AI-generated contribution by Codex)"
date: 2026-12-06 16:05:00
title: "Differential entropy of the beta distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Beta distribution"
theorem: "Differential entropy"
sources:
  - authors: "NIST Digital Library of Mathematical Functions"
    year: 2026
    title: "Beta Function"
    in: "Version 1.2.8, Chapter 5, Gamma Function"
    pages: "equation 5.12.1, accessed 2026-12-06"
    url: "https://dlmf.nist.gov/5.12.E1"
  - authors: "Wikipedia contributors"
    year: 2026
    title: "Beta distribution"
    in: "Wikipedia"
    pages: "section on information quantities, accessed 2026-12-06"
    url: "https://en.wikipedia.org/wiki/Beta_distribution#Information_quantities_(entropy)"
proof_id: "P614"
shortcut: "beta-dent"
username: "tendermainai-max"
---

**Theorem:** If $X$ has a [beta distribution](/P/beta-pdf) with shape parameters $a,b>0$, then its differential entropy in nats is

$$ \label{eq:beta-dent}
h(X)=\ln B(a,b)-(a-1)\psi(a)-(b-1)\psi(b)+(a+b-2)\psi(a+b),
$$

where $B$ denotes the beta function and $\psi=(\ln\Gamma)'$.

**Proof:** Write $w(x)=x^{a-1}(1-x)^{b-1}$ for $0<x<1$. Euler's beta integral gives

$$
\int_0^1 w(x)\,\mathrm dx=B(a,b)=\frac{\Gamma(a)\Gamma(b)}{\Gamma(a+b)}.
$$

Differentiating its logarithm with respect to each shape parameter yields

$$
\begin{aligned}
\mathbb E[\ln X]&=\partial_a\ln B(a,b)=\psi(a)-\psi(a+b),\\
\mathbb E[\ln(1-X)]&=\partial_b\ln B(a,b)=\psi(b)-\psi(a+b).
\end{aligned}
$$

Indeed, differentiating the integrand multiplies it by $\ln x$ or $\ln(1-x)$, respectively. In a neighborhood of $(a,b)$ the absolute values of both derivatives are bounded by

$$
x^{a/2-1}(1-x)^{b/2-1}\bigl(|\ln x|+|\ln(1-x)|\bigr).
$$

This bound is integrable: on each half of the unit interval only one endpoint can be singular, and $\int_0^1 t^{c-1}|\ln t|\,\mathrm dt=1/c^2$ for $c>0$. Thus differentiation under the integral is valid and both logarithmic moments are absolutely finite.

The density is $f=w/B(a,b)$. Taking the negative expectation of its logarithm gives

$$
h(X)=\ln B(a,b)-(a-1)\mathbb E[\ln X]-(b-1)\mathbb E[\ln(1-X)].
$$

Substitution of the two moments gives $\eqref{eq:beta-dent}$.
