---
layout: proof
mathjax: true

author: "fkaleo"
date: 2026-11-30 10:07:00

title: "Cochran's theorem for a noncentral normal quadratic form"
chapter: "Probability Distributions"
section: "Multivariate continuous distributions"
topic: "Multivariate normal distribution"
theorem: "Distribution of a quadratic form for an orthogonal projection"

sources:
  - authors: "Shao, Jun"
    year: 2015
    title: "Stat 609: Mathematical Statistics, Lecture 15"
    in: "University of Wisconsin–Madison"
    pages: "Theorem N3, sufficiency"
    url: "https://pages.stat.wisc.edu/~shao/stat609/stat609-15.pdf"

proof_id: "P604"
shortcut: "mvn-cochran"
username: "fkaleo"
---


**Theorem:** Let $X$ have a [multivariate normal distribution](/D/mvn) with mean $\mu\in\mathbb{R}^n$ and covariance $\sigma^2 I_n$, where $\sigma>0$. Let $A$ be a fixed real $n\times n$ matrix with $A^\top=A$ and $A^2=A$. If $r=\mathrm{rank}(A)>0$, then

$$ \label{eq:mvn-cochran}
\frac{X^\top A X}{\sigma^2}\sim\chi^2(r,\lambda),
\qquad \lambda=\frac{\mu^\top A\mu}{\sigma^2}.
$$

Here $\chi^2(r,\lambda)$ is the noncentral chi-squared law with $r$ degrees of freedom. It is the law of $\lVert Z+\sqrt{\lambda}\,e_1\rVert^2$, where $Z\sim\mathcal{N}(0,I_r)$ and $e_1$ is the first coordinate vector. If $r=0$, the quadratic form is zero almost surely.


**Proof:** When $r=0$, $A$ is the zero matrix. For $r>0$, take an orthonormal basis of the range of $A$ and let $U$ have these $r$ basis vectors as columns. Idempotence makes $A$ the identity on its range, and symmetry makes its kernel the orthogonal complement of its range. Hence $A=UU^\top$ is the orthogonal projection onto that range, and $U^\top U=I_r$.

The projected coordinates $Y=U^\top X/\sigma$ have mean $d=U^\top\mu/\sigma$ and covariance $U^\top U=I_r$ by the [normal linear transformation rule](/P/mvn-ltt). Thus $Y$ has the same law as $Z+d$, with $Z$ as above, and

$$ \label{eq:mvn-cochran-coordinates}
\frac{X^\top A X}{\sigma^2}=\lVert Y\rVert^2,
\qquad
\lVert d\rVert^2=\frac{\mu^\top UU^\top\mu}{\sigma^2}
=\frac{\mu^\top A\mu}{\sigma^2}.
$$

An orthogonal change of coordinates can send $d$ to $\lVert d\rVert e_1$. It preserves lengths and sends $Z$ to another standard normal vector. Consequently $\lVert Z+d\rVert^2$ has the stated law with $\lambda=\lVert d\rVert^2$.

If $A\mu=0$, then $d=0$ and the result is the [central chi-squared law](/D/chi2), since the coordinates of $Z$ are [independent](/P/mvn-ind) standard normals. For fixed $r>0$ the law also converges to $\chi^2(r)$ as $\lambda$ decreases to zero, since $\lVert Z+\sqrt{\lambda}\,e_1\rVert^2$ converges almost surely to $\lVert Z\rVert^2$ on the same probability space.
