---
layout: proof
mathjax: true

author: "Alexander D. Bolton"
affiliation: "The Book of Statistical Proofs"
e_mail: "StatProofBook@gmail.com"
date: 2025-07-23 00:00:00

title: "Minimum detectable effect in a one-sample t-test"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Univariate Gaussian"
theorem: "Minimum detectable effect in a one-sample t-test"

sources:
  - authors: "Sylvain Chabé-Ferret"
    year: 2025
    title: "Power Analysis"
    in: "Statistical Tools for Causal Inference"
    pages: "retrieved on 2025-07-05"
    url: "https://chabefer.github.io/STCI/Power.html"
  - authors: "Alexander D. Bolton"
    year: 2025
    title: "Power analysis, minimum detectable effect and minimum required sample size for a one-sample t-test"
    in: "The Book of Statistical Proofs"
    pages: "P511, original combined proof"
    url: "https://github.com/StatProofBook/StatProofBook.github.io/blob/7ab6fbd11df1a21c65b0b092b089bd8df419dfd4/P/ug-ttest1power.md"

proof_id: "P600"
shortcut: "ug-ttest1mde"
username: "alexanderdbolton"
---


**Theorem:** Consider a [one-sample t-test](/P/ug-ttest1) based on $n\geq 2$ independent $\mathcal{N}(\mu,\sigma^2)$ observations. Fix a planning value $\sigma>0$, a [significance level](/D/alpha) $\alpha$ and a target [power](/D/power) $1-\beta$ with $0<\alpha<1-\beta<1$. Write $\Phi$ for the [standard normal distribution function](/P/norm-cdf) and $z_p=\Phi^{-1}(1-p)$ for the upper-tail [standard normal quantile](/P/norm-qf).

Under the [normal approximation to power](/P/ug-ttest1power), the [minimum detectable effect](/D/mde) for the upper one-sided test of $H_0:\mu\leq\mu_0$ is

$$ \label{eq:mde-one-sided}
\delta_1=\frac{\sigma}{\sqrt{n}}(z_\alpha+z_\beta) \; .
$$

For the two-sided test of $H_0:\mu=\mu_0$, the minimum detectable absolute difference is

$$ \label{eq:mde-two-sided}
\delta_2=\frac{\sigma}{\sqrt{n}}\lambda_2 \; ,
$$

where $\lambda_2$ is the unique positive solution of

$$ \label{eq:mde-root}
\Phi(\lambda_2-z_{\alpha/2})+\Phi(-\lambda_2-z_{\alpha/2})=1-\beta \; .
$$

Neglecting rejection in the opposite tail gives the planning approximation $\delta_2\approx \sigma(z_{\alpha/2}+z_\beta)/\sqrt{n}$.


**Proof:** Let $\delta$ be the positive difference $\mu-\mu_0$ for the upper test or the magnitude $\lvert\mu-\mu_0\rvert$ for the two-sided test. In either case $\lambda=\delta\sqrt{n}/\sigma$ increases with $\delta$.

For the [one-sided power](/P/ug-ttest1power), strict increase of the [standard normal distribution function](/P/norm-cdf) gives

$$ \label{eq:one-sided-power-threshold}
\begin{split}
\Phi(\lambda-z_\alpha)\geq 1-\beta
&\iff \lambda-z_\alpha \geq \Phi^{-1}(1-\beta) \\
&\iff \lambda \geq z_\alpha+z_\beta \\
&\iff \delta \geq \frac{\sigma}{\sqrt{n}}(z_\alpha+z_\beta) \; .
\end{split}
$$

Since $1-\beta>\alpha=\Phi(-z_\alpha)$, we have $z_\beta>-z_\alpha$. The threshold is positive, and equality gives \eqref{eq:mde-one-sided}.

For the [two-sided power](/P/ug-ttest1power), put $c=z_{\alpha/2}>0$. With $\phi$ the [standard normal density](/P/norm-pdf), [differentiating the distribution function](/P/pdf-cdf) gives

$$ \label{eq:mde-monotone}
\begin{split}
\frac{\mathrm{d}}{\mathrm{d}\lambda}
\left[\Phi(\lambda-c)+\Phi(-\lambda-c)\right]
&= \phi(\lambda-c)-\phi(-\lambda-c) \\
&= \phi(\lambda-c)-\phi(\lambda+c) \; .
\end{split}
$$

For $\lambda>0$ this is positive because $(\lambda+c)^2-(\lambda-c)^2=4\lambda c>0$ and $\phi(x)$ decreases as $x^2$ increases. The power is continuous, equals $\alpha$ at zero and tends to one as $\lambda$ increases without bound. It therefore reaches $1-\beta$ at exactly one positive $\lambda_2$ and stays above the target thereafter. Solving $\delta\sqrt{n}/\sigma=\lambda_2$ gives \eqref{eq:mde-two-sided}.

If the second term in \eqref{eq:mde-root} is omitted, the equation becomes $\Phi(\lambda-c)=1-\beta$, giving $\lambda=c+z_\beta$. At this value the omitted term is positive, so this shortcut gives an upper bound on $\delta_2$ within the normal approximation.
