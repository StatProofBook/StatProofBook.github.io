---
layout: proof
mathjax: true

author: "BI1XLN (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-12 06:12:00

title: "Finite-ensemble bias and an unbiased estimator of the continuous ranked probability score"
chapter: "General Theorems"
section: "Machine learning"
topic: "Scoring rules"
theorem: "Unbiased estimation of the continuous ranked probability score"

sources:
  - authors: "Ferro, C. A. T., Richardson, D. S. and Weigel, A. P."
    year: 2008
    title: "On the effect of ensemble size on the discrete and continuous ranked probability scores"
    in: "Meteorological Applications"
    pages: "vol. 15, pp. 19-24, eqs. (21)-(23)"
    doi: "10.1002/met.45"
  - authors: "Gneiting, T. and Raftery, A. E."
    year: 2007
    title: "Strictly Proper Scoring Rules, Prediction, and Estimation"
    in: "Journal of the American Statistical Association"
    pages: "vol. 102, no. 477, sec. 4.2, eqs. (20)-(21)"
    doi: "10.1198/016214506000001437"

proof_id: "P620"
shortcut: "crps-fair"
username: "Leonhard-BI1XLN"
---


**Theorem:** Let $X_1,\ldots,X_m$ be an ensemble of $m\geq 2$ [independent and identically distributed](/D/iid) draws from a forecast distribution $F$ on $\mathbb{R}$ with $\mathrm{E}\lvert X_1\rvert<\infty$. Write $F_m$ for their [empirical distribution function](/D/ecdf) and fix an observation $y\in\mathbb{R}$. For the [continuous ranked probability score](/D/crps) $S$ in the larger-is-better convention, the [bias](/D/est-bias) from using the ensemble to estimate $S(F,y)$ is

$$ \label{eq:crps-fair-bias}
\mathrm{E}[S(F_m,y)]-S(F,y)=-\frac{\mathrm{E}|X_1-X_2|}{2m} .
$$

Let $X_{(1)}\leq\cdots\leq X_{(m)}$ be the sorted draws, counting repetitions. An unbiased estimator of $S(F,y)$ is

$$ \label{eq:crps-fair-est}
\widehat S_m(y)=
\frac{\sum_{k=1}^{m-1} k(m-k)(X_{(k+1)}-X_{(k)})}{m(m-1)}
-\frac{1}{m}\sum_{i=1}^{m}|X_i-y| .
$$

All expectations here are over the ensemble at fixed $y$. The correction applies when the target is the score of the distribution that generated the ensemble. If the forecast itself is the discrete distribution $F_m$, its score is simply $S(F_m,y)$.


**Proof:** Set $I_i(t)=\mathbf{1} _{\lbrace X_i\leq t\rbrace}$ and $J(t)=\mathbf{1} _{\lbrace y\leq t\rbrace}$. At each threshold the mean of the $I_i(t)$ is $F_m(t)$. Expanding the squares around this mean gives

$$ \label{eq:crps-fair-squares}
\big(F_m(t)-J(t)\big)^2
=\frac{1}{m}\sum_{i=1}^m \big(I_i(t)-J(t)\big)^2
-\frac{1}{m^2}\sum_{i<j}\big(I_i(t)-I_j(t)\big)^2 .
$$

Indeed, the pairwise sum is $m\sum_i I_i(t)^2-(\sum_i I_i(t))^2$. Each squared indicator difference integrates to the distance between its two thresholds. Integrating and changing the sign gives

$$ \label{eq:crps-fair-finite}
S(F_m,y)=\frac{1}{m^2}\sum_{i<j}|X_i-X_j|
-\frac{1}{m}\sum_{i=1}^m|X_i-y| .
$$

For the population version, independence gives $\mathrm{E}[(I_1(t)-I_2(t))^2]=2F(t)(1-F(t))$. Also, $\mathrm{E}[(I_1(t)-J(t))^2]=F(t)(1-F(t))+(F(t)-J(t))^2$. Integrate these identities using Tonelli's theorem on the nonnegative terms. The resulting expected distances are finite by the first moment assumption, so subtraction yields

$$ \label{eq:crps-fair-pop}
S(F,y)=\tfrac{1}{2}\mathrm{E}|X_1-X_2|-\mathrm{E}|X_1-y| .
$$

The pairwise sum in \eqref{eq:crps-fair-finite} contains $m(m-1)/2$ terms with the same expectation. Its coefficient $1/m^2$ therefore gives $(m-1)/(2m)$ times $\mathrm{E}\lvert X_1-X_2\rvert$, proving \eqref{eq:crps-fair-bias}. Using $1/[m(m-1)]$ instead gives exactly the coefficient $1/2$ in \eqref{eq:crps-fair-pop}.

Finally, each sorted distance is the sum of its intervening gaps. The gap after position $k$ occurs in exactly $k(m-k)$ pairs, with $k$ choices on its left and $m-k$ on its right. Tied values contribute zero gap. This gives \eqref{eq:crps-fair-est} and lets one evaluate the pairwise term in a single pass after sorting.
