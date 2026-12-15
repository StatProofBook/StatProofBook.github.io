---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
date: 2026-11-30 02:10:23

title: "Existence of a proper conjugate prior for an exponential family"
chapter: "General Theorems"
section: "Probability theory"
topic: "Exponential family"
theorem: "Existence of a conjugate prior"

sources:
  - authors: "Persi Diaconis and Donald Ylvisaker"
    year: 1979
    title: "Conjugate Priors for Exponential Families"
    in: "The Annals of Statistics"
    pages: "vol. 7, no. 2, pp. 269-281, Theorem 1"
    doi: "10.1214/aos/1176344611"
    url: "https://www.cs.columbia.edu/~blei/fogm/2020F/readings/DiaconisYlvisaker1979.pdf"

proof_id: "P586"
shortcut: "expfam-prior"
username: "apolmig"
---


**Theorem:** Let the density of an observation $X$ with respect to a fixed measure be

$$ \label{eq:expfam-model}
f_\eta(x)=h(x)\exp\!\bigl(\eta^\top T(x)-A(\eta)\bigr),
$$

where the normalizing function $A$ is finite on the nonempty open natural parameter space $\Theta\subseteq\mathbb R^d$. Let $C$ be the closed convex hull of the support of $T(X)$. Assume that $C$ has nonempty interior. For any $m$ in this interior and any $\nu>0$, there exists a proper [prior density](/D/prior) on $\Theta$, with respect to Lebesgue measure, of the form

$$ \label{eq:expfam-prior}
\pi(\eta\mid \nu,m)
=\frac{\exp\!\bigl(\nu(\eta^\top m-A(\eta))\bigr)}{Z(\nu,m)}.
$$

This family is [conjugate](/D/prior-conj). After $n$ independent observations with statistics $t_i=T(x_i)$ in $C$, the updated parameters are

$$ \label{eq:expfam-update}
\nu_n=\nu+n,\qquad m_n=\frac{\nu m+\sum_{i=1}^n t_i}{\nu+n}.
$$

**Proof:** First we show that the normalizing integral $Z(\nu,m)$ is finite. Fix $\eta_0\in\Theta$ and write $P_0$ for the law in \eqref{eq:expfam-model} at $\eta_0$. All the densities are positive wherever $h$ is positive, so the support used to define $C$ is the same at every parameter. Put $v=\eta-\eta_0$. Taking the ratio of the normalizing integrals in \eqref{eq:expfam-model} gives

$$ \label{eq:expfam-tilt}
\exp\!\bigl(A(\eta)-A(\eta_0)-v^\top m\bigr)
=\mathrm{E}_{0}\!\left[\exp\!\bigl(v^\top(T(X)-m)\bigr)\right].
$$

Because $m$ is interior, $C$ contains a ball of radius $2r>0$ about $m$. In every unit direction $u$, some point $t$ of the support has $u^\top(t-m)>r$. Otherwise the entire closed convex hull would lie in the half-space $u^\top(t-m)\le r$, which cannot contain that ball.

Continuity gives a neighborhood of $u$ on the unit sphere and a neighborhood of $t$ on which the projection still exceeds $r/2$ for every such pair. The latter neighborhood has positive $P_0$-probability for $T(X)$ because $t$ is a support point. The unit sphere is compact, so finitely many of the direction neighborhoods cover it. Let $p>0$ be the smallest of the corresponding probabilities. For each $v\ne0$, take the neighborhood containing $v/\lVert v\rVert$. The expectation in \eqref{eq:expfam-tilt} is at least $p\exp(r\lVert v\rVert/2)$. Thus

$$ \label{eq:expfam-bound}
\exp\!\bigl(\nu(\eta^\top m-A(\eta))\bigr)
\le p^{-\nu}\exp\!\bigl(\nu(\eta_0^\top m-A(\eta_0))\bigr)
    \exp\!\bigl(-\nu r\lVert\eta-\eta_0\rVert/2\bigr).
$$

The bound also holds at $v=0$ because $p\le1$. Its radial exponential is integrable on $\mathbb R^d$, so its integral over $\Theta$ is finite. The kernel on the left is strictly positive on the nonempty open set $\Theta$. Its integral is therefore positive as well, proving that \eqref{eq:expfam-prior} defines a probability density.

For the update, multiply the prior by the [likelihood](/D/lf). The terms depending on $\eta$ are proportional to

$$ \label{eq:expfam-posterior}
\exp\!\left(\eta^\top\left(\nu m+\sum_{i=1}^n t_i\right)-(\nu+n)A(\eta)\right).
$$

This is the kernel in \eqref{eq:expfam-prior} with the parameters in \eqref{eq:expfam-update}. They still give a proper density. Choose a ball centered at $m$ inside $C$. Replacing $m$ in the update formula by each point of that ball, while keeping the $t_i$ fixed, gives a ball centered at $m_n$ with its radius scaled by $\nu/(\nu+n)$. Each resulting point is a convex combination of points in $C$. Hence $m_n$ is interior and the integrability result applies again.

For example, a Bernoulli model has natural parameter $\eta=\log(p_1/(1-p_1))$ for success probability $p_1$. Here $A(\eta)=\log(1+\exp(\eta))$ and $0<m<1$. Changing from $\eta$ to $p_1$ in \eqref{eq:expfam-prior} multiplies the density by the Jacobian $1/[p_1(1-p_1)]$, giving a [beta distribution](/D/beta) with shapes $\nu m$ and $\nu(1-m)$. Equation \eqref{eq:expfam-update} adds the observed successes and failures to the respective shapes. At the boundary $m=0$, the canonical kernel tends to one as $\eta\to-\infty$ and its integral diverges.
