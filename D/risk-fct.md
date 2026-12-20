---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-10-28 22:32:01

title: "Risk function and Bayes risk"
chapter: "General Theorems"
section: "Estimation theory"
topic: "Basic concepts of estimation"
definition: "Risk function"

sources:
  - authors: "George Casella, Roger L. Berger"
    year: 2002
    title: "Loss function optimality"
    in: "Statistical Inference"
    pages: "Second edition, section 7.3.4, pp. 349/352"

def_id: "D245"
shortcut: "risk-fct"
username: "kjpetrykowski"
---


**Definition:** Let $\Theta$ be the [set of possible parameter values](/D/para) and let $P_\theta$ be the [distribution of the data](/D/dist) $X$ at $\theta \in \Theta$. A decision rule $\delta$ assigns an action $\delta(X)$ to the data. Suppose its [loss function](/D/loss-fct) $L(\delta(X),\theta)$ is a [random variable](/D/rvar) under each $P_\theta$. The risk of the rule at $\theta$ is then defined as

$$ \label{eq:risk}
R(\theta,\delta) = \mathrm{E}_\theta[L(\delta(X),\theta)]
$$

where $\mathrm{E}_\theta$ averages over [samples](/D/samp) of $X$ with $\theta$ fixed. Let $\Pi$ be a [prior distribution](/D/prior) on $\Theta$ with [total probability one](/D/prob-ax). Suppose the loss is also a [random variable](/D/rvar) under the [joint distribution](/D/dist-joint) of $\theta$ and $X$. The Bayes risk is then defined as the average risk over the prior:

$$ \label{eq:bayes-risk}
r(\delta) = \int_\Theta R(\theta,\delta) \, \Pi(\mathrm{d}\theta) = \mathrm{E}[L(\delta(X),\theta)] \; .
$$

The last [expectation](/D/mean) averages over both $\theta$ and the sampled data given $\theta$. If the [prior has density](/D/prior) $\pi$, then

$$ \label{eq:bayes-risk-density}
r(\delta) = \int_\Theta R(\theta,\delta) \pi(\theta) \, \mathrm{d}\theta \; .
$$

For a [discrete prior](/D/rvar-disc), replace the integral by the sum weighted by the [prior mass function](/D/pmf).