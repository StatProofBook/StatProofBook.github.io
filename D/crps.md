---
layout: definition
mathjax: true

author: "BI1XLN (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-12 06:12:00

title: "Continuous ranked probability score"
chapter: "General Theorems"
section: "Machine learning"
topic: "Scoring rules"
definition: "Continuous ranked probability score"

sources:
  - authors: "Gneiting, T. and Raftery, A. E."
    year: 2007
    title: "Strictly Proper Scoring Rules, Prediction, and Estimation"
    in: "Journal of the American Statistical Association"
    pages: "vol. 102, no. 477, sec. 4.2, eq. (20)"
    doi: "10.1198/016214506000001437"

def_id: "D255"
shortcut: "crps"
username: "Leonhard-BI1XLN"
---


**Definition:** Let $F$ be the [cumulative distribution function](/D/cdf) of a real-valued forecast distribution with finite first absolute moment, and let $y \in \mathbb{R}$ be the observed value. The continuous ranked probability score (CRPS), in the convention that larger scores are better, is

$$ \label{eq:crps-def}
S(F,y) = -\int_{\mathbb{R}}
    \left(F(t)-\mathbf{1}_{\lbrace y\leq t\rbrace}\right)^2\,\mathrm{d}t .
$$

At each threshold $t$, the forecast assigns probability $F(t)$ to the event that the outcome is at most $t$. The integrand with its minus sign is the binary [Brier score](/D/bsr) for that event. The alternative convention in which smaller values are better reports $-S(F,y)$.

For example, if the forecast assigns probability one to $x$, the two [indicators](/D/ind-fct) differ only on the interval from $\min(x,y)$ inclusive to $\max(x,y)$ exclusive. The score is then $-\lvert x-y\rvert$.
