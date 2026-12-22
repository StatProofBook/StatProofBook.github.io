---
layout: proof
mathjax: true

author: "Emptybiu"
affiliation: ""
e_mail: ""
date: 2026-12-20 01:07:00

title: "Unbiased estimation of functions of a binomial success probability"
chapter: "Statistical Models"
section: "Count data"
topic: "Binomial observations"
theorem: "Unbiased estimation of functions of the success probability"

sources:
  - authors: "Encyclopedia of Mathematics"
    year: 2022
    title: "Unbiased estimator"
    in: "Encyclopedia of Mathematics"
    pages: "Example 7, revision 52347"
    url: "https://encyclopediaofmath.org/index.php?title=Unbiased_estimator&oldid=52347"

proof_id: "P651"
shortcut: "bin-unbpoly"
username: "Emptybiu"
---


**Theorem:** Let $X$ be the number of successes in $n \geq 1$ independent trials with a common success probability $p \in [0,1]$, where $n$ is fixed. A function $g:[0,1]\to\mathbb{R}$ admits an [unbiased estimator](/D/est-bias) based on $X$ if and only if

$$ \label{eq:bin-unbpoly-class}
g(p)=\sum_{j=0}^n a_j p^j
$$

for some real coefficients $a_0,\ldots,a_n$. The unique such function of the count is

$$ \label{eq:bin-unbpoly}
T(X)=\sum_{j=0}^{X}a_j\frac{\binom{X}{j}}{\binom{n}{j}} \; .
$$

**Proof:** By the [binomial law](/D/bin), any real-valued statistic $h(X)$ has expectation

$$ \label{eq:bin-unbpoly-mean}
\mathrm{E}_p[h(X)]=\sum_{k=0}^n h(k)\binom{n}{k}p^k(1-p)^{n-k} \; ,
$$

where $0^0=1$. Each term is a polynomial of degree at most $n$. Thus unbiasedness requires \eqref{eq:bin-unbpoly-class}.

Conversely, imagine choosing a subset of $j$ trials uniformly and independently of the outcomes. Given the realized outcomes, precisely $\binom{X}{j}$ subsets contain only successes, with this number taken as zero if $X<j$. For every fixed subset the probability of all successes is $p^j$, including probability one for the empty subset. Averaging the conditional probability gives

$$ \label{eq:bin-unbpoly-subset}
\mathrm{E}_p\!\left[\frac{\binom{X}{j}}{\binom{n}{j}}\right]=p^j
\qquad (0\leq j\leq n) \; .
$$

Linearity now shows that \eqref{eq:bin-unbpoly} is unbiased.

For uniqueness, let $h$ be the difference of two unbiased functions of the count. If $h$ is not identically zero, let $r$ be the least index with $h(r)\ne 0$. In \eqref{eq:bin-unbpoly-mean}, the coefficient of $p^r$ is then $\binom{n}{r}h(r)\ne 0$, since all later terms contain a higher power of $p$. This contradicts the expectation being zero throughout $[0,1]$.

**Example:** Although $4p(1-p)$ lies in $[0,1]$, for $n\geq 2$ its unbiased estimator is

$$ \label{eq:bin-unbpoly-example}
4\left(\frac{X}{n}-\frac{X(X-1)}{n(n-1)}\right)
=\frac{4X(n-X)}{n(n-1)} \; .
$$

For even $n$ this equals $n/(n-1)>1$ at $X=n/2$. For odd $n\geq 3$ it equals $(n+1)/n>1$ at $X=(n-1)/2$. By uniqueness, clipping the estimator to the range of its target destroys unbiasedness. For $n=1$ the target has degree two, so no unbiased estimator exists.
