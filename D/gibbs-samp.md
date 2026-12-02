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

def_id: "D244"
shortcut: "gibbs-samp"
username: "aloctavodia"
---

**Definition:** Consider a [posterior distribution](/D/post) over [model parameters](/D/para) $\theta = (\theta_1, \ldots, \theta_J)$, based on [measured data](/D/data) $y$. Gibbs sampling is a [Markov chain Monte Carlo](/D/mcmc) algorithm that constructs a Markov chain $\theta^{(0)}, \theta^{(1)}, \theta^{(2)}, \ldots$ whose stationary distribution is the joint posterior $p(\theta \vert y)$, by iteratively sampling each parameter from its [conditional distribution](/D/dist-cond) given the most recent values of all other parameters.

Given initial values $\theta^{(0)} = (\theta_1^{(0)}, \ldots, \theta_J^{(0)})$, the $t$-th transition of the Markov chain updates each parameter $\theta_j$ in turn, where the update of $\theta_j$ is

$$ \label{eq:gibbs-samp-update}
\theta_j^{(t)} \sim p(\theta_j \vert \theta_{\neg j}, y) \; ,
$$

and $\theta_{\neg j}$ denotes all parameters except $\theta_j$, each at its most recent value.