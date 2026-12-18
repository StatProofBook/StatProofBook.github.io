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


**Definition:** Consider a [probability distribution](/D/dist) $p(\theta \vert y)$ over [model parameters](/D/para) $\theta \in \Theta$, from which direct sampling is difficult, e.g. a [posterior distribution](/D/post) whose [marginal likelihood](/D/ml) is not analytically tractable. Markov chain Monte Carlo (MCMC) is a class of algorithms that construct a Markov chain

$$ \label{eq:mcmc-chain}
\theta^{(0)} \rightarrow \theta^{(1)} \rightarrow \theta^{(2)} \rightarrow \ldots
$$

on the parameter space $\Theta$ with $p(\theta \vert y)$ as a stationary distribution. If the transition kernel has density $K_y(\theta \mid \theta')$, this means that

$$ \label{eq:mcmc-stationary}
\int_\Theta K_y(\theta \mid \theta') \, p(\theta' \vert y) \, \mathrm{d}\theta'
= p(\theta \vert y) \; .
$$

Stationarity alone does not ensure that a chain started away from the target will converge to it. If the chain is positive Harris recurrent, then for any function $f$ that is integrable under the target distribution,

$$ \label{eq:mcmc-mc}
\frac{1}{T} \sum_{t=1}^{T} f\left(\theta^{(t)}\right)
\xrightarrow[T \to \infty]{\mathrm{a.s.}}
\mathrm{E}\left(f(\theta) \mid y\right) \; .
$$

MCMC methods include the Metropolis-Hastings algorithm and [Gibbs sampling](/D/gibbs-samp).
