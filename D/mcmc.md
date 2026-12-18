---
layout: definition
mathjax: true

author: "Osvaldo Martin"
affiliation: "Aalto University"
e_mail: "aloctavodia@gmail.com"
date: 2026-12-01 15:20:00

title: "Markov chain Monte Carlo"
chapter: "General Theorems"
section: "Bayesian statistics"
topic: "Markov chains"
definition: "Markov chain Monte Carlo"

sources:
  - authors: "Craiu RV, Vats D, Jones GL, Brooks S, Gelman A, Meng XL"
    year: 2026
    title: "Handbook of Markov Chain Monte Carlo, 2nd edition"
    in: "Chapman & Hall/CRC"
    url: "https://www.routledge.com/Handbook-of-Markov-Chain-Monte-Carlo/Craiu-Vats-Jones-Brooks-Gelman-Meng/p/book/9781032591575"

def_id: "D257"
shortcut: "mcmc"
username: "aloctavodia"
---


**Definition:** Consider a [probability distribution](/D/dist) over [model parameters](/D/para) $\theta \in \Theta$, from which direct sampling is difficult, e.g. a [posterior distribution](/D/post) $p(\theta \vert y)$ whose [marginal likelihood](/D/ml) $p(y)$ is not analytically tractable. Markov chain Monte Carlo (MCMC) is a class of algorithms that construct a Markov chain

$$ \label{eq:mcmc-chain}
\theta^{(0)} \rightarrow \theta^{(1)} \rightarrow \theta^{(2)} \rightarrow \ldots
$$

on the parameter space $\Theta$ with $p(\theta \vert y)$ as a [stationary distribution](/D/dist-stat) of the chain. If the transition distribution has the [density](/D/pdf) $p_y(\theta \vert \theta')$, [this means that](/D/prob-marg)

$$ \label{eq:mcmc-stationary}
\int_\Theta p_y(\theta \vert \theta') \, p(\theta' \vert y) \, \mathrm{d}\theta' = p(\theta \vert y) \; .
$$

Under regularity conditions, e.g. irreducibility and aperiodicity of the Markov chain, the samples $\theta^{(t)}$ can be used to approximate expectations of a function $f(\theta)$ with finite expectation, such that

$$ \label{eq:mcmc-mc}
\frac{1}{T} \sum_{t=1}^{T} f\left(\theta^{(t)}\right) \rightarrow \mathrm{E}\left[ f(\theta) \vert y \right] \quad \text{for} \quad T \to \infty \; .
$$

MCMC methods include a variety of algorithms, such as the [Metropolis-Hastings algorithm](/D/mha) and [Gibbs sampling](/D/gs).