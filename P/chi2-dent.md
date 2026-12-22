---
layout: proof
mathjax: true

author: "Winston"
affiliation: ""
e_mail: ""
date: 2026-12-12 10:31:48

title: "Differential entropy of the chi-squared distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Chi-squared distribution"
theorem: "Differential entropy"

sources:
  - authors: "Ahmed, E. A., El-Morshedy, M., Al-Essa, L. A. and Eliwa, M. S."
    year: 2023
    title: "Statistical Inference on the Entropy Measures of Gamma Distribution under Progressive Censoring: EM and MCMC Algorithms"
    in: "Mathematics"
    pages: "vol. 11, no. 10, article 2298, section 1, eqs. (1), (5) and (6)"
    doi: "10.3390/math11102298"

proof_id: "P621"
shortcut: "chi2-dent"
---


**Theorem:** Let $X$ follow a [chi-squared distribution](/D/chi2) with $k>0$ degrees of freedom and set $a=k/2$. Its [differential entropy](/D/dent) in nats is

$$ \label{eq:chi2-dent}
h_k = a + \ln (2\Gamma(a)) + (1-a)\,\psi(a) \; ,
$$

where $\psi(a)=\Gamma^{\prime}(a)/\Gamma(a)$ is the digamma function. In particular,

$$ \label{eq:chi2-dent-step}
h_{k+2}-h_k = \ln a - \psi(a) > 0 \; .
$$


**Proof:** Write $f$ for the [density](/P/chi2-pdf) of $X$, using its [gamma representation](/P/chi2-gam) for non-integer degrees of freedom. For $q>0$ with $s=1+q(a-1)>0$, substituting $u=qx/2$ gives

$$ \label{eq:chi2-dent-power}
\begin{split}
I(q) &= \int_0^\infty f(x)^q \,\mathrm{d}x
= \frac{1}{2^{aq}\Gamma(a)^q} \int_0^\infty x^{s-1} e^{-qx/2} \,\mathrm{d}x \\
&= 2^{1-q} \frac{\Gamma(s)}{q^s \Gamma(a)^q} \; .
\end{split}
$$

Both restrictions hold in a neighborhood of $q=1$. Choose $\delta>0$ so that $I(1-2\delta)$ and $I(1+2\delta)$ are finite. For $\lvert q-1\rvert\leq\delta$ and $x>0$, the inequality $\ln t\leq t^\delta/\delta$ for $t\geq 1$, applied to $f(x)$ or its reciprocal, gives

$$ \label{eq:chi2-dent-envelope}
f(x)^q \lvert\ln f(x)\rvert
\leq \frac{f(x)^{1-2\delta}+f(x)^{1+2\delta}}{\delta} \; .
$$

This integrable bound permits differentiation under the integral, including when $k=1$ and $f$ is unbounded at zero. Since $I(1)=1$ and $s(1)=a$,

$$ \label{eq:chi2-dent-derivative}
\begin{split}
h_k &= -I'(1) = -\left.\frac{\mathrm{d}}{\mathrm{d}q}\ln I(q)\right|_{q=1} \\
&= \ln 2 + \ln\Gamma(a) - (a-1)\psi(a) + a \; .
\end{split}
$$

Increasing $k$ by two replaces $a$ by $a+1$. Subtracting the two expressions using $\Gamma(a+1)=a\Gamma(a)$ and $\psi(a+1)=\psi(a)+1/a$ leaves $\ln a-\psi(a)$. Finally, $Y=X/2$ has a [gamma distribution](/P/gam-scal) with shape $a$ and rate one. Its [mean](/P/gam-mean) is $a$ and its [logarithmic expectation](/P/gam-logmean) is $\psi(a)$. Since $Y$ is nonconstant and the logarithm is strictly concave, [Jensen's inequality](/P/jens-ineq) gives $\psi(a)=\mathrm{E}[\ln Y]<\ln\mathrm{E}[Y]=\ln a$.
