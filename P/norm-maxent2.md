---
layout: proof
mathjax: true

author: "apolmig"
affiliation: ""
e_mail: ""
date: 2026-11-30 04:56:00

title: "Normal distribution maximizes differential entropy for fixed variance (tangent-line proof)"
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

proof_id: "P604"
shortcut: "norm-maxent2"
username: "apolmig"
---


**Theorem:** Let $X$ have a density $f$ on $\mathbb{R}$, mean $\mu$ and finite variance $\sigma^2>0$. Its [differential entropy](/D/dent) in nats satisfies

$$ \label{eq:norm-maxent2-bound}
\mathrm{h}(X)=-\int_{\mathbb{R}}f(x)\ln f(x)\,\mathrm{d}x
\leq\tfrac12\ln(2\pi\sigma^2 e).
$$

Equality holds exactly when $X\sim\mathcal{N}(\mu,\sigma^2)$.


**Proof:** This alternative proof of the [maximum entropy property of the normal distribution](/P/norm-maxent) uses the tangent line to the entropy integrand. Take $Z\sim\mathcal{N}(\mu,\sigma^2)$ with [density](/P/norm-pdf)

$$ \label{eq:norm-maxent2-candidate}
g(x)=\frac{1}{\sqrt{2\pi\sigma^2}}\exp\left[-\frac{(x-\mu)^2}{2\sigma^2}\right].
$$

Set $\phi(t)=-t\ln t$ for $t>0$ and $\phi(0)=0$. Since $\phi^{\prime}(t)=-1-\ln t$ and $\phi^{\prime\prime}(t)=-1/t\lt0$, the tangent at $g(x)>0$ gives

$$ \label{eq:norm-maxent2-tangent}
\phi(f(x))\leq\phi(g(x))+\phi^{\prime}(g(x))[f(x)-g(x)] .
$$

Equality requires $f(x)=g(x)$. At $f(x)=0$ the right side equals $g(x)>0$, so the inequality is strict there as well.

The slope is a quadratic in $x$. To see why its integral against $f-g$ vanishes, put $a=-1+\tfrac12\ln(2\pi\sigma^2)$. We have

$$ \label{eq:norm-maxent2-slope}
\phi^{\prime}(g(x))=a+\frac{(x-\mu)^2}{2\sigma^2}
=a+\frac{\mu^2}{2\sigma^2}-\frac{\mu x}{\sigma^2}+\frac{x^2}{2\sigma^2}.
$$

Both densities have total mass one, first moment $\mu$ and second moment $\sigma^2+\mu^2$. Writing $D(x)=f(x)-g(x)$, we get

$$ \label{eq:norm-maxent2-correction}
\begin{split}
\int_{\mathbb{R}}\phi^{\prime}(g(x))D(x)\,\mathrm{d}x
&=\left(a+\frac{\mu^2}{2\sigma^2}\right)\int D(x)\,\mathrm{d}x
-\frac{\mu}{\sigma^2}\int xD(x)\,\mathrm{d}x\\
&\quad+\frac{1}{2\sigma^2}\int x^2D(x)\,\mathrm{d}x\\
&=\left(a+\frac{\mu^2}{2\sigma^2}\right)(1-1)
-\frac{\mu}{\sigma^2}(\mu-\mu)\\
&\quad+\frac{(\sigma^2+\mu^2)-(\sigma^2+\mu^2)}{2\sigma^2}=0.
\end{split}
$$

The upper bound in $\eqref{eq:norm-maxent2-tangent}$ is integrable by the finite second moments, so the positive part of $\phi(f)$ is integrable even if $\mathrm{h}(X)=-\infty$. Integrating and using the [normal entropy](/P/norm-dent) gives

$$ \label{eq:norm-maxent2-final}
\mathrm{h}(X)\leq\mathrm{h}(Z)+0=\tfrac12\ln(2\pi\sigma^2 e).
$$

The nonnegative difference between the tangent and the integrand integrates to zero only if it vanishes almost everywhere. This is equivalent to $f=g$ almost everywhere.
