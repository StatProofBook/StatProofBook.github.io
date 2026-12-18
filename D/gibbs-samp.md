---
layout: definition
mathjax: true

author: "Osvaldo Martin"
affiliation: "Aalto University"
e_mail: "aloctavodia@gmail.com"
date: 2026-12-01 15:20:00

title: "Gibbs sampling"
chapter: "General Theorems"
section: "Bayesian statistics"
topic: "Markov chains"
definition: "Gibbs sampling"

sources:
  - authors: "Casella G, George EI"
    year: 1992
    title: "Explaining the Gibbs Sampler"
    in: "The American Statistician"
    pages: "vol. 46, no. 3, pp. 167-174"
    url: "https://www.tandfonline.com/doi/abs/10.1080/00031305.1992.10475878"
    doi: "10.1080/00031305.1992.10475878"

def_id: "D258"
shortcut: "gibbs-samp"
username: "aloctavodia"
---


**Definition:** Consider a [posterior distribution](/D/post) over [model parameters](/D/para) $\theta = \left(\theta_1, \ldots, \theta_J\right)$, based on [measured data](/D/data) $y$. Gibbs sampling is a [Markov chain Monte Carlo](/D/mcmc) algorithm that leaves the joint posterior $p(\theta \vert y)$ invariant by sampling each parameter from its [conditional distribution](/D/dist-cond) given the most recent values of the other parameters.

Let $\theta^{(0)} = \left(\theta_1^{(0)}, \ldots, \theta_J^{(0)}\right)$ be the initial values. In a fixed-order Gibbs sampler, transition $t$ updates the coordinates in order $j = 1, \ldots, J$, with

$$ \label{eq:gibbs-samp-update}
\theta_j^{(t)} \sim p\left(
\theta_j \mid \theta_1^{(t)}, \ldots, \theta_{j-1}^{(t)},
\theta_{j+1}^{(t-1)}, \ldots, \theta_J^{(t-1)}, y
\right) \; .
$$

The coordinates preceding $j$ have already been updated in transition $t$, and those following $j$ still have their values from transition $t-1$.
