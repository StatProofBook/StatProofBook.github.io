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


**Theorem:** Let $m$ be a [generative model](/D/gm) for measured data $y$ with model parameters $\theta \in \Theta$, consisting of a parameter of interest $\phi \in \Phi$ and nuisance parameters $\lambda$.

$$ \label{eq:mod-par}
p(y \vert \theta,m) = \mathcal{D}(y; \theta), \quad \theta = (\phi,\lambda) \; .
$$

Suppressing the fixed model $m$, let $\hat{\theta}$ be an estimate of $\theta$, obtained using [maximum-likelihood-estimation](/D/mle).

$$ \label{eq:theta-mle}
\hat{\theta} = \operatorname*{arg\,max}_{\theta} \ln p(y \vert \theta), \quad \hat{\theta} = (\hat{\phi},\hat{\lambda}) \; .
$$

For each candidate value of the scalar parameter $\phi$, let $\hat{\lambda}(\phi)$ maximize $p(y \vert \phi,\lambda)$ over the admissible nuisance parameters. Under the regularity conditions of [Wilks' theorem](/P/llr-wilks), an asymptotic confidence set for $\phi$ is

$$ \label{eq:ci-wilks}
\mathrm{CI}_{1-\alpha}(y) = \left\lbrace \phi \in \Phi \, \vert \, \ln p(y \vert \phi,\hat{\lambda}(\phi)) \geq \ln p(y \vert \hat{\phi},\hat{\lambda}) - \frac{1}{2} \chi^2_{1,1-\alpha} \right\rbrace
$$

where $1-\alpha$ is the confidence level and $\chi^2_{1,1-\alpha}$ is the $(1-\alpha)$-quantile of the [chi-squared distribution](/D/chi2) with 1 [degree of freedom](/D/dof). The set is a [confidence interval](/D/ci) when it is connected, as happens for a concave profile log-likelihood on an interval.


**Proof:** To check coverage, consider the probability that the set contains the true value under repeated sampling.

For each candidate, refit the nuisance parameters and define the [likelihood ratio](/D/lr)

$$ \label{eq:lr}
\Lambda(\phi) = \frac{p(y \vert \phi,\hat{\lambda}(\phi))}{p(y \vert \hat{\phi},\hat{\lambda})} \quad \text{for all} \quad \phi \in \Phi
$$

and compute the [log-likelihood ratio](/D/llr)

$$ \label{eq:llr}
\ln \Lambda(\phi) = \ln p(y \vert \phi,\hat{\lambda}(\phi)) - \ln p(y \vert \hat{\phi},\hat{\lambda}) \; .
$$

[Wilks' theorem](/P/llr-wilks) gives the limiting distribution under a regular null submodel $\Theta_0$ of the full model $\Theta_1$ as the [sample size](/D/samp-size) grows.

$$ \label{eq:wilks}
H_0: \theta \in \Theta_0 \quad \Rightarrow \quad -2 \ln \frac{\operatorname*{max}_{\theta \in \Theta_0} p(y \vert \theta)}{\operatorname*{max}_{\theta \in \Theta_1} p(y \vert \theta)} \xrightarrow{\mathrm d} \chi^2_{\Delta k}
$$

where $\Delta k=\dim(\Theta_1)-\dim(\Theta_0)$. In \eqref{eq:llr}, the full space is $\Theta_1=\Theta$ and the null space at a candidate value $\phi$ is $\Theta_0=\left\lbrace(\phi,\lambda)\in\Theta\right\rbrace$. Fixing one regular scalar parameter leaves the nuisance parameters free and gives $\Delta k = 1$. At the true value of $\phi$ this yields

$$ \label{eq:llr-wilks}
-2 \ln \Lambda(\phi) \xrightarrow{\mathrm d} \chi^2_{1} \; .
$$

Using the [quantile function](/D/qf) $\chi^2_{k,p}$ of the [chi-squared distribution](/D/chi2), the set of candidate values $\phi$ with asymptotic coverage $1-\alpha$ is obtained by retaining those that satisfy

$$ \label{eq:llr-chi2}
-2 \ln \Lambda(\phi) \leq \chi^2_{1,1-\alpha} \; .
$$

Applying \eqref{eq:llr} and rearranging, we can evaluate

$$ \label{eq:llr-chi2-dev}
\begin{split}
-2 \left[ \ln p(y \vert \phi,\hat{\lambda}(\phi)) - \ln p(y \vert \hat{\phi},\hat{\lambda}) \right] &\leq \chi^2_{1,1-\alpha} \\
\ln p(y \vert \phi,\hat{\lambda}(\phi)) - \ln p(y \vert \hat{\phi},\hat{\lambda}) &\geq -\frac{1}{2} \chi^2_{1,1-\alpha} \\
\ln p(y \vert \phi,\hat{\lambda}(\phi)) &\geq \ln p(y \vert \hat{\phi},\hat{\lambda}) - \frac{1}{2} \chi^2_{1,1-\alpha}
\end{split}
$$

which is equivalent to the confidence set in \eqref{eq:ci-wilks}.

Example. Let $(X_i,Y_i)$ be $n$ independent bivariate normal observations with mean $(\phi,\lambda)$, known unit marginal variances and known correlation $\lvert\rho\rvert \lt 1$. The joint fit is $(\bar{X},\bar{Y})$. Let $u=\bar{X}-\phi$ and $v=\bar{Y}-\lambda$. The inverse covariance is

$$ \label{eq:ci-wilks-inv}
\Sigma^{-1}=\frac{1}{1-\rho^2}
\begin{pmatrix}1&-\rho\\-\rho&1\end{pmatrix} \; .
$$

Centering the observations at their sample means cancels the cross terms, because both centered sums vanish. The loss of twice the log-likelihood relative to the joint fit is therefore

$$ \label{eq:ci-wilks-square}
\begin{split}
D(\phi,\lambda)
&=2[\ell(\bar{X},\bar{Y})-\ell(\phi,\lambda)]\\
&=n\begin{pmatrix}u&v\end{pmatrix}\Sigma^{-1}\begin{pmatrix}u\\v\end{pmatrix}\\
&=\frac{n}{1-\rho^2}(u^2-2\rho uv+v^2)\\
&=\frac{n}{1-\rho^2}\left[(1-\rho^2)u^2+(v-\rho u)^2\right] \; .
\end{split}
$$

For a fixed $\phi$ the last square vanishes when $v=\rho u$. Thus, $\hat{\lambda}(\phi)=\bar{Y}-\rho(\bar{X}-\phi)$. Substituting this value and then comparing with the unrestricted nuisance estimate $\bar{Y}$ gives

$$ \label{eq:ci-wilks-compare}
\begin{split}
-2\ln\Lambda(\phi)&=D(\phi,\hat{\lambda}(\phi))
=nu^2+\frac{n(\rho u-\rho u)^2}{1-\rho^2}=n(\bar{X}-\phi)^2,\\
D(\phi,\bar{Y})&=nu^2+\frac{n(0-\rho u)^2}{1-\rho^2}
=\frac{n(\bar{X}-\phi)^2}{1-\rho^2} \; .
\end{split}
$$

At the true value, $\sqrt{n}(\bar{X}-\phi)$ is standard normal, so the profiled statistic has exactly the $\chi^2_1$ law. With $c$ the corresponding $(1-\alpha)$-quantile the profiled interval is $\bar{X}\pm\sqrt{c/n}$. Holding $\lambda$ fixed at $\bar{Y}$ would multiply its half-width by $\sqrt{1-\rho^2}$ and cause undercoverage whenever $\rho \neq 0$.
