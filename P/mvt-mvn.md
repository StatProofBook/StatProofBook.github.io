---
layout: proof
mathjax: true

author: "WforGodot"
affiliation: ""
e_mail: ""
date: 2026-12-26 22:59:00

title: "Normal scale mixture representation of the multivariate t-distribution"
chapter: "Probability Distributions"
section: "Multivariate continuous distributions"
topic: "Multivariate t-distribution"
theorem: "Normal scale mixture representation"

sources:
  - authors: "Taboga, Marco"
    year: 2021
    title: "Multivariate Student's t distribution"
    in: "Lectures on probability theory and mathematical statistics"
    pages: "online appendix, Relation to the Gamma and multivariate normal distributions"
    url: "https://www.statlect.com/probability-distributions/multivariate-student-t-distribution"

proof_id: "P0"
shortcut: "mvt-mvn"
username: "WforGodot"
---


**Theorem:** Let $\mu \in \mathbb{R}^n$, let $\Sigma$ be a symmetric positive-definite $n \times n$ matrix and let $\nu > 0$. The two parameters of a [gamma distribution](/D/gam) denote its shape and rate, respectively. Suppose a [multivariate normal vector](/D/mvn) $Z$ and a gamma variable $U$ are [independent](/D/ind) and satisfy

$$ \label{eq:inputs}
Z \sim \mathcal{N}(0,\Sigma) \quad \text{and} \quad U \sim \mathrm{Gam}(\nu/2,\nu/2) \; .
$$

Then dividing every coordinate of $Z$ by the same $\sqrt{U}$ and adding $\mu$ gives a [multivariate $t$-vector](/D/mvt) with scale matrix $\Sigma$.

$$ \label{eq:mixture}
X = \mu + \frac{Z}{\sqrt{U}} \sim t(\mu,\Sigma,\nu) \; .
$$

Conversely, given $X \sim t(\mu,\Sigma,\nu)$, draw $V \sim \mathrm{Gam}((\nu+n)/2,1/2)$ independently of $X$. With $d(x) = (x-\mu)^\mathrm{T}\Sigma^{-1}(x-\mu)$, set

$$ \label{eq:recover}
U = \frac{V}{\nu+d(X)} \quad \text{and} \quad Z = \sqrt{U}(X-\mu) \; .
$$

Then $Z$ and $U$ are independent with the distributions in $\eqref{eq:inputs}$.


**Proof:** By independence, conditioning on $U=u>0$ leaves the distribution of $Z$ unchanged. The [linear transformation theorem](/P/mvn-ltt) applied to $X=\mu+Z/\sqrt{u}$ gives

$$ \label{eq:normal}
X \mid U=u \sim \mathcal{N}\left(\mu,\frac{\Sigma}{u}\right) \; .
$$

Since $\Sigma/u = (u\Sigma^{-1})^{-1}$, this conditional law and the gamma law of $U$ give the [normal-gamma distribution](/D/ng)

$$ \label{eq:joint}
(X,U) \sim \mathrm{NG}(\mu,\Sigma^{-1},\nu/2,\nu/2) \; .
$$

For $\mathrm{NG}(\mu,\Lambda,a,b)$ the [marginal distribution of the vector](/P/ng-marg) is a multivariate $t$ with location $\mu$, scale matrix $((a/b)\Lambda)^{-1}$ and $2a$ degrees of freedom. Substituting $a=b=\nu/2$ and $\Lambda=\Sigma^{-1}$ proves $\eqref{eq:mixture}$.

To reverse the construction, we need the law of $U$ after observing $X$. At a fixed $x$, the conditional density of $U$ is proportional to the [joint density](/P/ng-pdf) in $\eqref{eq:joint}$. Keeping only factors that depend on $u>0$ gives

$$ \label{eq:kernel}
f_{U \mid X}(u \mid x)
\propto u^{n/2} e^{-u d(x)/2} \, u^{\nu/2-1} e^{-\nu u/2}
= u^{(\nu+n)/2-1} e^{-u(\nu+d(x))/2} \; .
$$

The first two factors come from the normal density in $\eqref{eq:normal}$, since $|\Sigma/u|=|\Sigma|/u^n$. The other two come from the gamma density of $U$. This gives the [conditional distribution](/P/ng-cond)

$$ \label{eq:conditional}
U \mid X=x \sim \mathrm{Gam}\left(\frac{\nu+n}{2},\frac{\nu+d(x)}{2}\right) \; .
$$

Now take the independent $X$ and $V$ of the converse. Given $X=x$, the divisor $\nu+d(x)$ in $\eqref{eq:recover}$ is a positive constant. [Dividing a gamma variable by this constant](/P/gam-scal) multiplies its rate by $\nu+d(x)$ and preserves its shape. Thus the constructed $U$ has exactly the conditional law $\eqref{eq:conditional}$. The marginal density of $X$ also agrees with the forward construction. Their product therefore gives the same [joint distribution](/D/dist-joint) as in $\eqref{eq:joint}$.

In particular, $U$ has the required gamma law. By $\eqref{eq:normal}$, at each $u>0$ the [transformation](/P/mvn-ltt) $Z=\sqrt{u}(X-\mu)$ gives

$$ \label{eq:independent}
Z \mid U=u \sim \mathcal{N}\left(0,u\,\frac{\Sigma}{u}\right)
= \mathcal{N}(0,\Sigma) \; .
$$

This conditional density is the same for every $u$. Hence the joint density of $Z$ and $U$ factors into this normal density and the gamma density of $U$, proving independence.
