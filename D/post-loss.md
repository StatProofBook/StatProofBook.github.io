---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-10-28 22:01:12

title: "Posterior expected loss"
chapter: "General Theorems"
section: "Bayesian statistics"
topic: "Probabilistic modeling"
definition: "Posterior expected loss"

sources:
  - authors: "George Casella, Roger L. Berger"
    year: 2002
    title: "Loss function optimality"
    in: "Statistical Inference"
    pages: "Second edition, section 7.3.4, pp. 352-353"

def_id: "D244"
shortcut: "post-loss"
username: "kjpetrykowski"
---


**Definition:** Let $x$ be the [observed value](/D/data) of [random variables](/D/rvar) $X$ and let $\Theta$ be the set of possible values of the [parameter](/D/para) $\theta$. For an action $a$, suppose its [loss](/D/loss-fct) $L(a,\theta)$ is a random variable under the [posterior distribution](/D/post) of $\theta$ given $x$. The posterior expected loss of $a$ is defined as

$$ \label{eq:post-loss}
\rho(a \mid x) = \mathrm{E}[L(a,\theta) \mid X=x] \; .
$$

This [expectation](/D/mean) averages over $\theta$, with $a$ and $x$ fixed. For a [continuous parameter](/D/rvar-disc) with [posterior density](/D/post) $p(\theta \mid x)$, the posterior expected loss of $C(x)$ is

$$ \label{eq:post-loss-int}
\rho(a \mid x) = \int_\Theta L(a,\theta) p(\theta \mid x) \, \mathrm{d}\theta
$$

and for a [discrete parameter](/D/rvar-disc) with [posterior mass](/D/post) $p(\theta \mid x)$, the posterior expected loss of $C(x)$ is

$$ \label{eq:post-loss-sum}
\rho(a \mid x) = \sum_{\theta \in \Theta} L(a,\theta) p(\theta \mid x) \; .
$$

An action that minimizes the posterior expected loss is called a "Bayes action" for $x$.