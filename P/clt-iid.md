---
layout: proof
mathjax: true

author: "OpenAI Codex on behalf of AtticKnight"
affiliation: ""
e_mail: ""
date: 2026-11-25 11:48:00

title: "Central limit theorem for independent and identically distributed observations"
chapter: "General Theorems"
section: "Probability theory"
topic: "Central limit theorems"
theorem: "Classical central limit theorem"

sources:
  - authors: "Durrett, Rick"
    year: 2019
    title: "Probability: Theory and Examples"
    in: "Cambridge University Press, fifth edition"
    pages: "Theorems 3.3.17 and 3.4.1"
    url: "https://services.math.duke.edu/~rtd/PTE/PTE5_011119.pdf"

proof_id: "P581"
shortcut: "clt-iid"
username: "AtticKnight"
---


**Theorem:** Let $X_1,X_2,\ldots$ be [independent and identically distributed](/D/iid) real [random variables](/D/rvar) with [mean](/D/mean) $\mu \in \mathbb{R}$ and [variance](/D/var) $0 < \sigma^2 < \infty$. Let $\bar{X}_n$ denote their [sample mean](/D/mean-samp) and let $\Phi$ be the [standard normal](/D/snorm) [distribution function](/D/cdf). For every real $x$, it then holds that

$$ \label{eq:clt-iid}
\lim_{n \to \infty} \mathrm{Pr}\!\left( \frac{\sqrt{n}(\bar{X}_n-\mu)}{\sigma} \leq x \right) = \Phi(x) \; .
$$


**Proof:** Define $Y_j = (X_j-\mu)/\sigma$. The $Y_j$ have [mean zero](/P/momcent-1st), [second moment one](/P/momcent-2nd) and common [characteristic function](/D/cf) $\varphi(u) = \mathrm E[\exp(i \, u \, Y_j)]$. Taylor's formula with integral remainder, applied to the complex exponential along the real line, gives

$$ \label{eq:clt-iid-rem}
e^{iw} = 1 + iw - w^2 \int_0^1 (1-s) e^{isw} \, \mathrm{d}s \; .
$$

Substitute $w = u Y_1$ in \eqref{eq:clt-iid-rem} and take expectations. The integral has magnitude at most $1/2$ and tends to $1/2$ for every value of $Y_1$ as $u \to 0$. The integrable bound $Y_1^2/2$ therefore gives, by dominated convergence,

$$ \label{eq:clt-iid-exp}
\lim_{u \to 0} \frac{\varphi(u)-1}{u^2} = -\frac{1}{2} \mathrm E[Y_1^2] = -\frac{1}{2} \; .
$$

The standardized [sample mean](/D/mean-samp) equals $(Y_1 + \cdots + Y_n)/\sqrt{n}$. Independence makes its characteristic function at $t$ equal to $\varphi(t/\sqrt{n})^n$. For fixed $t$, \eqref{eq:clt-iid-exp} gives $n (\varphi(t/\sqrt{n})-1) \to -t^2/2$. The logarithm defined by its power series near $1$ satisfies $\log(1+z) = z + O(\lvert z \rvert^2)$ as $z \to 0$. Thus, we get

$$ \label{eq:clt-iid-limit}
\varphi(t/\sqrt{n})^n = \exp\!\left( n \log\varphi(t/\sqrt{n}) \right) \to e^{-t^2/2} \; .
$$

The limit is the [characteristic function of a standard normal variable](/P/snorm-cf). Lévy's continuity theorem gives [convergence in distribution](/D/conv-dist), and continuity of $\Phi$ at every real $x$ gives \eqref{eq:clt-iid}.