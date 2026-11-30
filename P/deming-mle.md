---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
date: 2026-11-30 04:57:00

title: "Maximum likelihood estimation for Deming regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Deming regression"
theorem: "Maximum likelihood estimation"

sources:
  - authors: "B. G. Francq and B. B. Govaerts"
    year: 2014
    title: "Hyperbolic confidence bands of errors-in-variables regression lines applied to method comparison studies"
    in: "Journal de la Société Française de Statistique"
    pages: "155(1), pp. 23–45, section 4.1.1"
    url: "https://www.numdam.org/item/JSFS_2014__155_1_23_0/"

proof_id: "P591"
shortcut: "deming-mle"
username: "apolmig"
---


**Theorem:** Suppose $n\ge 2$ pairs of observations follow the functional Deming model

$$ \label{eq:deming-mle-model}
x_i=\xi_i+\varepsilon_i,\qquad
y_i=\alpha+\beta\xi_i+\delta_i,\qquad
\varepsilon_i\sim\mathcal N(0,\sigma^2),\quad
\delta_i\sim\mathcal N(0,\lambda\sigma^2).
$$

The true inputs $\xi_i$ are unknown fixed parameters. All measurement errors are independent. The variance ratio $\lambda>0$ is known and $\sigma^2>0$. Write $\bar{x}$ and $\bar{y}$ for the sample means, and set

$$ \label{eq:deming-mle-scatter}
S_{xx}=\sum_i(x_i-\bar{x})^2,\quad
S_{xy}=\sum_i(x_i-\bar{x})(y_i-\bar{y}),\quad
S_{yy}=\sum_i(y_i-\bar{y})^2 .
$$

For any fixed $\sigma^2$, if $S_{xy}\ne 0$, the unique [maximum likelihood estimates](/D/mle) of the slope and intercept are

$$ \label{eq:deming-mle-line}
\hat\beta=\frac{S_{yy}-\lambda S_{xx}
+\sqrt{(S_{yy}-\lambda S_{xx})^2+4\lambda S_{xy}^2}}{2S_{xy}},
\qquad \hat\alpha=\bar{y}-\hat\beta\bar{x}.
$$

The fitted true inputs are

$$ \label{eq:deming-mle-inputs}
\hat\xi_i=\frac{\lambda x_i+\hat\beta(y_i-\hat\alpha)}{\lambda+\hat\beta^2}.
$$

The same line estimates hold when the common scale is unknown and a positive scale estimate exists.

**Proof:** From the product of the [normal densities](/P/norm-pdf), the log likelihood is

$$ \label{eq:deming-mle-loglik}
\ell=-n\log(2\pi\sigma^2\sqrt{\lambda})
-\frac{1}{2\sigma^2}\sum_i\left[(x_i-\xi_i)^2+
\frac{(y_i-\alpha-\beta\xi_i)^2}{\lambda}\right].
$$

For fixed $\alpha,\beta$, each summand is strictly convex in $\xi_i$. Setting its derivative to zero gives $\eqref{eq:deming-mle-inputs}$ with $\alpha,\beta$ in place of their estimates. Substitution reduces the sum to $\sum_i(y_i-\alpha-\beta x_i)^2/(\lambda+\beta^2)$. For every slope this is minimized at $\alpha=\bar{y}-\beta\bar{x}$. The remaining criterion is

$$ \label{eq:deming-mle-profile}
Q(\beta)=\frac{S_{yy}-2\beta S_{xy}+\beta^2 S_{xx}}{\lambda+\beta^2}.
$$

Its derivative has the sign of

$$ \label{eq:deming-mle-quadratic}
S_{xy}\beta^2+(\lambda S_{xx}-S_{yy})\beta-\lambda S_{xy}.
$$

For $S_{xy}\ne0$, the two roots have product $-\lambda$ and hence opposite signs. At fixed positive magnitude, $Q$ is smaller for the slope with the sign of $S_{xy}$. On that half-line $Q$ first decreases, then increases as the magnitude grows, since its derivative with respect to magnitude is negative at zero and positive for sufficiently large magnitudes. Thus the root with the sign of $S_{xy}$ is the global minimum. Solving $\eqref{eq:deming-mle-quadratic}$ gives $\eqref{eq:deming-mle-line}$.

When $S_{xy}=0$, equation $\eqref{eq:deming-mle-profile}$ is a weighted average of $S_{yy}/\lambda$ and $S_{xx}$, with weights $\lambda$ and $\beta^2$. If $S_{yy}<\lambda S_{xx}$, the unique minimizing slope is zero. If $S_{yy}=\lambda S_{xx}$, every finite slope minimizes $Q$. If $S_{yy}>\lambda S_{xx}$, the infimum is approached only as the slope magnitude tends to infinity, corresponding to the vertical line through the centroid.

Finally, when a finite minimizing line exists, write $Q_{\min}$ for its criterion value. If $\sigma^2$ is also unknown and $Q_{\min}>0$, maximizing $\eqref{eq:deming-mle-loglik}$ in the scale gives $\hat\sigma^2=Q_{\min}/(2n)$. If $Q_{\min}=0$, the likelihood is unbounded as the scale decreases to zero.
