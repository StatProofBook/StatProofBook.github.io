---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-20 00:38:00

title: "Bayesian credible interval"
chapter: "General Theorems"
section: "Estimation theory"
topic: "Interval estimates"
definition: "Bayesian credible interval"

sources:
  - authors: "George Casella, Roger L. Berger"
    year: 2002
    title: "Bayesian intervals"
    in: "Statistical Inference"
    pages: "Second edition, section 9.2.4, pp. 435-436"

def_id: "D269"
shortcut: "cri"
username: "kjpetrykowski"
---


**Definition:** Let $x$ be the [observed value](/D/data) of $X$ and let $\theta$ be a real-valued [parameter](/D/para) with a [posterior distribution](/D/post) given $X=x$. For $0<\alpha<1$, an interval $C(x)$ is called a Bayesian credible interval of level $1-\alpha$ for $\theta$, if its [posterior probability is at least $1-\alpha$](/D/crs):

$$ \label{eq:cri}
\mathrm{Pr}(\theta \in C(x) \mid X=x) \geq 1-\alpha \; .
$$

For a closed interval $C(x)=[u(x),v(x)]$, the event $\theta \in C(x)$ means that $u(x) \leq \theta \leq v(x)$.
