---
layout: proof
mathjax: true

author: "apolmig with Codex (AI agent)"
affiliation: ""
e_m ail: ""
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

proof_id: "P597"
shortcut: "mgf-uniq"
username: "apolmig"
---


**Theorem:** Let $X$ and $Y$ be real [random variables](/D/rvar). Suppose their [moment-generating functions](/D/mgf) are finite and equal for every $t$ in some open interval containing zero. Then $X$ and $Y$ have the [same distribution](/D/dist).


**Proof:** Choose $a > 0$ with $[-a,a]$ inside that interval. Write $\mu$ for the law of $X$ and $\lambda$ for the law of $Y$. For either law $\rho$,

$$ \label{eq:mgf-uniq-bound}
\int e^{a\vert x\vert}\,\mathrm{d}\rho(x)
\leq \int (e^{ax}+e^{-ax})\,\mathrm{d}\rho(x)< \infty \; .
$$

Define $F_\rho(z)=\int e^{zx}\,\mathrm{d}\rho(x)$ for $\vert\mathrm{Re}(z)\vert < a$. Fix such a $z$ and choose $b$ with $\vert\mathrm{Re}(z)\vert < b < a$. For complex $h$ with $0 < \vert h\vert < b-\vert\mathrm{Re}(z)\vert$, integrate the derivative of $s \mapsto e^{(z+sh)x}$ from $0$ to $1$. The difference quotient and its point-wise limit are

$$ \label{eq:mgf-quotient}
\frac{e^{(z+h)x}-e^{zx}}{h}
=x\int_0^1 e^{(z+sh)x}\,\mathrm{d}s
\to xe^{zx} \quad \text{as} \quad h \to 0 \; .
$$

For $0\leq s \leq 1$ we have $\vert\mathrm{Re}(z+sh)\vert\leq b$. Thus,

$$ \label{eq:mgf-domination}
\begin{split}
\left\vert\frac{e^{(z+h)x}-e^{zx}}{h}\right\vert
&\leq \vert x\vert e^{b\vert x\vert}\\
&= e^{a\vert x\vert}\vert x\vert e^{-(a-b)\vert x\vert}
\leq\frac{e^{a\vert x\vert}}{e(a-b)} \; .
\end{split}
$$

The last inequality follows by maximizing $u e^{-(a-b)u}$ over $u \geq 0$. By $\eqref{eq:mgf-uniq-bound}$, the bound is integrable. Therefore, dominated convergence gives

$$ \label{eq:mgf-derivative}
F_\rho^{\prime}(z)=\lim_{h\to 0}\int\frac{e^{(z+h)x}-e^{zx}}{h}\,\mathrm{d}\rho(x)
=\int xe^{zx}\,\mathrm{d}\rho(x) \; .
$$

Thus, both transforms are holomorphic on the connected strip. They agree on $(-a,a)$, a set with an accumulation point at zero. The identity theorem for holomorphic functions gives equality throughout the strip. In particular, on the imaginary axis, the [characteristic functions](/D/cf) agree,

$$ \label{eq:mgf-uniq-fourier}
\varphi_\mu(t)=F_\mu(it)=F_\lambda(it)=\varphi_\lambda(t)
\quad \text{for all} \quad t \in \mathbb{R} \; .
$$

To recover the laws, let $W$ have law $\rho$ and let $Z$ be an [independent](/D/ind) [standard normal](/D/snorm). For $\sigma > 0$, the Gaussian Fourier formula is

$$ \label{eq:mgf-kernel}
g_\sigma(u)=\frac{1}{\sigma\sqrt{2\pi}}e^{-u^2/(2\sigma^2)}
=\frac{1}{2\pi}\int_{\mathbb{R}}e^{-itu}e^{-\sigma^2t^2/2}\,\mathrm{d}t \; .
$$

Indeed, setting $v=\sigma t$ in the integral gives $1/(\sigma\sqrt{2\pi})$ times the [standard normal characteristic function](/P/snorm-cf) at $-u/\sigma$. Given $W = x$, the density of $W+\sigma Z$ is $g_\sigma(y-x)$. [Averaging](/D/prob-marg) over $W$ and applying $\eqref{eq:mgf-kernel}$ gives the mixture density

$$ \label{eq:mgf-uniq-smooth}
\begin{split}
f_{\rho,\sigma}(y)
&=\int g_\sigma(y-x)\,\mathrm{d}\rho(x)\\
&=\frac{1}{2\pi}\int\left[\int_{\mathbb{R}} e^{-it(y-x)}e^{-\sigma^2t^2/2}\,\mathrm{d}t\right]\mathrm{d}\rho(x)\\
&=\frac{1}{2\pi}\int_{\mathbb{R}}e^{-ity}e^{-\sigma^2t^2/2}
\left[\int e^{itx}\,\mathrm{d}\rho(x)\right]\mathrm{d}t\\
&=\frac{1}{2\pi}\int_{\mathbb{R}}e^{-ity}e^{-\sigma^2t^2/2}\varphi_\rho(t)\,\mathrm{d}t \; .
\end{split}
$$

Fubini's theorem applies, because the integral of the absolute value before the factor $1/(2\pi)$ is $\int_{\mathbb{R}}e^{-\sigma^2t^2/2}\,\mathrm{d}t=\sqrt{2\pi}/\sigma$. By $\eqref{eq:mgf-uniq-fourier}$, the [densities](/D/pdf) for $\mu$ and $\lambda$ coincide for every $\sigma > 0$.

Take $Z$ independent of $(X,Y)$. At a common continuity point $c$ of the two [distribution functions](/D/cdf), $X$ and $Y$ each equal $c$ with probability zero. The indicators of $X+\sigma Z\leq c$ and $Y+\sigma Z\leq c$ converge [almost surely](/D/almost-sure) to the respective indicators for $X$ and $Y$. Bounded convergence yields

$$ \label{eq:mgf-uniq-cdf}
\begin{split}
\mathrm{Pr}(X\leq c)&=\lim_{\sigma\downarrow 0}\mathrm{Pr}(X+\sigma Z\leq c)\\
&=\lim_{\sigma\downarrow 0}\mathrm{Pr}(Y+\sigma Z\leq c)=\mathrm{Pr}(Y\leq c) \; .
\end{split}
$$

Each distribution function has at most countably many discontinuities. For any other $c$, choose common continuity points decreasing to $c$. Right-continuity gives equality there as well, so the two laws agree.