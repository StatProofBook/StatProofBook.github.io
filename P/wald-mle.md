---
layout: proof
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-14 06:59:20

title: "Maximum likelihood estimation for the Wald distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Wald distribution"
theorem: "Maximum likelihood estimation"

sources:
  - authors: "Giner, Göknur and Smyth, Gordon K."
    year: 2016
    title: "statmod: Probability Calculations for the Inverse Gaussian Distribution"
    in: "The R Journal"
    url: "https://rjournal.github.io/articles/RJ-2016-024/"

proof_id: "P592"
shortcut: "wald-mle"
username: "916daigo"
---


**Theorem:** Let $x_1,\ldots,x_n>0$ be observations from an independent, identically distributed [Wald](/D/wald) sample with unknown drift $\gamma>0$ and threshold $\alpha>0$. Put $A=n^{-1}\sum_i x_i$, $B=n^{-1}\sum_i 1/x_i$. For a nonconstant sample the unique [maximum likelihood estimates](/D/mle) are

$$ \label{eq:wald-mle}
\hat{\alpha} = (B-1/A)^{-1/2} \; , \qquad
\hat{\gamma} = \hat{\alpha}/A \; .
$$

For a constant sample there is no finite maximum.

**Proof:** Expanding the exponent in the [Wald density](/P/wald-pdf) and completing the square gives the log likelihood per observation, up to a parameter-independent constant,

$$ \label{eq:wald-mle-square}
\begin{aligned}
\ell(\gamma,\alpha)/n
&= \ln\alpha - \tfrac12(B\alpha^2-2\alpha\gamma+A\gamma^2) + C \\
&= \ln\alpha - \tfrac12(B-1/A)\alpha^2
- \tfrac{A}{2}(\gamma-\alpha/A)^2 + C \; .
\end{aligned}
$$

For fixed $\alpha$, the unique maximizing drift is $\alpha/A>0$. By Cauchy-Schwarz applied to $\sqrt{x_i}$ and $1/\sqrt{x_i}$, $AB \geq 1$, with equality exactly for a constant sample. When $B-1/A>0$, the profile derivative $1/\alpha-(B-1/A)\alpha$ changes from positive to negative at the stated estimate. When $B-1/A=0$, the profile is $\ln\alpha+C$, unbounded above.
