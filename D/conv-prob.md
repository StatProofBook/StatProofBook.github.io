---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-11-07 12:51:16

title: "Convergence in probability"
chapter: "General Theorems"
section: "Probability theory"
topic: "Probability"
definition: "Convergence in probability"

sources:
  - authors: "George Casella, Roger L. Berger"
    year: 2002
    title: "Convergence in probability"
    in: "Statistical Inference"
    pages: "Second edition, Definition 5.5.1, p. 232"

def_id: "D249"
shortcut: "conv-prob"
username: "kjpetrykowski"
---


**Definition:** Let $Z_1,Z_2,\ldots$ and $Z$ be random variables on the same [probability space](/D/prob-spc). The sequence $Z_1,Z_2,\ldots$ is said to converge in probability to $Z$, if, for every $\varepsilon>0$,

$$ \label{eq:conv-prob}
\lim_{n \to \infty} \mathrm{Pr}(|Z_n-Z| \geq \varepsilon) = 0 \; .
$$

The limit $Z$ may be a [constant](/D/const). For any positive tolerance $\varepsilon$, the [probability](/D/prob) that $Z_n$ differs from $Z$ by at least $\varepsilon$ tends to zero. For random functions $F_n$ and a fixed function $F$, point-wise convergence in probability means that $F_n(t)$ converges in probability to $F(t)$ for each fixed $t$.