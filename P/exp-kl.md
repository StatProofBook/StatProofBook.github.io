---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-14 23:14:25

title: "Kullback-Leibler divergence between two exponential distributions"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Exponential distribution"
theorem: "Kullback-Leibler divergence"

sources:
  - authors: "Nawa, Victor and Nadarajah, Saralees"
    year: 2024
    title: "Exact Expressions for Kullback-Leibler Divergence for Univariate Distributions"
    in: "Entropy"
    pages: "26(11), 959, Table 1"
    url: "https://www.mdpi.com/1099-4300/26/11/959"
    doi: "10.3390/e26110959"

proof_id: "P592"
shortcut: "exp-kl"
username: "yuyu-yu-yu"
---


**Theorem:** Let $P$ and $Q$ be [exponential distributions](/D/exp) with respective rates $\lambda_1 > 0$ and $\lambda_2 > 0$. Their [Kullback-Leibler divergence](/D/kl) in nats is

$$ \label{eq:exp-kl}
\mathrm{KL}[P \Vert Q]
= \ln\left(\frac{\lambda_1}{\lambda_2}\right)
+ \frac{\lambda_2}{\lambda_1} - 1 \; .
$$


**Proof:** Denote the [densities](/P/exp-pdf) of $P$ and $Q$ by $p$ and $q$, respectively. Both are positive on $[0,\infty)$ and vanish elsewhere. For $x \geq 0$ their log density ratio is

$$ \label{eq:exp-kl-ratio}
\begin{split}
\ln\frac{p(x)}{q(x)}
&= \ln\frac{\lambda_1 \exp(-\lambda_1 x)}
             {\lambda_2 \exp(-\lambda_2 x)} \\
&= \ln\left(\frac{\lambda_1}{\lambda_2}\right)
 + (\lambda_2-\lambda_1)x \; .
\end{split}
$$

By [definition](/D/kl), we average the log density ratio in \eqref{eq:exp-kl-ratio} under $P$. This integral converges absolutely because the log density ratio is affine in $x$ and the [mean of the exponential distribution](/P/exp-mean) under $P$ is $1/\lambda_1$. Thus

$$ \label{eq:exp-kl-integral}
\begin{split}
\mathrm{KL}[P \Vert Q]
&= \int_0^\infty p(x)\ln\frac{p(x)}{q(x)} \, \mathrm{d}x \\
&= \ln\left(\frac{\lambda_1}{\lambda_2}\right)
 + (\lambda_2-\lambda_1) \int_0^\infty x p(x) \, \mathrm{d}x \\
&= \ln\left(\frac{\lambda_1}{\lambda_2}\right)
 + \frac{\lambda_2-\lambda_1}{\lambda_1} \; ,
\end{split}
$$

which simplifies to \eqref{eq:exp-kl}. In terms of $r = \lambda_2/\lambda_1$, the divergence is $g(r) = r - 1 - \ln r$. Its derivative $g'(r) = (r-1)/r$ changes sign from negative to positive at $r = 1$. Hence the minimum is $g(1) = 0$ and is attained exactly when the rates coincide.
