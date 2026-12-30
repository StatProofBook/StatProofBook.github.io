---
layout: proof
mathjax: true

author: "apolmig"
affiliation: ""
e_mail: ""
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

proof_id: "P598"
shortcut: "expfam-prior"
username: "apolmig"
---


**Theorem:** Consider a [canonical exponential family](/D/expfam) with density $f_\eta(x)=h(x)\exp[\eta^\mathrm{T}T(x)-A(\eta)]$ relative to $\lambda$, and nonempty open natural parameter space $\Theta\subseteq\mathbb{R}^d$. Let $C$ be the closed convex hull of the support of $T(X)$ and suppose it has nonempty interior. For $m\in\mathrm{int}(C)$ and $\nu>0$, define the following kernel, normalizer and [prior density](/D/prior) on $\Theta$.

$$ \label{eq:expfam-prior}
\begin{split}
K(\eta;\nu,m)&=\exp[\nu(\eta^\mathrm{T}m-A(\eta))],\\
Z(\nu,m)&=\int_\Theta K(\eta;\nu,m)\,\mathrm{d}\eta,\qquad
\pi(\eta\mid\nu,m)=\frac{K(\eta;\nu,m)}{Z(\nu,m)}.
\end{split}
$$

Then $0\lt Z(\nu,m)\lt\infty$, so the prior is proper with respect to Lebesgue measure. This family is [conjugate](/D/prior-conj). For independent observations $x_1,\ldots,x_n$ from the model with $0\lt h(x_i)\lt\infty$ and $t_i=T(x_i)\in C$, the posterior parameters are

$$ \label{eq:expfam-update}
\nu_n=\nu+n,\qquad m_n=\frac{\nu m+\sum_{i=1}^{n}t_i}{\nu+n}.
$$


**Proof:** Fix $\eta_0\in\Theta$, write $\mathrm{E}^{(0)}$ for expectation under $f_{\eta_0}$ and set $v=\eta-\eta_0$. The normalizers of the sampling densities give

$$ \label{eq:expfam-tilt}
\begin{split}
\exp[A(\eta)-A(\eta_0)]
&=\frac{\int h(x)\exp[\eta^\mathrm{T}T(x)]\,\mathrm{d}\lambda(x)}
{\int h(x)\exp[\eta_0^\mathrm{T}T(x)]\,\mathrm{d}\lambda(x)}\\
&=\int \exp[v^\mathrm{T}T(x)]h(x)
\exp[\eta_0^\mathrm{T}T(x)-A(\eta_0)]\,\mathrm{d}\lambda(x)\\
&=\mathrm{E}^{(0)}\left[\exp[v^\mathrm{T}T(X)]\right].
\end{split}
$$

Multiplying by $\exp[-v^\mathrm{T}m]$ centers the statistic at $m$. We need a lower bound on this centered expectation that holds in every direction.

Choose $r>0$ with the closed ball of radius $2r$ around $m$ in $C$. For every unit vector $u$, some support point $t$ satisfies $u^\mathrm{T}(t-m)>r$. Otherwise the closed half-space defined by $u^\mathrm{T}(t-m)\leq r$ would contain $C$, yet exclude $m+2ru$.

By continuity, there are neighborhoods $U$ of $u$ on the unit sphere and $B$ of $t$ such that $w^\mathrm{T}(s-m)>r/2$ whenever $w\in U$ and $s\in B$. By the definition of support, $\mathrm{Pr}^{(0)}(T(X)\in B)>0$. Compactness gives a finite cover $U_1,\ldots,U_l$ of the sphere. Let $p>0$ be the smallest of the probabilities for their corresponding sets $B_j$.

For $v\neq0$, choose $j$ with $v/\lVert v\rVert\in U_j$. Restricting the expectation to $T(X)\in B_j$ gives

