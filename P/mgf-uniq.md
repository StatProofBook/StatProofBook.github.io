---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
date: 2026-11-30 10:04:00

title: "Uniqueness of the moment-generating function"
chapter: "General Theorems"
section: "Probability theory"
topic: "Moment-generating function"
theorem: "Uniqueness of the moment-generating function"

sources:
  - authors: "J. H. Curtiss"
    year: 1942
    title: "A note on the theory of moment generating functions"
    in: "The Annals of Mathematical Statistics"
    pages: "vol. 13, no. 4, pp. 430-433"
    doi: "10.1214/aoms/1177731541"
    url: "https://doi.org/10.1214/aoms/1177731541"
  - authors: "Xi Geng"
    year: 2020
    title: "The mathematical theory of moment generating functions"
    in: "Advanced Probability, University of Melbourne"
    pages: "section 2"
    url: "https://researchers.ms.unimelb.edu.au/~xgge%40unimelb/Files/Notes/The%20Mathematical%20Theory%20of%20Moment%20Generating%20Functions.pdf"
  - authors: "C. C. Heyde"
    year: 1963
    title: "On a property of the lognormal distribution"
    in: "Journal of the Royal Statistical Society, Series B"
    pages: "vol. 25, no. 2, pp. 392-393"
    doi: "10.1111/j.2517-6161.1963.tb00521.x"
    url: "https://doi.org/10.1111/j.2517-6161.1963.tb00521.x"

proof_id: "P601"
shortcut: "mgf-uniq"
username: "apolmig"
---


**Theorem:** Let $X$ and $Y$ be real [random variables](/D/rvar). Suppose their [moment-generating functions](/D/mgf) are finite and equal for every $t$ in some open interval containing zero. Then $X$ and $Y$ have the same distribution.


**Proof:** Choose $a>0$ with $[-a,a]$ inside that interval. Write $\mu$ for the law of $X$ and $\lambda$ for the law of $Y$. For either law $\rho$,

$$ \label{eq:mgf-uniq-bound}
\int e^{a\lvert x\rvert}\,\mathrm{d}\rho(x)
\leq \int (e^{ax}+e^{-ax})\,\mathrm{d}\rho(x)<\infty .
$$

Define $F_\rho(z)=\int e^{zx}\,\mathrm{d}\rho(x)$ on the complex strip $\lvert\mathrm{Re}\,z\rvert\lt a$. On each smaller closed strip $\lvert\mathrm{Re}\,z\rvert\leq b\lt a$, the derivative of the integrand is bounded in absolute value by $\lvert x\rvert e^{b\lvert x\rvert}\leq C_b e^{a\lvert x\rvert}$. Here $C_b=1/[e(a-b)]$ is the maximum of $u e^{-(a-b)u}$ over $u\geq0$. By \eqref{eq:mgf-uniq-bound}, this bound permits complex differentiation under the integral. Thus $F_\rho$ is holomorphic (complex differentiable) throughout the strip. The two functions $F_\mu$ and $F_\lambda$ agree on the real interval $(-a,a)$. The identity theorem for holomorphic functions says that agreement on a set with an accumulation point inside a connected domain gives agreement on that entire domain. Here the real interval has zero as an accumulation point and the strip is connected. On the imaginary axis this gives equality of the [characteristic functions](/D/cf),

$$ \label{eq:mgf-uniq-fourier}
\int e^{itx}\,\mathrm{d}\mu(x)=\int e^{itx}\,\mathrm{d}\lambda(x)
\qquad (t\in\mathbb{R}).
$$

To recover the laws, smooth each one with the centered normal density $g_\sigma$ of variance $\sigma^2>0$. The Fourier integral for this density and Fubini's theorem give the following density for the smoothed law,

$$ \label{eq:mgf-uniq-smooth}
\int g_\sigma(y-x)\,\mathrm{d}\rho(x)
=\frac{1}{2\pi}\int_{\mathbb{R}} e^{-ity}e^{-\sigma^2t^2/2}
  \left(\int e^{itx}\,\mathrm{d}\rho(x)\right)\mathrm{d}t .
$$

The integrals can be exchanged because $e^{-\sigma^2t^2/2}$ is integrable and $\rho$ is a probability measure. By \eqref{eq:mgf-uniq-fourier}, the two smoothed densities agree for every $\sigma>0$. Let $Z$ be standard normal and independent of $(X,Y)$. The variables $X+\sigma Z$ and $Y+\sigma Z$ have the two smoothed densities. Their probabilities of lying below a threshold $c$ therefore agree. At a continuity point $c$ of both distribution functions, neither variable $X$ nor $Y$ equals $c$ with positive probability. As $\sigma$ decreases to zero, the indicators of the smoothed variables lying below or at $c$ converge almost surely to the corresponding unsmoothed indicators. Bounded convergence gives

$$ \label{eq:mgf-uniq-cdf}
\Pr(X\leq c)=\lim_{\sigma\downarrow0}\Pr(X+\sigma Z\leq c)
=\lim_{\sigma\downarrow0}\Pr(Y+\sigma Z\leq c)=\Pr(Y\leq c).
$$

A distribution function has at most countably many discontinuities. For any other threshold choose common continuity points decreasing to it. Right continuity then gives equality at every threshold, which proves the two laws agree.

The finiteness hypothesis also explains why matching every integer moment alone can leave the law undetermined. For a standard normal $Z$, let $f$ be the density of $e^Z$. For $\lvert\varepsilon\rvert\lt 1$, set $f_\varepsilon(x)=f(x)[1+\varepsilon\sin(2\pi\log x)]$ on $x>0$. For every nonnegative integer $k$, the change in its $k$th moment is zero because

$$ \label{eq:mgf-uniq-lognormal}
\mathrm{E}[e^{kZ}\sin(2\pi Z)]
=\mathrm{Im}\,e^{(k+2\pi i)^2/2}
=e^{(k^2-4\pi^2)/2}\sin(2\pi k)=0 .
$$

The case $k=0$ establishes normalization. The densities differ for distinct $\varepsilon$, and each has infinite moment-generating function for $t>0$, since $f_\varepsilon\geq(1-\lvert\varepsilon\rvert)f$ and $\exp(t e^z-z^2/2)$ grows without bound as $z$ increases.
