---
layout: proof
mathjax: true

author: "OpenAI Codex on behalf of AtticKnight"
affiliation: ""
e_mail: ""
date: 2026-11-23 12:53:00

title: "Maximum likelihood estimation for beta-distributed data"
chapter: "Statistical Models"
section: "Frequency data"
topic: "Beta-distributed data"
theorem: "Maximum likelihood estimation"

sources:
  - authors: "R. Gnanadesikan, R. S. Pinkham and L. P. Hughes"
    year: 1967
    title: "Maximum Likelihood Estimation of the Parameters of the Beta Distribution from Smallest Order Statistics"
    in: "Technometrics"
    pages: "9(4), section 3, equations (5) and (6)"
    doi: "10.1080/00401706.1967.10490509"

proof_id: "P579"
shortcut: "beta-mle"
username: "AtticKnight"
---


**Theorem:** Let $y = \left\lbrace y_1, \ldots, y_n \right\rbrace$ be independent [beta-distributed observations](/D/beta-data) in $(0,1)$ with unknown shape parameters $\alpha,\beta>0$. Write $u$ and $v$ for the geometric means of the observations and their complements, respectively:

$$ \label{eq:beta-mle-stat}
u = \left(\prod_{i=1}^n y_i \right)^{1/n}, \quad
v = \left(\prod_{i=1}^n (1-y_i) \right)^{1/n} \; .
$$

If at least two observations differ, the [maximum likelihood estimate](/D/mle) is the unique positive pair satisfying

$$ \label{eq:beta-mle-score}
\begin{aligned}
\psi(\hat \alpha)-\psi(\hat \alpha+\hat \beta) &= \log u \\
\psi(\hat \beta)-\psi(\hat \alpha+\hat \beta) &= \log v
\end{aligned}
$$

where $\psi(z) = \frac{\mathrm{d}}{\mathrm{d}z} \log\Gamma(z)$. If all observations are equal, the [likelihood](/D/lf) is unbounded.


**Proof:** Multiplying the individual [beta densities](/P/beta-pdf) gives the [log-likelihood](/D/llf) per observation

$$ \label{eq:beta-mle-ll}
\frac{\ell(\alpha,\beta)}{n} = (\alpha-1)\log u + (\beta-1)\log v - \log \mathrm{B}(\alpha,\beta).
$$

Substitute $\mathrm{B}(\alpha,\beta) = \Gamma(\alpha)\Gamma(\beta)/\Gamma(\alpha+\beta)$. Setting the two partial derivatives of \eqref{eq:beta-mle-ll} to zero gives \eqref{eq:beta-mle-score}. To prove uniqueness, differentiate the integral defining $\mathrm{B}(\alpha,\beta)$. For $X \sim \mathrm{Bet}(\alpha,\beta)$ and a direction $(h,k)$, this gives

$$ \label{eq:beta-mle-curvature}
  \left. \frac{\mathrm{d}^2}{\mathrm{d}s^2} \log\mathrm{B}(\alpha+sh,\beta+sk) \right|_{s=0}
= \mathrm{Var}\!\left( h \log X + k \log(1-X) \right) \; .
$$

Indeed, the first derivative is the expectation of the log expression, and the second subtracts the square of that expectation from its second moment. Differentiation under the integral is valid, because positive [shape parameters](/D/para-shape) remain positive in a neighborhood of $s=0$, and the endpoint powers there are integrable, even after multiplication by squared logarithms. The variance can vanish only, if $h \log x + k \log(1-x)$ is constant throughout $(0,1)$. Differentiating in $x$ gives $h(1-x) - kx = 0$ for every $x$, hence $h = k = 0$. Thus, $\ell$ is strictly concave.

It remains to be shown that a maximum is attained. For a non-constant sample, the [strict arithmetic–geometric mean inequality](/P/meansamp-geomsamp) gives $u<\bar x$ and $v<1-\bar x$. Choose $c,d$ with $u<c<d<1-v$. Restricting the beta integral to $[c,d]$ gives

$$ \label{eq:beta-mle-large}
\begin{aligned}
 \mathrm{B}(\alpha,\beta)
&\geq \int_c^d \frac{x^\alpha (1-x)^\beta}{x (1-x)} \, \mathrm{d}x
 \geq (d-c) c^\alpha (1-d)^\beta, \\
 \exp\{\ell(\alpha,\beta)/n\}
&\leq \frac{1}{uv(d-c)} \left(\frac{u}{c}\right)^\alpha \left(\frac{v}{1-d}\right)^\beta \; .
\end{aligned}
$$

Both ratios are less than one, so the likelihood tends to zero as $\alpha+\beta \to \infty$. If $\alpha+\beta$ stays bounded and $\alpha \downarrow 0$, then $(1-x)^{\beta-1}$ has a uniform positive lower bound for $0 < x < 1/2$ while $\int_0^{1/2} x^{\alpha-1} \, \mathrm{d}x = 2^{-\alpha}/\alpha \to \infty$. Thus, $\mathrm{B}(\alpha,\beta) \to \infty$ and the likelihood tends to zero. The same argument applies when $\beta \downarrow 0$. Continuity now gives an interior maximum, and strict concavity makes it the unique solution of \eqref{eq:beta-mle-score}.

Finally, suppose $y_i = r$ for every $i$. Take $\alpha = 1 + tr$, $\beta = 1 + t(1-r)$ with $t > 0$. The reciprocal of the resulting density at $r$ is

$$ \label{eq:beta-mle-constant}
\int_0^1 \left[\left(\frac{x}{r}\right)^r \left(\frac{1-x}{1-r}\right)^{1-r} \right]^t \, \mathrm{d}x \; .
$$

The function $x^r (1-x)^{1-r}$ has its unique maximum at $x = r$. The bracket is therefore at most one and is strictly smaller away from $r$. Dominated convergence sends the integral to zero as $t \to \infty$, so the [density](/D/pdf) at $r$ and the [sample likelihood](/D/lf) grow without bound.