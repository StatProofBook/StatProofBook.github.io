---
layout: definition
mathjax: true

author: "apolmig"
affiliation: ""
e_mail: ""
date: 2026-11-30 10:07:00

title: "Mean-field approximation"
chapter: "General Theorems"
section: "Bayesian statistics"
topic: "Bayesian inference"
definition: "Mean-field approximation"

sources:
  - authors: "David M. Blei, Alp Kucukelbir and Jon D. McAuliffe"
    year: 2017
    title: "Variational inference: A review for statisticians"
    in: "Journal of the American Statistical Association"
    pages: "vol. 112, no. 518, section 2.3, eq. 14"
    doi: "10.1080/01621459.2017.1285773"
    url: "https://arxiv.org/abs/1601.00670"

def_id: "D260"
shortcut: "mfa"
username: "apolmig"
---


**Definition:** In [variational Bayes](/D/vb), partition the latent variables into blocks $z_1,\ldots,z_m$. A mean-field approximation restricts candidate posterior densities to products

$$ \label{eq:mfa-product}
q(z)=\prod_{j=1}^{m}q_j(z_j),\qquad
\int q_j(z_j)\,\mathrm{d}z_j=1 .
$$

For discrete blocks, replace integrals by sums. The blocks are independent under $q$. Variables within a block may remain dependent, and the exact [posterior](/D/post) may have dependence across blocks. The factors are chosen by maximizing the [variational free energy](/D/vblme). Holding all but one factor fixed gives the [mean-field coordinate update](/P/vb-mfa).
