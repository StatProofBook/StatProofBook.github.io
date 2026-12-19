---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-19 22:07:08

title: "Cumulative distribution function of the F-distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "F-distribution"
theorem: "Cumulative distribution function"

sources:
  - authors: "R Core Team"
    year: 2026
    title: "The F Distribution"
    in: "R Documentation, package stats"
    pages: "Details, retrieved on 2026-12-19"
    url: "https://stat.ethz.ch/R-manual/R-devel/library/stats/html/Fdist.html"

proof_id: "P596"
shortcut: "f-cdf"
username: "yuyu-yu-yu"
---


**Theorem:** Let $X$ follow an [F-distribution](/D/f) with [degrees of freedom](/D/dof) $\nu_1,\nu_2>0$. Set $a=\nu_1/2$ and $b=\nu_2/2$. The [cumulative distribution function](/D/cdf) of $X$ is

$$ \label{eq:f-cdf}
F_X(x) =
\begin{cases}
0 & \text{if } x \leq 0 \; , \\
I_{z(x)}(a,b) & \text{if } x > 0 \; ,
\end{cases}
\qquad z(x)=\frac{\nu_1 x}{\nu_2+\nu_1 x} \quad (x>0) \; .
$$

Here $I_z(a,b)=\mathrm{B}(z;a,b)/\mathrm{B}(a,b)$ is the regularized incomplete beta function. The corresponding upper tail for $x>0$ is

$$ \label{eq:f-cdf-upper}
\mathrm{Pr}(X>x) = I_{\nu_2/(\nu_2+\nu_1 x)}(b,a) \; .
$$


**Proof:** By [definition](/D/f), $X$ is a ratio of two scaled chi-squared random variables, both positive with probability one. This gives the first case in \eqref{eq:f-cdf}. For $x>0$, use the [transformation from the F-distribution to the beta distribution](/P/beta-f),

$$ \label{eq:f-cdf-beta}
Y = \frac{\nu_1 X}{\nu_2+\nu_1 X} \sim \mathrm{Bet}(a,b) \; .
$$

Both denominators are positive. Cross-multiplying and cancelling the common product gives

$$ \label{eq:f-cdf-events}
\begin{split}
Y \leq z(x)
&\iff \nu_1 X(\nu_2+\nu_1 x) \leq \nu_1 x(\nu_2+\nu_1 X) \\
&\iff \nu_1\nu_2 X \leq \nu_1\nu_2 x \\
&\iff X \leq x \; .
\end{split}
$$

Since $0<z(x)<1$, the [beta distribution function](/P/beta-cdf) yields

$$ \label{eq:f-cdf-integral}
\begin{split}
F_X(x) &= \mathrm{Pr}(Y \leq z(x)) \\
&= \frac{1}{\mathrm{B}(a,b)}
\int_0^{z(x)} t^{a-1}(1-t)^{b-1} \, \mathrm{d}t
= I_{z(x)}(a,b) \; .
\end{split}
$$

For the upper tail, substitute $u=1-t$ in the remaining integral. Using $\mathrm{B}(a,b)=\mathrm{B}(b,a)$ gives

$$ \label{eq:f-cdf-reflection}
\begin{split}
\mathrm{Pr}(X>x)
&= \frac{1}{\mathrm{B}(a,b)}
\int_{z(x)}^1 t^{a-1}(1-t)^{b-1} \, \mathrm{d}t \\
&= \frac{1}{\mathrm{B}(b,a)}
\int_0^{1-z(x)} u^{b-1}(1-u)^{a-1} \, \mathrm{d}u \\
&= I_{1-z(x)}(b,a) \; .
\end{split}
$$

Finally, $1-z(x)=\nu_2/(\nu_2+\nu_1 x)$, which gives \eqref{eq:f-cdf-upper}.
