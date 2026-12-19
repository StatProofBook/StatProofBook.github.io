---
layout: proof
mathjax: true

author: "Alexander D. Bolton"
affiliation: "The Book of Statistical Proofs"
e_mail: "StatProofBook@gmail.com"
date: 2025-07-23 00:00:00

title: "Statistical power of a one-sample t-test"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Univariate Gaussian"
theorem: "Statistical power of a one-sample t-test"

sources:
  - authors: "Sylvain Chabé-Ferret"
    year: 2025
    title: "Power Analysis"
    in: "Statistical Tools for Causal Inference"
    pages: "retrieved on 2025-07-05"
    url: "https://chabefer.github.io/STCI/Power.html"

proof_id: "P511"
shortcut: "ug-ttest1power"
username: "alexanderdbolton"
---


**Theorem:** Let $Y_1,\ldots,Y_n$ be [i.i.d.](/D/iid) observations from $\mathcal{N}(\mu,\sigma^2)$ with $n\geq 2$ and $\sigma>0$. Consider a [one-sample t-test](/P/ug-ttest1) at [significance level](/D/alpha) $0<\alpha<1$. Let $\Phi$ be the [standard normal distribution function](/P/norm-cdf) and write $z_p=\Phi^{-1}(1-p)$ for its upper-tail [quantile](/P/norm-qf).

For $\mu=\mu_0+\delta$, put $\lambda=\delta\sqrt{n}/\sigma$. In the large-sample normal approximation, the [power](/D/power) of the upper [one-sided](/D/test-tail) test of $H_0:\mu\leq\mu_0$ against $H_1:\mu>\mu_0$ is

$$ \label{eq:power-one-sided}
\widetilde{\kappa}_1(\lambda)=\Phi(\lambda-z_\alpha) \; .
$$

For the [two-sided](/D/test-tail) test of $H_0:\mu=\mu_0$ against $H_1:\mu\neq\mu_0$, the corresponding approximation is

$$ \label{eq:power-two-sided}
\widetilde{\kappa}_2(\lambda)
=\Phi(\lambda-z_{\alpha/2})+\Phi(-\lambda-z_{\alpha/2}) \; .
$$

These approximations replace the sample standard deviation by $\sigma$ and the critical t-quantiles by normal quantiles. They lead to planning formulas for the [minimum detectable effect](/P/ug-ttest1mde) and the [minimum required sample size](/P/ug-ttest1mrss).


**Proof:** The [one-sample t-statistic](/P/ug-ttest1) uses the [sample mean](/D/mean-samp) $\bar{Y}$ and [unbiased sample variance](/D/var-samp) $s^2$. Adding and subtracting $\mu$ gives

$$ \label{eq:t-statistic}
\begin{split}
T &= \frac{\bar{Y}-\mu_0}{s/\sqrt{n}} \\
&= \frac{\sigma}{s}\left(
\frac{\bar{Y}-\mu}{\sigma/\sqrt{n}}+
\frac{(\mu-\mu_0)\sqrt{n}}{\sigma}\right)
= \frac{\sigma}{s}(Z+\lambda) \; .
\end{split}
$$

Here $Z=\sqrt{n}(\bar{Y}-\mu)/\sigma$ is [standard normal](/D/snorm) because the [sample mean is normal](/P/norm-lincomb) with mean $\mu$ and variance $\sigma^2/n$. At $\mu=\mu_0$, $T$ has a [t-distribution with $n-1$ degrees of freedom](/P/ug-ttest1). We approximate $T$ by $Z+\lambda$ and its null critical values by the corresponding standard normal quantiles.

For the upper one-sided test, the rejection event becomes $Z+\lambda>z_\alpha$. By symmetry of the [normal density](/P/norm-pdf),

$$ \label{eq:one-sided-power-final}
\begin{split}
\widetilde{\kappa}_1(\lambda)
&= \mathrm{Pr}(Z>z_\alpha-\lambda) \\
&= 1-\Phi(z_\alpha-\lambda)
= \Phi(\lambda-z_\alpha) \; .
\end{split}
$$

This is increasing in $\lambda$, so its maximum over the null $\lambda\leq 0$ is $\Phi(-z_\alpha)=\alpha$.

For the two-sided test, write $c=z_{\alpha/2}>0$. Rejection in either tail suffices. The events are disjoint, so their [probabilities add](/P/prob-add):

$$ \label{eq:two-sided-power-prob}
\begin{split}
\widetilde{\kappa}_2(\lambda)
&= \mathrm{Pr}\big((Z+\lambda>c)\cup(Z+\lambda<-c)\big) \\
&= \mathrm{Pr}(Z>c-\lambda)+\mathrm{Pr}(Z<-c-\lambda) \\
&= 1-\Phi(c-\lambda)+\Phi(-c-\lambda) \\
&= \Phi(\lambda-c)+\Phi(-\lambda-c) \; .
\end{split}
$$

At $\lambda=0$ the two terms each equal $\alpha/2$. Changing the sign of $\lambda$ interchanges them. For positive effects, omitting the lower tail gives the further approximation $\Phi(\lambda-c)$, which understates the two-tail expression by $\Phi(-\lambda-c)$.
