---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-14 23:13:51

title: "Differential entropy of the Type I Pareto distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Pareto distribution"
theorem: "Differential entropy"

sources:
  - authors: "Nielsen, Frank"
    year: 2022
    title: "Comparing the Zeta Distributions with the Pareto Distributions from the Viewpoint of Information Theory and Information Geometry: Discrete versus Continuous Exponential Families of Power Laws"
    in: "Physical Sciences Forum"
    pages: "5(1), 2, Table 1 (unit scale)"
    url: "https://franknielsen.github.io/papers/psf-05-00002.pdf"
    doi: "10.3390/psf2022005002"
  - authors: "Millard, Steven P."
    year: 2023
    title: "The Pareto Distribution"
    in: "EnvStats, R package documentation, version 2.8.1"
    url: "https://search.r-project.org/CRAN/refmans/EnvStats/html/Pareto.html"

proof_id: "P589"
shortcut: "pareto-dent"
username: "yuyu-yu-yu"
---


**Theorem:** Let $X$ have a [Type I Pareto distribution](/D/pareto) with lower endpoint $m > 0$ and shape $a > 0$. Its [differential entropy](/D/dent) in nats is

$$ \label{eq:pareto-dent}
\mathrm{h}(X) = \ln\left(\frac{m}{a}\right) + 1 + \frac{1}{a} \; .
$$


**Proof:** The [Pareto survival function](/D/pareto) gives $\mathrm{Pr}(X > m) = 1$. For $x > m$, [differentiating the cumulative distribution function](/P/pdf-cdf) gives the density

$$ \label{eq:pareto-dent-pdf}
f_X(x) = \frac{\mathrm{d}}{\mathrm{d}x}
\left[1 - \left(\frac{m}{x}\right)^a\right]
= \frac{a}{m} \left(\frac{x}{m}\right)^{-(a+1)} \; .
$$

Set $Y = \ln(X/m)$. By the [relationship between the Pareto and exponential distributions](/P/pareto-exp), $Y$ is exponentially distributed with rate $a$. In particular, $Y$ is nonnegative and has [mean](/P/exp-mean) $1/a$. Taking the negative logarithm of the density gives

$$ \label{eq:pareto-dent-log}
-\ln f_X(X) = \ln(m/a) + (a+1)Y \; .
$$

The absolute value of this expression is bounded by $\lvert\ln(m/a)\rvert + (a+1)Y$, which has finite expectation for every $a > 0$. Using the [definition of differential entropy](/D/dent), the [law of the unconscious statistician](/P/mean-lotus) and [linearity of expectation](/P/mean-lin), we obtain

$$ \label{eq:pareto-dent-mean}
\begin{split}
\mathrm{h}(X)
&= -\int_m^\infty f_X(x) \ln f_X(x) \, \mathrm{d}x \\
&= \mathrm{E}[-\ln f_X(X)] \\
&= \ln(m/a) + (a+1)\mathrm{E}(Y) \\
&= \ln(m/a) + 1 + 1/a \; .
\end{split}
$$

Thus only the mean of $\ln(X/m)$ is needed, even when $0 < a \leq 1$.
