---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-14 23:14:24

title: "Differential entropy of the exponential distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Exponential distribution"
theorem: "Differential entropy"

sources:
  - authors: "Stanford University"
    year: 2016
    title: "EE376A - Information Theory, Final Exam Solutions"
    pages: "p. 2, Problem 1(a)"
    url: "https://web.stanford.edu/class/ee376a/files/exams/final_2016_sol.pdf"

proof_id: "P591"
shortcut: "exp-dent"
username: "yuyu-yu-yu"
---


**Theorem:** Let $X$ have an [exponential distribution](/D/exp) with rate $\lambda > 0$. Its [differential entropy](/D/dent) in nats is

$$ \label{eq:exp-dent}
\mathrm{h}(X) = 1 - \ln\lambda \; .
$$


**Proof:** For $x \geq 0$, the [exponential density](/P/exp-pdf) satisfies

$$ \label{eq:exp-dent-log}
-\ln f_X(x)
= -\ln\left[\lambda \exp(-\lambda x)\right]
= \lambda x - \ln\lambda \; .
$$

Since $X$ is nonnegative and has [mean](/P/exp-mean) $1/\lambda$, the bound $\lvert\ln f_X(X)\rvert \leq \lambda X + \lvert\ln\lambda\rvert$ ensures that the entropy integral converges absolutely. Substituting \eqref{eq:exp-dent-log} into the [definition of differential entropy](/D/dent) gives

$$ \label{eq:exp-dent-integral}
\begin{split}
\mathrm{h}(X)
&= -\int_0^\infty f_X(x) \ln f_X(x) \, \mathrm{d}x \\
&= \lambda \int_0^\infty x f_X(x) \, \mathrm{d}x
 - \ln\lambda \int_0^\infty f_X(x) \, \mathrm{d}x \\
&= \lambda \, \mathrm{E}(X) - \ln\lambda \\
&= 1 - \ln\lambda \; .
\end{split}
$$

Here the first integral in the second line is the [expected value](/D/mean) of $X$, and the second is one by [normalization of the density](/D/pdf).
