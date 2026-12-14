---
layout: proof
mathjax: true

author: "Anonymous"
date: 2026-12-15 06:56:00

title: "Mode of the Wald distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Wald distribution"
theorem: "Mode"

sources:
  - authors: "Giner, G. and Smyth, G. K."
    year: 2016
    title: "statmod: Probability Calculations for the Inverse Gaussian Distribution"
    in: "The R Journal"
    pages: "vol. 8, no. 1, pp. 339-351, eqs. (1)-(2)"
    url: "https://journal.r-project.org/articles/RJ-2016-024/"
    doi: "10.32614/RJ-2016-024"

proof_id: "P588"
shortcut: "wald-mode"
---


**Theorem:** Let $X$ have a [Wald distribution](/D/wald) with drift rate $\gamma > 0$ and threshold $\alpha > 0$. Its [mode](/D/mode) is unique and given by

$$ \label{eq:wald-mode}
\mathrm{mode}(X) = \frac{2\alpha^2}{3+\sqrt{9+4\alpha^2\gamma^2}} \; .
$$


**Proof:** The [density](/P/wald-pdf) vanishes for $x \leq 0$ and is strictly positive for $x > 0$. On the positive half-line, maximizing the density is equivalent to maximizing its logarithm

$$ \label{eq:wald-mode-log}
\ell(x) = \log\frac{\alpha}{\sqrt{2\pi}} + \alpha\gamma - \frac{3}{2}\log x
          - \frac{\alpha^2}{2x} - \frac{\gamma^2 x}{2} \; .
$$

Differentiating gives

$$ \label{eq:wald-mode-score}
\ell'(x) = \frac{\alpha^2 - 3x - \gamma^2 x^2}{2x^2} \; .
$$

The numerator is strictly decreasing on $(0,\infty)$, with limits $\alpha^2$ at zero and $-\infty$ at infinity. Its unique positive root is

$$ \label{eq:wald-mode-root}
x_0 = \frac{\sqrt{9+4\alpha^2\gamma^2}-3}{2\gamma^2}
    = \frac{2\alpha^2}{3+\sqrt{9+4\alpha^2\gamma^2}} \; ,
$$

where the second equality follows by rationalizing the numerator. The density increases strictly up to $x_0$ and decreases strictly thereafter. Thus $x_0$ is the unique global maximizer, proving \eqref{eq:wald-mode}.

<!-- OpenAI ChatGPT assisted with the derivation, drafting and numerical checks. -->
