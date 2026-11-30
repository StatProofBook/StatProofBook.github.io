---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
date: 2026-11-30 02:33:00

title: "Approximate entropy of the binomial distribution"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Binomial distribution"
theorem: "Approximate Shannon entropy"

sources:
  - authors: "Jacek Cichoń and Zbigniew Gołębiewski"
    year: 2012
    title: "On Bernoulli Sums and Bernstein Polynomials"
    in: "Discrete Mathematics and Theoretical Computer Science Proceedings"
    pages: "AQ, pp. 179-190, Theorem 1"
    doi: "10.46298/dmtcs.2993"
    url: "https://dmtcs.episciences.org/2993"

proof_id: "P587"
shortcut: "bin-ent-approx"
username: "apolmig"
---


**Theorem:** Let $X$ have the [binomial distribution](/D/bin) with parameters $n$ and fixed $0<p<1$. Put $q=1-p$ and $v=pq$. As $n$ tends to infinity, its [Shannon entropy](/D/ent) in nats satisfies

$$ \label{eq:bin-ent-approx}
H(X)=\frac12\log(2\pi e n v)-\frac{(1-2p)^2}{12n v}+O(n^{-2}).
$$

For the [entropy in bits](/P/bin-ent), divide the expression by $\log 2$. At $p=1/2$ the term of order $1/n$ vanishes. At $p=0$ or $p=1$ the entropy is zero.

**Proof:** Write $Y=X/n$ and let $f_n(k)$ be the [binomial probability mass](/P/bin-pmf) at $k$. We will compute the expectation of $-\log f_n(X)$. Choose $\delta=\min(p,q)/2$ and put $A=\lbrace\lvert Y-p\rvert\le\delta\rbrace$. For $k$ in this central range, $y=k/n$ and $1-y$ both stay bounded away from zero. Apply Stirling's formula in logarithmic form,

$$ \label{eq:bin-ent-logfactorial}
\log(s!)=\left(s+\tfrac12\right)\log s-s+\tfrac12\log(2\pi)
+\frac{1}{12s}+O(s^{-3}).
$$

Insert $s=n,k,n-k$ in $\log f_n(k)=\log(n!)-\log(k!)-\log((n-k)!)+k\log p+(n-k)\log q$. On $A$, all three factorial arguments grow at least proportionally to $n$. Collecting the terms of orders $n$, $\log n$ and $1/n$ gives

$$ \label{eq:bin-ent-stirling}
-\log f_n(k)=nD(y)+\frac12\log(2\pi n)+\frac12g(y)+\frac{r(y)}{12n}+O(n^{-3}),
$$

where

$$ \label{eq:bin-ent-approx-functions}
D(y)=y\log\frac{y}{p}+(1-y)\log\frac{1-y}{q},\qquad
g(y)=\log(y(1-y)),\qquad r(y)=\frac1y+\frac1{1-y}-1 .
$$

Hoeffding's inequality for the average of $n$ independent Bernoulli variables gives $\Pr(A^c)\le 2\exp(-2n\delta^2)$. Since $f_n(k)\ge\min(p,q)^n$ for every $k$, the contribution to entropy from $A^c$ is at most $2n\log(1/\min(p,q))\exp(-2n\delta^2)$.

Let $U=Y-p$. Write $U=n^{-1}\sum_{i=1}^n (B_i-p)$, where the independent Bernoulli variables $B_i$ count the individual successes. Each centered summand has mean zero, second moment $v$ and third moment $p(1-p)^3+(1-p)(-p)^3=v(1-2p)$. Terms containing an index only once have expectation zero by independence. Expanding the powers therefore gives

$$ \label{eq:bin-ent-moments}
\mathrm E[U]=0,\qquad \mathrm E[U^2]=\frac{v}{n},\qquad
\mathrm E[U^3]=\frac{v(1-2p)}{n^2},\qquad
\mathrm E[U^4]=\frac{3v^2}{n^2}+O(n^{-3}).
$$

For the fourth moment the leading terms are the $3n(n-1)$ ordered pairings, each contributing $v^2/n^4$. In the fifth and sixth powers, an index appearing just once gives zero expectation. At most two distinct indices survive in the fifth power and three in the sixth. Hence $\mathrm E[U^5]=O(n^{-3})$ and $\mathrm E[U^6]=O(n^{-3})$. As $\lvert U\rvert\le 1$, restricting any of these moments to $A$ changes it by at most $\Pr(A^c)$.

On $A$, Taylor-expand $D(p+U)$ through degree five. Its constant and linear terms vanish. The next three derivatives at $p$ are $1/v$, $-(1-2p)/v^2$ and $2(1-3v)/v^3$. The sixth derivative is bounded on the chosen interval. Equation \eqref{eq:bin-ent-moments} therefore gives

$$ \label{eq:bin-ent-div}
n\,\mathrm E[D(Y)\mathbf 1_A]
=\frac12+\frac1n\left(-\frac{(1-2p)^2}{6v}+\frac{1-3v}{4v}\right)+O(n^{-2})
=\frac12+\frac{1-v}{12n v}+O(n^{-2}).
$$

For $g$, expand through degree three with a fourth-order remainder. Here $g(p)=\log v$ and $g^{\prime\prime}(p)=-(1-2v)/v^2$. For $r$, expand through degree one with a second-order remainder and use $r(p)=(1-v)/v$. The same moments give

$$ \label{eq:bin-ent-gr}
\begin{split}
\tfrac12\mathrm E[g(Y)\mathbf 1_A]&=\tfrac12\log v-\frac{1-2v}{4n v}+O(n^{-2}),\\
\frac{1}{12n}\mathrm E[r(Y)\mathbf 1_A]&=\frac{1-v}{12n v}+O(n^{-2}).
\end{split}
$$

Here the expectations mean integrals over $A$, where $g$ and $r$ are defined. Substituting \eqref{eq:bin-ent-div} and \eqref{eq:bin-ent-gr} into \eqref{eq:bin-ent-stirling} and adding the exponentially small tail gives the leading term $\tfrac12\log(2\pi e n v)$. The coefficient of $1/n$ is $(4v-1)/(12v)=-(1-2p)^2/(12v)$, proving \eqref{eq:bin-ent-approx}.
