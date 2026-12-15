---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
date: 2026-11-30 01:42:00

title: "Derivation of the Akaike information criterion"
chapter: "Model Selection"
section: "Classical information criteria"
topic: "Akaike information criterion"
theorem: "Derivation"

sources:
  - authors: "Hirotugu Akaike"
    year: 1974
    title: "A new look at the statistical model identification"
    in: "IEEE Transactions on Automatic Control"
    pages: "vol. 19, no. 6, pp. 716-723"
    doi: "10.1109/TAC.1974.1100705"
    url: "https://doi.org/10.1109/TAC.1974.1100705"
  - authors: "Gerda Claeskens and Nils Lid Hjort"
    year: 2008
    title: "Akaike's information criterion"
    in: "Model Selection and Model Averaging"
    pages: "Sections 2.2-2.3, pp. 23-31"
    doi: "10.1017/CBO9780511790485.003"
    url: "https://doi.org/10.1017/CBO9780511790485.003"

proof_id: "P583"
shortcut: "aic-der"
username: "apolmig"
---


**Theorem:** Let $X$ and $Y$ be independent samples of $n$ independent observations from the same density $f_{\theta_0}$ in a model with $k$ free parameters. Write $\ell_X(\theta)=\sum_{i=1}^n\log f_\theta(X_i)$ for the [log-likelihood](/D/llf), and let $\hat\theta$ be its [maximum likelihood estimator](/D/mle), fitted using $X$.

Assume $k$ is fixed, the true parameter is interior, and the fitted maximum is interior and consistent. The model has common support and finite, nonsingular Fisher information. Assume the expected log-likelihoods below are finite and derivatives may pass under the density integral. At the fitted maximum assume the normalized score expansion in $\eqref{eq:aic-score}$ has a remainder tending to zero in mean square, and the two log-likelihood expansions in $\eqref{eq:aic-quadratic}$ have remainders tending to zero in absolute mean.

Then the expected [Akaike information criterion](/D/aic) estimates the expected [deviance](/D/dev) on the fresh sample $Y$ as $n$ increases,

$$ \label{eq:aic-der}
\mathrm{E}_X\!\left[-2\ell_X(\hat\theta)+2k\right]
=\mathrm{E}_{X,Y}\!\left[-2\ell_Y(\hat\theta)\right]+o(1)
\quad\text{as } n\to\infty.
$$

**Proof:** Let $q(\theta)=\mathrm{E}[\log f_\theta(X_1)]$, taking the expectation under the true parameter $\theta_0$. Conditional on the training data, $\hat\theta$ is fixed and each $Y_i$ is a fresh draw, so $\mathrm{E}[\ell_Y(\hat\theta)\mid X]=nq(\hat\theta)$. Moreover, $q(\theta_0)-q(\theta)$ is the [Kullback-Leibler divergence](/D/kl) from $f_{\theta_0}$ to $f_\theta$. This identifies the predictive target in \eqref{eq:aic-der}.

Write $s(x)=\nabla_\theta\log f_\theta(x)$ evaluated at $\theta_0$. Differentiating $\int f_\theta(x)\,\mathrm{d}x=1$ once gives $\mathrm{E}[s(X_1)]=0$. Differentiating twice and using $\nabla^2 f=f\bigl(\nabla^2\log f+(\nabla\log f)(\nabla\log f)^\top\bigr)$ gives the per-observation information identity

$$ \label{eq:aic-information}
I=\mathrm{E}[s(X_1)s(X_1)^\top]=-\nabla^2 q(\theta_0).
$$

Let $Z=n^{-1/2}\sum_{i=1}^n s(X_i)$ and $h=\sqrt n(\hat\theta-\theta_0)$. Independence of the observations and the zero score mean give $\mathrm{E}[ZZ^\top]=I$. Expanding the fitted score about the true parameter and replacing the normalized negative Hessian by its limit $I$ gives

$$ \label{eq:aic-score}
0=n^{-1/2}\nabla\ell_X(\hat\theta)=Z-Ih+r_s.
$$

The score remainder satisfies $\mathrm{E}\lVert r_s\rVert^2\to0$ by assumption. Then $h=I^{-1}Z+I^{-1}r_s$. Since $\mathrm{E}\lVert Z\rVert^2=\operatorname{tr}(I)$ is finite, the Cauchy-Schwarz inequality gives $\mathrm{E}[Z^\top I^{-1}r_s]=o(1)$.

Next expand the training log-likelihood and the mean fresh-sample log-likelihood about $\theta_0$. The training score contributes the linear term $Z^\top h$. The fresh-sample linear term vanishes because $\nabla q(\theta_0)=0$. Using \eqref{eq:aic-information} for the common quadratic term gives

$$ \label{eq:aic-quadratic}
\begin{split}
\ell_X(\hat\theta)-\ell_X(\theta_0)
  &= Z^\top h-\tfrac12 h^\top I h+r_X,\\
nq(\hat\theta)-nq(\theta_0)
  &= -\tfrac12 h^\top I h+r_q.
\end{split}
$$

The likelihood remainder assumption gives $\mathrm{E}\lvert r_X\rvert+\mathrm{E}\lvert r_q\rvert\to0$. Subtract the second line of \eqref{eq:aic-quadratic} from the first and use $\mathrm{E}[\ell_X(\theta_0)]=nq(\theta_0)$. By \eqref{eq:aic-score}, the expected advantage of evaluating the fitted model on its training sample is

$$ \label{eq:aic-optimism}
\begin{split}
\mathrm{E}[\ell_X(\hat\theta)-nq(\hat\theta)]
 &= \mathrm{E}[Z^\top h]+o(1)\\
 &= \operatorname{tr}\!\left(I^{-1}\mathrm{E}[ZZ^\top]\right)+o(1)\\
 &= k+o(1).
\end{split}
$$

Multiplying by $-2$ and moving the resulting penalty $2k$ to the training side proves \eqref{eq:aic-der}.

For example, consider fitting a single normal mean with known variance $\sigma^2$. The expected training residual sum of squares is $(n-1)\sigma^2$, since centering at $\bar X$ subtracts $n(\bar X-\mu)^2$ from the sum centered at the true mean $\mu$. For each fresh observation, independence gives $\mathrm{E}[(Y_i-\bar X)^2]=\sigma^2+\sigma^2/n$, so the expected fresh-sample sum is $(n+1)\sigma^2$. Dividing the difference by $\sigma^2$ gives exactly two units of deviance for this one fitted parameter.
