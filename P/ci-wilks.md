---
layout: proof
mathjax: true

author: "Joram Soch"
affiliation: "BCCN Berlin"
e_mail: "joram.soch@bccn-berlin.de"
date: 2020-02-19 17:15:00

title: "Construction of confidence intervals using Wilks' theorem"
chapter: "General Theorems"
section: "Estimation theory"
topic: "Interval estimates"
theorem: "Construction of confidence intervals using Wilks' theorem"

sources:
  - authors: "Wikipedia"
    year: 2020
    title: "Confidence interval"
    in: "Wikipedia, the free encyclopedia"
    pages: "retrieved on 2020-02-19"
    url: "https://en.wikipedia.org/wiki/Confidence_interval#Methods_of_derivation"
  - authors: "Wikipedia"
    year: 2020
    title: "Likelihood-ratio test"
    in: "Wikipedia, the free encyclopedia"
    pages: "retrieved on 2020-02-19"
    url: "https://en.wikipedia.org/wiki/Likelihood-ratio_test#Definition"
  - authors: "Wikipedia"
    year: 2020
    title: "Wilks' theorem"
    in: "Wikipedia, the free encyclopedia"
    pages: "retrieved on 2020-02-19"
    url: "https://en.wikipedia.org/wiki/Wilks%27_theorem"
  - authors: "D. J. Venzon and S. H. Moolgavkar"
    year: 1988
    title: "A method for computing profile-likelihood-based confidence intervals"
    in: "Journal of the Royal Statistical Society: Series C"
    pages: "vol. 37, no. 1, pp. 87-94"
    doi: "10.2307/2347496"
    url: "https://doi.org/10.2307/2347496"

proof_id: "P56"
shortcut: "ci-wilks"
username: "JoramSoch"
---


**Theorem:** Let $m$ be a [generative model](/D/gm) for measured data $y$ with model parameters $\theta \in \Theta$, consisting of a parameter of interest $\phi \in \Phi$ and nuisance parameters $\lambda \in \Lambda$:

$$ \label{eq:mod-par}
m: p(y|\theta) = \mathcal{D}(y; \theta), \quad \theta = \left\lbrace \phi, \lambda \right\rbrace \; .
$$

Further, let $\hat{\theta}$ be an estimate of $\theta$, obtained using [maximum-likelihood-estimation](/D/mle):

$$ \label{eq:theta-mle}
\hat{\theta} = \operatorname*{arg\,max}_{\theta} \log p(y|\theta), \quad \hat{\theta} = \left\lbrace \hat{\phi}, \hat{\lambda} \right\rbrace \; .
$$

For each candidate value of the scalar parameter $\phi$, let $\hat\lambda_\phi$ maximize $p(y\mid\phi,\lambda)$ over the admissible nuisance parameters. Under the regularity conditions of [Wilks' theorem](/P/llr-wilks), an asymptotic confidence set for $\phi$ is

$$ \label{eq:ci-wilks}
\mathrm{CI}_{1-\alpha}(y) = \left\lbrace \phi \, \vert \, \log p(y|\phi,\hat{\lambda}_\phi) \geq \log p(y|\hat{\phi},\hat{\lambda}) - \frac{1}{2} \chi^2_{1,1-\alpha} \right\rbrace
$$

where $1-\alpha$ is the confidence level and $\chi^2_{1,1-\alpha}$ is the $(1-\alpha)$-quantile of the [chi-squared distribution](/D/chi2) with 1 [degree of freedom](/D/dof). The set is a [confidence interval](/D/ci) when it is connected, as happens for a concave profile log-likelihood on an interval.


**Proof:** The [confidence interval](/D/ci) is defined as the interval that, under infinitely repeated [random experiments](/D/rexp), contains the true parameter value with a certain probability.

Let us define the [likelihood ratio](/D/lr)

$$ \label{eq:lr}
\Lambda(\phi) = \frac{p(y|\phi,\hat{\lambda}_\phi)}{p(y|\hat{\phi},\hat{\lambda})} \quad \text{for all} \quad \phi \in \Phi
$$

and compute the [log-likelihood ratio](/D/llr)

$$ \label{eq:llr}
\log \Lambda(\phi) = \log p(y|\phi,\hat{\lambda}_\phi) - \log p(y|\hat{\phi},\hat{\lambda}) \; .
$$

[Wilks' theorem](/P/llr-wilks) gives the limiting distribution under a regular null submodel $\Theta_0$ of the full model $\Theta_1$ as the [sample size](/D/samp-size) grows:

$$ \label{eq:wilks}
H_0: \theta \in \Theta_0 \quad \Rightarrow \quad -2 \log \frac{\operatorname*{max}_{\theta \in \Theta_0} p(y|\theta)}{\operatorname*{max}_{\theta \in \Theta_1} p(y|\theta)} \xrightarrow{\mathrm d} \chi^2_{\Delta k}
$$

where $\Delta k=\dim(\Theta_1)-\dim(\Theta_0)$. In \eqref{eq:llr}, the full space is $\Theta_1=\Theta$ and the null space at a candidate value $\phi$ is $\Theta_0=\lbrace(\phi,\lambda)\in\Theta\rbrace$. Fixing one regular scalar parameter leaves the nuisance parameters free and gives $\Delta k=1$. At the true value of $\phi$ this yields

$$ \label{eq:llr-wilks}
-2 \log \Lambda(\phi) \xrightarrow{\mathrm d} \chi^2_1 \; .
$$

Using the [quantile function](/D/qf) $\chi^2_{k,p}$ of the [chi-squared distribution](/D/chi2), the set of candidate values $\phi$ with asymptotic coverage $1-\alpha$ is obtained by retaining those that satisfy

$$ \label{eq:llr-chi2}
-2 \log \Lambda(\phi) \leq \chi^2_{1,1-\alpha} \; .
$$

Applying \eqref{eq:llr} and rearranging, we can evaluate

$$ \label{eq:llr-chi2-dev}
\begin{split}
-2 \left[ \log p(y|\phi,\hat{\lambda}_\phi) - \log p(y|\hat{\phi},\hat{\lambda}) \right] &\leq \chi^2_{1,1-\alpha} \\
\log p(y|\phi,\hat{\lambda}_\phi) - \log p(y|\hat{\phi},\hat{\lambda}) &\geq -\frac{1}{2} \chi^2_{1,1-\alpha} \\
\log p(y|\phi,\hat{\lambda}_\phi) &\geq \log p(y|\hat{\phi},\hat{\lambda}) - \frac{1}{2} \chi^2_{1,1-\alpha}
\end{split}
$$

which is equivalent to the confidence set in \eqref{eq:ci-wilks}.

For example, consider independent bivariate normal observations $(X_i,Y_i)$ with mean $(\phi,\lambda)$, unit marginal variances and known correlation $\rho$ with $-1<\rho<1$. The joint fit is $(\bar X,\bar Y)$. Maximizing over the second mean with the first fixed gives $\hat\lambda_\phi=\bar Y-\rho(\bar X-\phi)$, and the profiled statistic reduces to $n(\bar X-\phi)^2$. At the true value this is exactly chi-squared with one degree of freedom. Holding the second mean fixed at $\bar Y$ would instead give $n(\bar X-\phi)^2/(1-\rho^2)$ and a narrower interval whenever $\rho\ne0$.
