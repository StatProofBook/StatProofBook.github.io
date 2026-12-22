---
layout: proof
mathjax: true

author: "cheeseburgjp (AI-assisted)"
date: 2026-12-16 05:53:03

title: "Kullback-Leibler divergence for the multinomial distribution"
chapter: "Probability Distributions"
section: "Multivariate discrete distributions"
topic: "Multinomial distribution"
theorem: "Kullback-Leibler divergence"

sources:
  - authors: "Klopp O, Panov M, Sigalla S, Tsybakov A"
    year: 2021
    title: "Assigning Topics to Documents by Successive Projections"
    in: "arXiv:2107.03684"
    pages: "p. 27"
    url: "https://arxiv.org/pdf/2107.03684#page=27"

proof_id: "P594"
shortcut: "mult-kl"
username: "cheeseburgjp"
---


**Theorem:** Consider two [multinomial distributions](/D/mult) on the same $k$ categories with the same positive number $n$ of trials,

$$ \label{eq:mult-kl-laws}
\begin{split}
P: \quad X &\sim \mathrm{Mult}(n,[p_1,\ldots,p_k]) \; , \\
Q: \quad X &\sim \mathrm{Mult}(n,[q_1,\ldots,q_k]) \; .
\end{split}
$$

Let $I$ be the set of indices $i$ for which $p_i>0$. The [Kullback-Leibler divergence](/D/kl) of $P$ from $Q$, using natural logarithms, is

$$ \label{eq:mult-kl}
\mathrm{KL}[P \Vert Q] =
\begin{cases}
\displaystyle n \sum_{i \in I} p_i \ln\frac{p_i}{q_i} \; ,
& \text{if } q_i > 0 \text{ for every } i \in I \; , \\[6pt]
+\infty \; , & \text{otherwise} \; .
\end{cases}
$$


**Proof:** Write $f_P$ and $f_Q$ for the two [probability mass functions](/P/mult-pmf). For nonnegative integer counts $x_i$ summing to $n$, they are

$$ \label{eq:mult-kl-masses}
f_P(x) = \frac{n!}{\prod_{i=1}^k x_i!} \prod_{i=1}^k p_i^{x_i}
\quad \text{and} \quad
f_Q(x) = \frac{n!}{\prod_{i=1}^k x_i!} \prod_{i=1}^k q_i^{x_i} \; ,
$$

where a factor $0^0$ is taken to be $1$. Only count vectors with $f_P(x)>0$ contribute to the [discrete divergence](/D/kl). Denoting this finite set by $\mathcal{S}$, we have

$$ \label{eq:mult-kl-def}
\mathrm{KL}[P \Vert Q] =
\sum_{x \in \mathcal{S}} f_P(x) \ln\frac{f_P(x)}{f_Q(x)} \; .
$$

If $q_i=0$ for some $i \in I$, consider the outcome in which all $n$ trials fall in category $i$. Its probabilities are $p_i^n>0$ and $q_i^n=0$, respectively. Its term in \eqref{eq:mult-kl-def} is therefore $+\infty$, since $a \ln(a/b)$ tends to $+\infty$ as $b$ decreases to zero for fixed $a>0$. All other terms are finite or $+\infty$, proving the second case.

Now suppose $q_i>0$ for every $i \in I$. If $x \in \mathcal{S}$, then $x_i=0$ whenever $i \notin I$, since otherwise the product for $f_P(x)$ would vanish. Thus both masses are positive on $\mathcal{S}$, and the factors outside $I$ are all one. Cancelling the common multinomial coefficient in \eqref{eq:mult-kl-masses} gives

$$ \label{eq:mult-kl-ratio}
\ln\frac{f_P(x)}{f_Q(x)}
= \ln\prod_{i \in I} \left(\frac{p_i}{q_i}\right)^{x_i}
= \sum_{i \in I} x_i \ln\frac{p_i}{q_i} \; .
$$

Substitute \eqref{eq:mult-kl-ratio} into \eqref{eq:mult-kl-def} and interchange the two finite sums to obtain

$$ \label{eq:mult-kl-expectation}
\begin{split}
\mathrm{KL}[P \Vert Q]
&= \sum_{x \in \mathcal{S}} f_P(x) \sum_{i \in I} x_i \ln\frac{p_i}{q_i} \\
&= \sum_{i \in I} \ln\frac{p_i}{q_i}
   \left(\sum_{x \in \mathcal{S}} x_i f_P(x)\right) \; .
\end{split}
$$

The inner sum is the [expected value](/D/mean) of $X_i$ under $P$. By the [mean of the multinomial distribution](/P/mult-mean), it equals $n p_i$. Inserting this value into \eqref{eq:mult-kl-expectation} proves the first case of \eqref{eq:mult-kl}.
