---
layout: proof
mathjax: true

author: "BI1XLN (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-12 06:12:00

title: "Strict propriety of the continuous ranked probability score"
chapter: "General Theorems"
section: "Machine learning"
topic: "Scoring rules"
theorem: "Strict propriety of the continuous ranked probability score"

sources:
  - authors: "Gneiting, T. and Raftery, A. E."
    year: 2007
    title: "Strictly Proper Scoring Rules, Prediction, and Estimation"
    in: "Journal of the American Statistical Association"
    pages: "vol. 102, no. 477, sec. 4.2, p. 367"
    doi: "10.1198/016214506000001437"

proof_id: "P619"
shortcut: "crps-spsr"
username: "Leonhard-BI1XLN"
---


**Theorem:** Let $F$ and $G$ be [cumulative distribution functions](/D/cdf) on $\mathbb{R}$ with finite first absolute moments, and let $Y$ have distribution function $G$. For the [continuous ranked probability score](/D/crps) $S$, the expected gain from reporting $G$ in place of $F$ is

$$ \label{eq:crps-spsr-gain}
\mathrm{E}[S(G,Y)]-\mathrm{E}[S(F,Y)]
= \int_{\mathbb{R}} \big(F(t)-G(t)\big)^2\,\mathrm{d}t .
$$

The gain is positive whenever $F\ne G$. Thus $S$ is a [strictly proper scoring rule](/D/spsr) on this class, including distributions with atoms.


**Proof:** Write $I_y(t)=\mathbf{1}_{\lbrace y\leq t\rbrace}$. For two real numbers $x$ and $y$, the thresholds at which $I_x$ and $I_y$ differ form an interval of length $\lvert x-y\rvert$. Take $X$ with distribution function $F$, independent of $Y$. For fixed $y$, the squared difference below is bounded by the absolute difference, since both inputs lie in $[0,1]$. As $I_y(t)$ is either zero or one, Tonelli's theorem for nonnegative integrands gives

$$ \label{eq:crps-spsr-bound}
\begin{split}
0\leq -S(F,y)
&\leq \int_{\mathbb{R}} |F(t)-I_y(t)|\,\mathrm{d}t \\
&= \int_{\mathbb{R}} \mathrm{E}\big[|I_X(t)-I_y(t)|\big]\,\mathrm{d}t
 = \mathrm{E}|X-y| .
\end{split}
$$

Taking expectations over $Y$ bounds the expected loss by $\mathrm{E}\lvert X\rvert+\mathrm{E}\lvert Y\rvert<\infty$. The same argument applies to a forecast drawn from $G$.

At a fixed threshold, $I_Y(t)^2=I_Y(t)$ and $\mathrm{E}[I_Y(t)]=G(t)$. Expanding the square yields

$$ \label{eq:crps-spsr-expand}
\begin{split}
\mathrm{E}\big[(F(t)-I_Y(t))^2\big]
&=F(t)^2-2F(t)G(t)+G(t)\\
&=(F(t)-G(t))^2+G(t)(1-G(t)) .
\end{split}
$$

By Tonelli's theorem the integral of the left side is $-\mathrm{E}[S(F,Y)]$. Setting $F=G$ identifies the integral of the last term as $-\mathrm{E}[S(G,Y)]$. Both are finite, so subtraction gives \eqref{eq:crps-spsr-gain}.

If $\lvert F(t_0)-G(t_0)\rvert=a>0$, right continuity of both distribution functions gives some $\delta>0$ such that $\lvert F(t)-G(t)\rvert>a/2$ for $t_0\leq t<t_0+\delta$. The gain is then at least $\delta a^2/4>0$. Conversely, if $F=G$ the gain vanishes.
