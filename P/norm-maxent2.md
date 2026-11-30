---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
date: 2026-11-30 04:56:00

title: "Normal distribution maximizes differential entropy for fixed variance (variational proof)"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Normal distribution"
theorem: "Maximum entropy distribution"

sources:
  - authors: "Ian Goodfellow, Yoshua Bengio and Aaron Courville"
    year: 2016
    title: "Approximate inference"
    in: "Deep Learning, MIT Press"
    pages: "chapter 19, equations 19.48–19.54"
    url: "https://www.deeplearningbook.org/contents/inference.html"

proof_id: "P590"
shortcut: "norm-maxent2"
username: "apolmig"
---


**Theorem:** Let a real random variable have a density $f$, mean $\mu$ and variance $\sigma^2>0$. Its [differential entropy](/D/dent) in nats satisfies

$$ \label{eq:norm-maxent2-bound}
h(f)\le \tfrac12\log(2\pi e\sigma^2).
$$

Equality holds precisely when $f$ is the [normal density](/P/norm-pdf) with mean $\mu$ and variance $\sigma^2$, up to equality almost everywhere.

**Proof:** Write $z=x-\mu$ and put $\phi(t)=-t\log t$ for $t>0$, with $\phi(0)=0$. The constraints on a density $q$ are

$$ \label{eq:norm-maxent2-constraints}
\int_{\mathbb R}q\,\mathrm{d}x=1,\qquad
\int_{\mathbb R}zq\,\mathrm{d}x=0,\qquad
\int_{\mathbb R}z^2q\,\mathrm{d}x=\sigma^2 .
$$

To find a candidate, subtract multiples of these three constraints from the entropy functional. For a positive continuous density $q$ with finite entropy and the prescribed moments, and a smooth perturbation $v$ of compact support, the first variation of the resulting functional is

$$ \label{eq:norm-maxent2-variation}
\int_{\mathbb R}\bigl[-1-\log q(x)-c_0-c_1z-c_2z^2\bigr]v(x)\,\mathrm{d}x .
$$

Making the bracket vanish gives $q(x)=\exp(-1-c_0-c_1z-c_2z^2)$. Integrability requires $c_2>0$. Completing the square gives a [normal density](/P/norm-pdf) with mean $\mu-c_1/(2c_2)$ and variance $1/(2c_2)$. The constraints fix $c_1=0$ and $c_2=1/(2\sigma^2)$, and normalization gives the candidate

$$ \label{eq:norm-maxent2-candidate}
g(x)=\frac{1}{\sqrt{2\pi\sigma^2}}\exp\!\left(-\frac{(x-\mu)^2}{2\sigma^2}\right).
$$

To prove that $g$ is the global maximizer, use the tangent line to the strictly concave function $\phi$ at $g(x)>0$. At every $x$ and for every $t\ge 0$,

$$ \label{eq:norm-maxent2-tangent}
\phi(t)\le\phi(g(x))+\phi^{\prime}(g(x))(t-g(x)),
$$

with equality only at $t=g(x)$. Set $t=f(x)$. The slope $\phi^{\prime}(g(x))=-1-\log g(x)$ is a constant plus a multiple of $z^2$. Its integral against $f-g$ therefore vanishes by $\eqref{eq:norm-maxent2-constraints}$. The right side of $\eqref{eq:norm-maxent2-tangent}$ is integrable because both densities have finite second moments. The bound can thus be integrated even when $h(f)=-\infty$. It gives $h(f)\le h(g)$, with equality only if $f=g$ almost everywhere. Inserting the [entropy of the normal distribution](/P/norm-dent) proves $\eqref{eq:norm-maxent2-bound}$.
