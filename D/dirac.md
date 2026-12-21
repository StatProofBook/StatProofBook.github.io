---
layout: definition
mathjax: true

author: "Osvaldo Martin"
affiliation: "Aalto University"
e_mail: "aloctavodia@gmail.com"
date: 2026-12-20 18:20:00

title: "Dirac delta distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Dirac delta distribution"
definition: "Definition"

sources:
  - authors: "Wikipedia"
    year: 2026
    title: "Dirac delta function"
    in: "Wikipedia, the free encyclopedia"
    pages: "retrieved on 2026-12-20"
    url: "https://en.wikipedia.org/wiki/Dirac_delta_function#Probability_theory"

def_id: "D259"
shortcut: "dirac"
username: "aloctavodia"
---


**Definition:** Let $X$ be a [random variable](/D/rvar) and let $a \in \mathbb{R}$ be a constant. Then, $X$ is said to follow a Dirac delta distribution located at $a$

$$ \label{eq:dirac}
X \sim \delta_a \; ,
$$

if and only if $X$ is equal to $a$ with [probability](/D/prob) one:

$$ \label{eq:dirac-prob}
\mathrm{Pr}(X = a) = 1 \; .
$$

The distribution of $X$ can be expressed using the Dirac delta function $\delta(x-a)$, which satisfies

$$ \label{eq:dirac-delta}
\int_{-\infty}^{+\infty} g(x) \, \delta(x-a) \, \mathrm{d}x = g(a)
$$

for any continuous function $g: \mathbb{R} \to \mathbb{R}$.

The Dirac delta distribution is also called "degenerate distribution" or "point mass" at $a$.
