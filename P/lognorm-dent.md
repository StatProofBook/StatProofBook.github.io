---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-15 01:16:29

title: "Differential entropy of the log-normal distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Log-normal distribution"
theorem: "Differential entropy"

sources:
  - authors: "Joram Soch"
    year: 2020
    title: "Differential entropy of the normal distribution"
    in: "The Book of Statistical Proofs"
    pages: "P101"
    url: "https://statproofbook.github.io/P/norm-dent"

proof_id: "P593"
shortcut: "lognorm-dent"
username: "yuyu-yu-yu"
---


**Theorem:** Let $X$ have a [log-normal distribution](/D/lognorm) with $\ln X \sim \mathcal{N}(\mu,\sigma^2)$, where $\mu \in \mathbb{R}$ and $\sigma > 0$. Its [differential entropy](/D/dent) in nats is

$$ \label{eq:lognorm-dent}
\mathrm{h}(X) = \mu + \frac{1}{2}\ln(2\pi e\sigma^2) \; .
$$


**Proof:** Write $Y = \ln X$ and denote its normal density by $g$. The [log-normal density](/P/lognorm-pdf) satisfies $f_X(x) = g(\ln x)/x$ for $x > 0$. Taking logarithms at $X$ gives

$$ \label{eq:lognorm-dent-log}
-\ln f_X(X) = -\ln g(Y) + Y
= \ln(\sigma\sqrt{2\pi}) + \frac{(Y-\mu)^2}{2\sigma^2} + Y \; .
$$

All terms are integrable because $Y$ has [mean](/P/norm-mean) $\mu$ and finite [variance](/P/norm-var) $\sigma^2$. By the [definition of differential entropy](/D/dent), [linearity of expectation](/P/mean-lin) and the [entropy of a normal variable](/P/norm-dent),

$$ \label{eq:lognorm-dent-result}
\begin{split}
\mathrm{h}(X)
&= \mathrm{E}[-\ln f_X(X)] \\
&= \mathrm{h}(Y) + \mathrm{E}(Y) \\
&= \frac{1}{2}\ln(2\pi e\sigma^2) + \mu \; .
\end{split}
$$
