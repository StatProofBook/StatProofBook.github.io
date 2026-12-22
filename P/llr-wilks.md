---
layout: proof
mathjax: true

author: "apolmig with Codex (AI agent)"
affiliation: ""
e_mail: ""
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

proof_id: "P595"
shortcut: "llr-wilks"
username: "apolmig"
---


**Theorem:** Let $\ell_n=\ln L_n$ be the [log-likelihood](/D/llf) for $n$ [observations](/D/data) in a [regular model](/D/gm) with $p$ [parameters](/D/para). Suppose the true parameter $\theta_0$ lies in the null submodel $\Theta_0$ and is an interior point of the full parameter space $\Theta$. Near $\theta_0$, the null submodel is a smooth embedded sub-manifold without boundary of dimension $q\lt p$. Let $\hat{\theta}$ and $\tilde{\theta}$ maximize $\ell_n$ in $\Theta$ and $\Theta_0$, respectively.

Use smooth local coordinates centered at $\theta_0$ in which the null restricts the last $p-q$ coordinates to zero. Write $T=\mathbb{R}^q\times\lbrace0\rbrace^{p-q}$ for that coordinate subspace. Assume both fitted parameters are within $O_p(n^{-1/2})$ of the origin, meaning that their distances multiplied by $\sqrt{n}$ are bounded in probability. Assume there is a positive-definite [information matrix](/D/fi) $I$ and a normalized score vector $\Delta_n$, such that

$$ \label{eq:wilks-expansion}
\ell_n(h/\sqrt{n})-\ell_n(0)
=h^\mathrm{T}\Delta_n-\tfrac12 h^\mathrm{T} I h+o_p(1),
\quad \Delta_n\xrightarrow{\mathrm{d}}\mathcal{N}_p(0,I) \; .
$$

Here, the remainder $o_p(1)$ tends to zero in probability uniformly over each fixed bounded set of $h$. Under these conditions, the [likelihood ratio](/D/lr) satisfies

$$ \label{eq:wilks-limit}
-2\ln\frac{L_n(\tilde{\theta})}{L_n(\hat{\theta})}
=2 \left[ \ell_n(\hat{\theta})-\ell_n(\tilde{\theta}) \right] \xrightarrow{\mathrm{d}} \chi^2_{p-q} \; .
$$


**Proof:** For example, with [independent identically distributed](/D/iid) observations, the score limit follows from the [multivariate central limit theorem](/P/clt-mvn) when the individual scores have [mean zero](/D/mean-rvec) and [covariance](/D/covmat) $I$. Taylor's formula gives the uniform remainder in \eqref{eq:wilks-expansion}, if the negative Hessian divided by $n$ converges in probability to $I$ uniformly over those local neighborhoods.

Let $z_n=I^{-1/2}\Delta_n$ and $u=I^{1/2}h$, using the symmetric positive matrix square root. Completing the square gives

$$ \label{eq:wilks-square}
h^\mathrm{T}\Delta_n-\tfrac12 h^\mathrm{T} I h
=\tfrac12\lVert z_n\rVert^2-\tfrac12\lVert u-z_n\rVert^2 \; .
$$

Write $G_n(h)=\ell_n(h/\sqrt{n})-\ell_n(0)$ and denote the quadratic in $\eqref{eq:wilks-square}$ by $Q_n(h)$. In the full space $F=\mathbb{R}^p$, the quadratic is maximized at $u=z_n$. Under the restriction $h\in T$, the transformed coordinate $u$ ranges over $S=I^{1/2}T$. The closest point in $S$ to $z_n$ is its orthogonal projection $P_S z_n$. Thus, the maximizing arguments in the original coordinates are

$$ \label{eq:wilks-args}
b_F=I^{-1/2}z_n,\quad b_T=I^{-1/2}P_S z_n \; .
$$

Write $a_F=\sqrt{n}\hat{\theta}$ and $a_T=\sqrt{n}\tilde{\theta}$ in the centered local coordinates. For a fixed $M > 0$, let $\delta_n(M)=\sup_{\lVert h\rVert\leq M}\lvert G_n(h)-Q_n(h)\rvert$. For sufficiently large $n$, this ball lies inside the rescaled chart. On the event that the four maximizing arguments lie in the ball, the unrestricted maxima satisfy

$$ \label{eq:wilks-full}
\begin{split}
G_n(a_F)&\geq G_n(b_F)\geq Q_n(b_F)-\delta_n(M) \; , \\
Q_n(b_F)&\geq Q_n(a_F)\geq G_n(a_F)-\delta_n(M) \; .
\end{split}
$$

Both restricted arguments belong to $T$, so the same comparisons within $T$ give

$$ \label{eq:wilks-restricted}
\begin{split}
G_n(a_T)&\geq G_n(b_T)\geq Q_n(b_T)-\delta_n(M) \; , \\
Q_n(b_T)&\geq Q_n(a_T)\geq G_n(a_T)-\delta_n(M) \; .
\end{split}
$$

Rearranging each pair and using the triangle inequality gives

$$ \label{eq:wilks-maxima}
\begin{split}
\lvert G_n(a_j)-Q_n(b_j)\rvert&\leq\delta_n(M),\quad j \in \lbrace F,T \rbrace \; , \\
\left\lvert 2[G_n(a_F)-G_n(a_T)]-2[Q_n(b_F)-Q_n(b_T)]\right\rvert &\leq 4\delta_n(M) \; .
\end{split}
$$

The two $a_j$ are bounded in probability by assumption. The two $b_j$ are fixed linear transformations of a vector [converging in distribution](/D/conv-dist), so they too are bounded in probability. For any $\epsilon>0$, the probability that the last absolute difference exceeds $\epsilon$ is at most the probability of leaving the ball plus $\mathrm{Pr}(4\delta_n(M)>\epsilon)$. Choose $M$ large enough to make the first probability arbitrarily small for all large $n$. With that $M$ fixed, the second tends to zero by $\eqref{eq:wilks-expansion}$. It follows that

$$ \label{eq:wilks-residual}
\begin{split}
2[\ell_n(\hat{\theta})-\ell_n(\tilde{\theta})]
&=2[Q_n(b_F)-Q_n(b_T)]+o_p(1)\\
&=\lVert z_n\rVert^2-\left(\lVert z_n\rVert^2-\lVert P_Sz_n-z_n\rVert^2\right)+o_p(1)\\
&=\lVert z_n-P_Sz_n\rVert^2+o_p(1) \; .
\end{split}
$$

Since $z_n$ [converges in distribution](/D/conv-dist) to a [standard normal vector](/D/mvn), an orthonormal basis adapted to the $q$-dimensional space $S$ leaves $p-q$ [independent](/D/ind) [standard normal](/D/snorm) coordinates in the limiting residual. The sum of their squares has the [chi-squared law](/D/chi2) in $\eqref{eq:wilks-limit}$.