---
layout: proof
mathjax: true

author: "916daigo with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-14 06:59:20

title: "Sums of independent Wald variables with common drift"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Wald distribution"
theorem: "Closure under addition with common drift"

sources:
  - authors: "Giner, Göknur and Smyth, Gordon K."
    year: 2016
    title: "statmod: Probability Calculations for the Inverse Gaussian Distribution"
    in: "The R Journal"
    url: "https://rjournal.github.io/articles/RJ-2016-024/"

proof_id: "P593"
shortcut: "wald-sum"
username: "916daigo"
---


**Theorem:** Let $X_1,\ldots,X_n$ be independent [Wald](/D/wald) random variables with common drift $\gamma>0$ and thresholds $\alpha_i>0$. Then

$$ \label{eq:wald-sum}
\sum_{i=1}^n X_i \sim \mathrm{Wald}\left(\gamma,\sum_{i=1}^n\alpha_i\right) \; .
$$

**Proof:** For $t<\gamma^2/2$, the [Wald moment-generating function](/P/wald-mgf) is finite and its logarithm is linear in the threshold. Independence therefore gives, with $S=\sum_i X_i$,

$$ \label{eq:wald-sum-mgf}
\begin{aligned}
\mathrm{E}[\exp(tS)]
&= \prod_{i=1}^n \exp\left[\alpha_i(\gamma-\sqrt{\gamma^2-2t})\right] \\
&= \exp\left[\left(\sum_{i=1}^n\alpha_i\right)(\gamma-\sqrt{\gamma^2-2t})\right] \; .
\end{aligned}
$$

This is the moment-generating function of the asserted law on an open interval containing zero. Uniqueness of the moment-generating function proves the claim.
