---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-15 01:16:29

title: "Kullback-Leibler divergence between two log-normal distributions"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Log-normal distribution"
theorem: "Kullback-Leibler divergence"

sources:
  - authors: "Joram Soch"
    year: 2020
    title: "Kullback-Leibler divergence for the normal distribution"
    in: "The Book of Statistical Proofs"
    pages: "P193"
    url: "https://statproofbook.github.io/P/norm-kl"

proof_id: "P594"
shortcut: "lognorm-kl"
username: "yuyu-yu-yu"
---


**Theorem:** Let $P_1$ and $P_2$ be [log-normal distributions](/D/lognorm) whose logarithms have distributions $G_i = \mathcal{N}(\mu_i,\sigma_i^2)$, with $\mu_i \in \mathbb{R}$ and $\sigma_i > 0$ for $i=1,2$. Their [Kullback-Leibler divergence](/D/kl) in nats is

$$ \label{eq:lognorm-kl}
\mathrm{KL}[P_1 \Vert P_2]
= \ln\frac{\sigma_2}{\sigma_1}
+ \frac{\sigma_1^2+(\mu_1-\mu_2)^2}{2\sigma_2^2} - \frac{1}{2} \; .
$$


**Proof:** Write $p_i$ and $g_i$ for the densities of $P_i$ and $G_i$, respectively. The factor $1/x$ in each [log-normal density](/P/lognorm-pdf) cancels in the ratio. For $x>0$,

$$ \label{eq:lognorm-kl-ratio}
\frac{p_1(x)}{p_2(x)}
= \frac{g_1(\ln x)/x}{g_2(\ln x)/x}
= \frac{g_1(\ln x)}{g_2(\ln x)} \; .
$$

Now set $y=\ln x$, so that $\mathrm{d}y=\mathrm{d}x/x$. By the [definition of KL divergence](/D/kl),

$$ \label{eq:lognorm-kl-sub}
\begin{split}
\mathrm{KL}[P_1 \Vert P_2]
&= \int_0^\infty \frac{g_1(\ln x)}{x}
\ln\frac{g_1(\ln x)}{g_2(\ln x)} \, \mathrm{d}x \\
&= \int_{-\infty}^\infty g_1(y)
\ln\frac{g_1(y)}{g_2(y)} \, \mathrm{d}y \\
&= \mathrm{KL}[G_1 \Vert G_2] \; .
\end{split}
$$

The [divergence between normal distributions](/P/norm-kl) is finite and equals the expression in \eqref{eq:lognorm-kl}.
