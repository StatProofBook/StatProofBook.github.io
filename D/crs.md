---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-10-28 22:57:24

title: "Bayesian credible set"
chapter: "General Theorems"
section: "Estimation theory"
topic: "Interval estimates"
definition: "Bayesian credible set"

sources:
  - authors: "George Casella, Roger L. Berger"
    year: 2002
    title: "Bayesian intervals"
    in: "Statistical Inference"
    pages: "Second edition, section 9.2.4, pp. 435-436"

def_id: "D246"
shortcut: "crs"
username: "kjpetrykowski"
---


**Definition:** Let $x$ be the [observed value](/D/data) of [random variables](/D/rvar) $X$ and let $\theta$ be a [parameter](/D/para) governing its [probability distribution](/D/dist). For $0 < \alpha < 1$, a set $C(x)$ of parameter values is a credible set of level $1-\alpha$, if the [posterior probability](/D/post) of the parameter being in the set is defined and is at least $1-\alpha$:

$$ \label{eq:crs-prob}
\mathrm{Pr}(\theta \in C(x) \mid X=x) \geq 1-\alpha \; .
$$

When equality holds, the set has posterior probability of exactly $1-\alpha$. A credible set which is an interval is called a [credible interval](/D/cri). For a [continuous parameter](/D/rvar-disc) with [posterior density](/D/post) $p(\theta \mid x)$, the posterior probability of $C(x)$ is

$$ \label{eq:crs-prob-cont}
  \mathrm{Pr}(\theta \in C(x) \mid X=x)
= \int_{C(x)} p(\theta \mid x) \, \mathrm{d}\theta
$$

and for a [discrete parameter](/D/rvar-disc) with [posterior mass](/D/post) $p(\theta \mid x)$, the posterior probability of $C(x)$ is

$$ \label{eq:crs-prob-disc}
  \mathrm{Pr}(\theta \in C(x) \mid X=x)
= \sum_{\theta \in C(x)} p(\theta \mid x) \; .
$$