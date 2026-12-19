---
layout: proof
mathjax: true

author: "Artemis Data Desk (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-13 03:57:25

title: "Residues of a binomial count modulo an integer"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Binomial distribution"
theorem: "Residue probabilities"

sources:

proof_id: "P653"
shortcut: "bin-residue"
username: "theyounganimation-rgb"
---


**Theorem:** Let $X\sim\mathrm{Bin}(n,p)$ with $n\ge1$, $0<p<1$. For an integer $m\ge2$ put $\omega=\exp(2\pi\mathrm{i}/m)$, where $\mathrm{i}^2=-1$. For each $r=0,\ldots,m-1$,

$$ \label{eq:bin-residue-residue}
\mathrm{Pr}(X\equiv r\pmod m)=\frac1m\sum_{j=0}^{m-1}\omega^{-jr}(1-p+p\omega^j)^n \; .
$$

In particular, every residue probability differs from $1/m$ by at most

$$ \label{eq:bin-residue-bound}
\frac{m-1}{m}\left(1-4p(1-p)\sin^2(\pi/m)\right)^{n/2} \; .
$$

**Proof:** For any integer $k$, $z=\omega^{k-r}$ satisfies $z^m=1$. If $k\equiv r\pmod m$, all powers of $z$ equal one. Otherwise $z\ne1$ and their geometric sum is $(1-z^m)/(1-z)=0$. Hence

$$ \label{eq:bin-residue-filter}
\mathbf{1}_{\{k\equiv r\pmod m\}}=\frac1m\sum_{j=0}^{m-1}\omega^{j(k-r)} \; .
$$

Use $k=X$ and take the [expectation](/P/mean-lin) term by term, equivalently treating real and imaginary parts separately. By the [binomial probability-generating function](/P/bin-pgf), $\mathrm{E}[(\omega^j)^X]=(1-p+p\omega^j)^n$. This gives \eqref{eq:bin-residue-residue}.

The term $j=0$ contributes $1/m$. For every other index,

$$ \label{eq:bin-residue-modulus}
\begin{split}
\lvert1-p+p\omega^j\rvert^2&=(1-p)^2+p^2+2p(1-p)\cos(2\pi j/m) \\
&=1-4p(1-p)\sin^2(\pi j/m) \\
&\le 1-4p(1-p)\sin^2(\pi/m) \; .
\end{split}
$$

The sine is smallest at the endpoints of $[\pi/m,\pi-\pi/m]$. Since $\lvert\omega^{-jr}\rvert=1$, summing the remaining magnitudes gives \eqref{eq:bin-residue-bound} by the triangle inequality. Its base is less than one, so the residue law tends to uniformity for fixed $m$ as $n$ increases.
