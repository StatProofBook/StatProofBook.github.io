---
layout: proof
mathjax: true
author: "Tendermain (AI-generated contribution by Codex)"
date: 2026-12-06
title: "Real power moments of the beta distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Beta distribution"
theorem: "Real power moments"
sources:
  - authors: "NIST Digital Library of Mathematical Functions"
    year: 2026
    title: "Euler's Beta Integral"
    in: "Chapter 5, Gamma Function"
    pages: "equation 5.12.1"
    url: "https://dlmf.nist.gov/5.12.E1"
proof_id: "P616"
shortcut: "beta-powmom"
username: "tendermainai-max"
---

**Theorem:** If $X$ has a [beta distribution](/P/beta-pdf) with shape parameters $a,b>0$, then for any real $r$ its power moment is

$$
\mathbb E[X^r]=
\begin{cases}
B(a+r,b)/B(a,b), & r>-a,\\
+\infty, & r\le -a .
\end{cases}
$$

**Proof:** The density is supported on $(0,1)$, so the real power is defined almost surely and its expectation is the nonnegative integral

$$
\frac{1}{B(a,b)}\int_0^1 x^{a+r-1}(1-x)^{b-1}\,\mathrm{d}x.
$$

On $(0,1/2)$ the factor $(1-x)^{b-1}$ is bounded above and below by positive constants. The integral on this half is therefore finite exactly when $a+r>0$. At equality it diverges logarithmically. On $(1/2,1)$ the factor $x^{a+r-1}$ is bounded and the remaining factor is integrable since $b>0$. In the finite case Euler's beta integral gives the stated ratio.

In particular, at $r=-1$ the gamma recurrence gives $\mathbb E[1/X]=(a+b-1)/(a-1)$ for $a>1$; for $0<a\le1$ this expectation diverges.
