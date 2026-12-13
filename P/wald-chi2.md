---
layout: proof
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-14 06:59:20

title: "Chi-squared transformation of a Wald random variable"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Wald distribution"
theorem: "Relationship to the chi-squared distribution"

sources:
  - authors: "Giner, Göknur and Smyth, Gordon K."
    year: 2016
    title: "statmod: Probability Calculations for the Inverse Gaussian Distribution"
    in: "The R Journal"
    url: "https://rjournal.github.io/articles/RJ-2016-024/"

proof_id: "P594"
shortcut: "wald-chi2"
username: "916daigo"
---


**Theorem:** For $X$ having a [Wald distribution](/D/wald) with drift $\gamma>0$ and threshold $\alpha>0$,

$$ \label{eq:wald-chi2}
\frac{(\gamma X-\alpha)^2}{X} \sim \chi^2(1) \; .
$$

**Proof:** Set $Z=g(X)$ with $g(x)=\gamma\sqrt{x}-\alpha/\sqrt{x}$. This function increases from $-\infty$ to $+\infty$ on $(0,\infty)$, with derivative $(\gamma x+\alpha)/(2x^{3/2})$. Write $x_z=g^{-1}(z)$ and let $\varphi$ be the [standard normal](/D/snorm) density. Changing variables in the [Wald density](/P/wald-pdf) gives

$$ \label{eq:wald-chi2-density}
f_Z(z)=\frac{2\alpha}{\gamma x_z+\alpha}\varphi(z) \; .
$$

Since $g(\alpha^2/(\gamma^2 x))=-g(x)$, the inverse values obey $x_{-z}=\alpha^2/(\gamma^2 x_z)$. For $z>0$ the density of $|Z|$ is thus

$$ \label{eq:wald-chi2-fold}
f_Z(z)+f_Z(-z)
=2\varphi(z)\left(\frac{\alpha}{\gamma x_z+\alpha}
+\frac{\gamma x_z}{\gamma x_z+\alpha}\right)
=2\varphi(z) \; .
$$

Hence $|Z|$ has the law of the absolute value of a standard normal variable. Squaring gives the [chi-squared distribution](/D/chi2) with one degree of freedom.
