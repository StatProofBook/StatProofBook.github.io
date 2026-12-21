---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-11-11 19:15:24

title: "Measurable function"
chapter: "General Theorems"
section: "Probability theory"
topic: "Measure theory"
definition: "Measurable function"

sources:
  - authors: "Erhan Çınlar"
    year: 2011
    title: "Measurable Functions"
    in: "Probability and Stochastics"
    pages: "chapter I, section 2, pp. 6-7, Proposition 2.6"
    doi: "10.1007/978-0-387-87859-1_1"

def_id: "D253"
shortcut: "meas-fct"
username: "kjpetrykowski"
---


**Definition:** Let $S$ and $T$ be sets, with [$\sigma$-algebras](/D/sig-alg) $\mathcal{S}$ and $\mathcal{T}$ specifying their measurable subsets. A function $f: S \to T$ is a measurable function, if, for every measurable set $B$ of output values, the set of inputs mapped to $B$ is a [measurable set](/D/sig-alg). This set of inputs is called the inverse image of $B$:

$$ \label{eq:meas-preimage}
f^{-1}(B) = \left\lbrace s \in S: f(s) \in B \right\rbrace \in \mathcal{S} \quad \text{for every} \quad B \in \mathcal{T} \; .
$$

For a real-valued function, take the usual measurable sets on the real line, called [Borel sets](/D/bor-alg). Then, $f$ is called measurable, if and only if the following condition holds for every real cutoff $c$:

$$ \label{eq:meas-cutoff}
\left\lbrace s \in S: f(s) \leq c \right\rbrace \in \mathcal{S} \; .
$$

On a [probability space](/D/prob-spc), this set is the [event](/D/reve) that the value of $f$ is at most $c$.