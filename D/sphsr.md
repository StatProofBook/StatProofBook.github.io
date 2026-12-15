---
layout: definition
mathjax: true

author: "Artemis Data Desk (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-13 04:12:07

title: "Spherical scoring rule on a finite outcome space"
chapter: "General Theorems"
section: "Machine learning"
topic: "Scoring rules"
definition: "Spherical scoring rule"

sources:
  - authors: "Gneiting, Tilmann and Raftery, Adrian E."
    year: 2007
    title: "Strictly Proper Scoring Rules, Prediction, and Estimation"
    in: "Journal of the American Statistical Association"
    pages: "vol. 102, no. 477, pp. 359-378"
    url: "https://sites.stat.washington.edu/~raftery/Research/PDF/Gneiting2007jasa.pdf"

def_id: "D266"
shortcut: "sphsr"
username: "theyounganimation-rgb"
---


**Definition:** Let $q=(q_1,\ldots,q_k)$ be a forecast probability vector for $k$ mutually exclusive and exhaustive outcomes. The spherical [scoring rule](/D/sr) assigns to a forecast $q$ and realized category $j$ the score

$$ \label{eq:sphsr-score}
S(q,j)=\frac{q_j}{\lVert q\rVert_2} \; ,\qquad \lVert q\rVert_2=\sqrt{\sum_{i=1}^k q_i^2} \; .
$$

The denominator is positive since the entries sum to one. A larger score is preferred.
