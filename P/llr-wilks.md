---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
date: 2026-11-30 08:28:00

title: "Wilks' theorem for nested regular models"
chapter: "General Theorems"
section: "Frequentist statistics"
topic: "Likelihood theory"
theorem: "Wilks' theorem"

sources:
  - authors: "S. S. Wilks"
    year: 1938
    title: "The large-sample distribution of the likelihood ratio for testing composite hypotheses"
    in: "The Annals of Mathematical Statistics"
    pages: "vol. 9, no. 1, pp. 60-62"
    doi: "10.1214/aoms/1177732360"
    url: "https://doi.org/10.1214/aoms/1177732360"
  - authors: "Charles J. Geyer"
    year: 2026
    title: "Stat 5421 Notes: Likelihood Inference"
    in: "University of Minnesota"
    pages: "Sections 7.1-7.2, Nested Models and The Tests"
    url: "https://www.stat.umn.edu/geyer/5421/notes/likelihood.html"

proof_id: "P599"
shortcut: "llr-wilks"
username: "apolmig"
---


**Theorem:** Let $\ell_n=\log L_n$ be the [log-likelihood](/D/llf) of $n$ observations in a regular model with $p$ parameters. Suppose the true parameter $\theta_0$ lies in the null submodel $\Theta_0$ and is an interior point of the full parameter space $\Theta$. Near $\theta_0$, the null submodel is a smooth embedded submanifold without boundary of dimension $q<p$. Let $\hat\theta$ and $\tilde\theta$ maximize $\ell_n$ in $\Theta$ and $\Theta_0$, respectively.

Use smooth local coordinates centered at $\theta_0$ in which the null restricts the last $p-q$ coordinates to zero. Write $T=\mathbb R^q\times\lbrace0\rbrace^{p-q}$ for that coordinate subspace. Assume both fitted parameters are within $O_p(n^{-1/2})$ of the origin, meaning that their distances multiplied by $\sqrt n$ are bounded in probability. Assume there is a positive definite information matrix $I$ and a normalized score vector $\Delta_n$ such that

$$ \label{eq:wilks-expansion}
\ell_n(h/\sqrt n)-\ell_n(0)
=h^\top\Delta_n-\tfrac12 h^\top I h+o_p(1),
\qquad \Delta_n\xrightarrow{\mathrm d}\mathcal N_p(0,I).
$$

Here the remainder $o_p(1)$ tends to zero in probability uniformly over each fixed bounded set of $h$. Under these conditions, the [likelihood ratio](/D/lr) satisfies

$$ \label{eq:wilks-limit}
-2\log\frac{L_n(\tilde\theta)}{L_n(\hat\theta)}
=2\{\ell_n(\hat\theta)-\ell_n(\tilde\theta)\}
\ \xrightarrow{\mathrm{d}}\ \chi^2_{p-q}.
$$

**Proof:** For example, with independent identically distributed observations, the score limit follows from the multivariate central limit theorem when the individual scores have mean zero and covariance $I$. Taylor's formula gives the uniform remainder in \eqref{eq:wilks-expansion} if the negative Hessian divided by $n$ converges in probability to $I$ uniformly over those local neighborhoods.

Put $z_n=I^{-1/2}\Delta_n$ and $u=I^{1/2}h$, using the symmetric positive square root. Completing the square gives

$$ \label{eq:wilks-square}
h^\top\Delta_n-\tfrac12 h^\top I h
=\tfrac12\lVert z_n\rVert^2-\tfrac12\lVert u-z_n\rVert^2.
$$

In the full model the quadratic is maximized at $u=z_n$. In the null model $u$ ranges over $S=I^{1/2}T$, and its maximizer is the orthogonal projection $P_Sz_n$. Both quadratic maximizers are bounded in probability, as are the rescaled likelihood maximizers by assumption. On any fixed ball containing them, the difference between each likelihood maximum and its quadratic maximum is bounded by the supremum of the absolute remainder in \eqref{eq:wilks-expansion}. Taking a sufficiently large ball makes the probability that any maximizer lies outside arbitrarily small. Consequently,

$$ \label{eq:wilks-residual}
2\{\ell_n(\hat\theta)-\ell_n(\tilde\theta)\}
=\lVert z_n-P_Sz_n\rVert^2+o_p(1).
$$

The limit of $z_n$ is standard normal in $\mathbb R^p$. In an orthonormal basis adapted to $S$, the residual keeps exactly $p-q$ independent standard normal coordinates. The sum of their squares has the [chi-squared distribution](/D/chi2) in \eqref{eq:wilks-limit}.

For a finite-sample example, let $X_1,\ldots,X_n$ be independent $\mathcal N_p(\mu,\Sigma)$ observations with known positive definite $\Sigma$. Test $A\mu=a$ with $A$ of full row rank $r$. The unrestricted fit is $\bar X$. For the restricted fit, minimize $(\mu-\bar X)^\top\Sigma^{-1}(\mu-\bar X)$ subject to $A\mu=a$. With multiplier vector $\gamma$, stationarity gives $\Sigma^{-1}(\mu-\bar X)+A^\top\gamma=0$. Substituting $\mu=\bar X-\Sigma A^\top\gamma$ into the constraint yields

$$ \label{eq:wilks-normal-fit}
(A\Sigma A^\top)\gamma=A\bar X-a,\qquad
\tilde\mu=\bar X-\Sigma A^\top(A\Sigma A^\top)^{-1}(A\bar X-a).
$$

The matrix inverted here is positive definite since $A$ has full row rank. Putting this fit into the normal log-likelihood gives

$$ \label{eq:wilks-normal}
-2\log\frac{L_n(\tilde\mu)}{L_n(\bar X)}
=n(A\bar X-a)^\top(A\Sigma A^\top)^{-1}(A\bar X-a).
$$

Under the null, $\sqrt n(A\bar X-a)$ is exactly normal with covariance $A\Sigma A^\top$. Thus \eqref{eq:wilks-normal} has the $\chi^2_r$ distribution for every $n$.
