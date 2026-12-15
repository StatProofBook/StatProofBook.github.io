---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-11-07 13:29:43

title: "Loss function and squared error loss"
chapter: "General Theorems"
section: "Estimation theory"
topic: "Basic concepts of estimation"
definition: "Loss function"

sources:
  - authors: "George Casella, Roger L. Berger"
    year: 2002
    title: "Loss function optimality"
    in: "Statistical Inference"
    pages: "Second edition, section 7.3.4, pp. 348-349"

def_id: "D252"
shortcut: "loss-fct"
username: "kjpetrykowski"
---


**Definition:** Let $\mathcal{A}$ be the set of allowed decisions (actions) and let $\Theta$ be the set of possible states or [parameter values](/D/para). A loss function gives the non-negative cost $L(a,\theta)$ of taking action $a$ when the true state is $\theta$:

$$ \label{eq:loss-fct}
L: \mathcal{A} \times \Theta \to [0,\infty), \quad (a,\theta) \mapsto L(a,\theta) \; .
$$

When $a$ is an [estimate](/D/est) of a real parameter $\theta$, the squared error loss function is defined as

$$ \label{eq:loss-sqerr}
L(a,\theta) = (a-\theta)^2 \; .
$$