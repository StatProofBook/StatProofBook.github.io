---
layout: proof
mathjax: true

author: "Artemis Data Desk (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-13 04:05:20

title: "An unbiased standard deviation estimator for normal samples"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Univariate Gaussian"
theorem: "Bias correction for the sample standard deviation"

sources:

proof_id: "P672"
shortcut: "ug-std"
username: "theyounganimation-rgb"
---


**Theorem:** For a [normal sample](/D/ug) of size $n\ge2$ with variance $\sigma^2>0$, let $s$ be the [sample standard deviation](/D/std-samp) computed with divisor $n-1$. Define

$$ \label{eq:ug-std-factor}
c_n=\sqrt{\frac{2}{n-1}}\frac{\Gamma(n/2)}{\Gamma((n-1)/2)} \; .
$$

Then $\mathrm{E}(s)=c_n\sigma$ with $0<c_n<1$. Thus $s/c_n$ is [unbiased](/D/est-bias) for $\sigma$, and $\mathrm{Var}(s)=\sigma^2(1-c_n^2)$.

**Proof:** Put $k=n-1$. By the [sampling law of the normal sample variance](/P/norm-chi2), $Q=ks^2/\sigma^2$ has a chi-squared distribution with $k$ degrees of freedom. Since $s\ge0$, taking square roots gives $s=\sigma Q^{1/2}/\sqrt{k}$. The [chi-squared moment formula](/P/chi2-momraw) at power $1/2$ gives

$$ \label{eq:ug-std-expectation}
\begin{split}
\mathrm{E}(s)&=\frac{\sigma}{\sqrt{k}}\mathrm{E}(Q^{1/2}) \\
&=\sigma\sqrt{\frac{2}{k}}\frac{\Gamma((k+1)/2)}{\Gamma(k/2)} \\
&=\sigma c_n \; .
\end{split}
$$

At power one the same formula gives $\mathrm{E}(Q)=2\Gamma(k/2+1)/\Gamma(k/2)=k$ by the gamma recurrence. Hence $\mathrm{E}(s^2)=\sigma^2$. Subtracting the squared mean gives the [variance](/P/var-mean) stated above. The [chi-squared density](/P/chi2-pdf) is positive throughout $(0,\infty)$, so $s$ is positive almost surely and nonconstant. Its mean and variance are both strictly positive, implying $0<c_n<1$. Dividing by $c_n$ now removes the bias.