$$ \label{eq:expfam-direction}
\begin{split}
\exp[A(\eta)-A(\eta_0)-v^\mathrm{T}m]
&=\mathrm{E}^{(0)}\left[\exp[v^\mathrm{T}(T(X)-m)]\right]\\
&\geq\mathrm{Pr}^{(0)}(T(X)\in B_j)\exp[r\lVert v\rVert/2]\\
&\geq p\exp[r\lVert v\rVert/2].
\end{split}
$$

At $v=0$ the same bound follows from $p\leq1$. Raising both sides to the power $-\nu$ reverses the inequality. With $c=\nu r/2$ and $K_0=K(\eta_0;\nu,m)$,

$$ \label{eq:expfam-bound}
\begin{split}
K(\eta;\nu,m)/K_0
&=\exp[-\nu(A(\eta)-A(\eta_0)-v^\mathrm{T}m)]\\
&\leq p^{-\nu}\exp[-c\lVert v\rVert]\\
&\leq p^{-\nu}\prod_{j=1}^{d}\exp[-c\lvert v_j\rvert/\sqrt{d}].
\end{split}
$$

The last step uses $\sum_j\lvert v_j\rvert\leq\sqrt{d}\lVert v\rVert$. Translating by $\eta_0$ and extending the domain of the upper bound to all of $\mathbb{R}^d$ gives

$$ \label{eq:expfam-integral}
\begin{split}
Z(\nu,m)&\leq K_0 p^{-\nu}
\prod_{j=1}^{d}\int_{\mathbb{R}}\exp[-c\lvert v_j\rvert/\sqrt{d}]\,\mathrm{d}v_j\\
&=K_0 p^{-\nu}\left(2\sqrt{d}/c\right)^d\lt\infty .
\end{split}
$$

Positivity of the kernel on the nonempty open set $\Theta$ gives $Z(\nu,m)>0$.

For the posterior put $H=\prod_i h(x_i)$, which is positive and finite by assumption. Multiplication by the [likelihood](/D/lf) gives

$$ \label{eq:expfam-posterior}
\begin{split}
\pi(\eta\mid\nu,m)\prod_{i=1}^{n} f_\eta(x_i)
&=\frac{H}{Z(\nu,m)}\exp[\nu\eta^\mathrm{T}m-\nu A(\eta)]
\exp\left[\eta^\mathrm{T}\sum_i t_i-n A(\eta)\right]\\
&=\frac{H}{Z(\nu,m)}\exp\left[\eta^\mathrm{T}
\left(\nu m+\sum_i t_i\right)-(\nu+n)A(\eta)\right]\\
&=\frac{H}{Z(\nu,m)}K(\eta;\nu_n,m_n).
\end{split}
$$

To see that $m_n$ is interior, replace $m$ in $\eqref{eq:expfam-update}$ by $m+b$ for every $\lVert b\rVert\lt r$. Convexity puts all the resulting points $m_n+\nu b/(\nu+n)$ in $C$. They fill a ball of positive radius around $m_n$. Hence the integral of the last display is $H Z(\nu_n,m_n)/Z(\nu,m)$, finite and strictly positive. Dividing by it gives exactly $\pi(\eta\mid\nu_n,m_n)$.

**Example.** For Bernoulli data with success probability $p_1$, $T(x)=x$, $C=[0,1]$, $\eta=\ln[p_1/(1-p_1)]$ and $A(\eta)=-\ln(1-p_1)$. For $0\lt m\lt1$, transforming the prior to $p_1$ gives

$$ \label{eq:expfam-beta}
\begin{split}
K(\eta;\nu,m)\left\lvert\frac{\mathrm{d}\eta}{\mathrm{d}p_1}\right\rvert
&=\frac{p_1^{\nu m}(1-p_1)^{\nu(1-m)}}{p_1(1-p_1)}\\
&=p_1^{\nu m-1}(1-p_1)^{\nu(1-m)-1}.
\end{split}
$$

This is the [beta](/D/beta) kernel. At $m=0$ its integral diverges at $p_1=0$, illustrating the role of the interior assumption.
