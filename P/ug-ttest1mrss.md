---
layout: proof
mathjax: true

author: "Alexander D. Bolton"
affiliation: "The Book of Statistical Proofs"
e_mail: "StatProofBook@gmail.com"
date: 2025-07-23 00:00:00

title: "Minimum required sample size for a one-sample t-test"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Univariate Gaussian"
theorem: "Minimum required sample size for a one-sample t-test"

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

proof_id: "P601"
shortcut: "ug-ttest1mrss"
username: "alexanderdbolton"
---


**Theorem:** Consider a [one-sample t-test](/P/ug-ttest1) for independent $\mathcal{N}(\mu,\sigma^2)$ observations. Fix a planning value $\sigma>0$, an effect size $\delta>0$ and a target [power](/D/power) $1-\beta$ above the [significance level](/D/alpha), with $0<\alpha<1-\beta<1$. Write $\Phi$ for the [standard normal distribution function](/P/norm-cdf) and $z_p=\Phi^{-1}(1-p)$.

For the upper one-sided test of $H_0:\mu\leq\mu_0$, take $\delta=\mu-\mu_0$. For the two-sided test of $H_0:\mu=\mu_0$, take $\delta=\lvert\mu-\mu_0\rvert$. Define the two [detection thresholds](/P/ug-ttest1mde) by

$$ \label{eq:mrss-thresholds}
\begin{split}
\lambda_1 &= z_\alpha+z_\beta \; , \\
\Phi(\lambda_2-z_{\alpha/2})+\Phi(-\lambda_2-z_{\alpha/2})
&= 1-\beta \qquad (\lambda_2>0) \; .
\end{split}
$$

Under the [normal approximation to power](/P/ug-ttest1power), the [minimum required sample size](/D/mrss) for test $j\in\{1,2\}$ is

$$ \label{eq:mrss-minimum}
n_j=\max\left\{2,\left\lceil\frac{\sigma^2\lambda_j^2}{\delta^2}\right\rceil\right\} \; .
$$

Here $\lceil x\rceil$ denotes the smallest integer at least $x$. This is a planning calculation, and the normal approximation can be inaccurate for small samples.


**Proof:** For fixed $n$, the [minimum detectable effect](/P/ug-ttest1mde) is $\sigma\lambda_j/\sqrt{n}$. Power increases with effect size in the direction of the alternative. Thus the power target holds for all effects of size at least $\delta$ exactly when

$$ \label{eq:mrss-power}
\delta\geq\frac{\sigma\lambda_j}{\sqrt{n}} \; .
$$

Both $\delta$ and $\lambda_j$ are positive, so multiplying by $\sqrt{n}/\delta$ and squaring preserves the inequality:

$$ \label{eq:mrss-square}
\sqrt{n}\geq\frac{\sigma\lambda_j}{\delta}
\quad\iff\quad
n\geq\frac{\sigma^2\lambda_j^2}{\delta^2} \; .
$$

Rounding this lower bound up gives the least integer satisfying the power constraint. The [unbiased sample variance](/D/var-samp) in the t-statistic also requires $n\geq 2$. Taking the larger of the two bounds proves \eqref{eq:mrss-minimum}.

Substituting $\lambda_1$ gives the one-sided formula

$$ \label{eq:mrss-one-sided}
n_1=\max\left\{2,\left\lceil
\frac{\sigma^2(z_\alpha+z_\beta)^2}{\delta^2}
\right\rceil\right\} \; .
$$

For the two-sided test, [omitting the opposite tail](/P/ug-ttest1mde) replaces $\lambda_2$ by the larger value $z_{\alpha/2}+z_\beta$. This gives the shortcut

$$ \label{eq:mrss-two-sided}
\widetilde{n}_2=\max\left\{2,\left\lceil
\frac{\sigma^2(z_{\alpha/2}+z_\beta)^2}{\delta^2}
\right\rceil\right\}\geq n_2 \; .
$$
