---
layout: definition
mathjax: true

author: "apolmig"
affiliation: ""
e_mail: ""
date: 2026-11-30 05:42:00

title: "Erlang distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Erlang distribution"
definition: "Definition"

sources:
  - authors: "Robert G. Gallager"
    year: 2011
    title: "Poisson Processes"
    in: "Discrete Stochastic Processes, MIT OpenCourseWare"
    pages: "ch. 2, section 2.2.2, eqs. 2.1 and 2.13"
    url: "https://ocw.mit.edu/courses/6-262-discrete-stochastic-processes-spring-2011/3a19ce0e02d0008877351bfa24f3716a_MIT6_262S11_chap02.pdf"

def_id: "D262"
shortcut: "erlang"
username: "apolmig"
---


**Definition:** Let $E_1,\ldots,E_k$ be [independent](/D/ind) [exponential](/D/exp) waiting times with common rate $\lambda>0$, where $k$ is a positive integer. The sum

$$
T_k=E_1+\cdots+E_k
$$

has the Erlang distribution with order $k$ and rate $\lambda$. In a homogeneous Poisson process of rate $\lambda$, $T_k$ is the time from the start of the process to the arrival of the $k$-th event.
