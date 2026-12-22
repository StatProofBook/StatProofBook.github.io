---
layout: definition
mathjax: true

author: "apolmig"
affiliation: ""
e_mail: ""
date: 2026-12-21 00:53:39

title: "Canonical exponential family"
chapter: "General Theorems"
section: "Probability theory"
topic: "Exponential family"
definition: "Definition"

sources:
  - authors: "Persi Diaconis and Donald Ylvisaker"
    year: 1979
    title: "Conjugate Priors for Exponential Families"
    in: "The Annals of Statistics"
    pages: "vol. 7, no. 2, pp. 269-281, section 2"
    doi: "10.1214/aos/1176344611"
    url: "https://www.cs.columbia.edu/~blei/fogm/2020F/readings/DiaconisYlvisaker1979.pdf"

def_id: "D259"
shortcut: "expfam"
username: "apolmig"
---


**Definition:** Let $\lambda$ be a fixed dominating measure, $h$ a measurable nonnegative carrier density and $T$ a measurable statistic taking values in $\mathbb{R}^d$. The carrier measure is $h(x)\,\mathrm{d}\lambda(x)$. Define the normalizing integral, natural parameter space and log normalizer by

$$ \label{eq:expfam-space}
\begin{split}
L(\eta)&=\int h(x)\exp[\eta^\mathrm{T}T(x)]\,\mathrm{d}\lambda(x),\\
\Theta&=\lbrace \eta\in\mathbb{R}^d:0\lt L(\eta)\lt\infty\rbrace ,\\
A(\eta)&=\ln L(\eta),\qquad \eta\in\Theta .
\end{split}
$$

For nonempty $\Theta$, the canonical exponential family with natural parameter $\eta$ consists of the densities

$$ \label{eq:expfam-density}
f_\eta(x)=h(x)\exp[\eta^\mathrm{T}T(x)-A(\eta)].
$$

The statistic $T$ is sufficient because all dependence on $\eta$ is through the displayed factor involving $T(x)$. For independent observations from this family, the corresponding statistic is their sum $\sum_i T(x_i)$.

Fix any $\eta_0\in\Theta$. The support of the law of $T(X)$ consists of points $t$ whose every open ball has positive probability,

$$ \label{eq:expfam-support}
S=\lbrace t\in\mathbb{R}^d:\mathrm{Pr}_{\eta_0}(\lVert T(X)-t\rVert\lt r)>0
\text{ for every }r>0\rbrace .
$$

The exponential factor is strictly positive, so all members of the family have the same null sets. Thus $S$ is independent of the choice of $\eta_0$. The closed convex hull $C=\overline{\mathrm{conv}}(S)$ is called the convex support. Its interior determines a sufficient condition for a [proper conjugate prior](/P/expfam-prior).
