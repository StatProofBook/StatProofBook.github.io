---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-11-07 13:11:07

title: "Almost sure statements"
chapter: "General Theorems"
section: "Probability theory"
topic: "Measure theory"
definition: "almost surely"

sources:
  - authors: "George Casella, Roger L. Berger"
    year: 2002
    title: "Almost sure convergence"
    in: "Statistical Inference"
    pages: "Second edition, section 5.5.2, p. 234"

def_id: "D251"
shortcut: "almost-sure"
username: "kjpetrykowski"
---


**Definition:** A statement about a [random outcome](/D/rexp) holds almost surely, or with [probability one](/D/prob-ax), if the [event](/D/reve) $E$ on which it is true satisfies

$$ \label{eq:almost-sure}
p(E) = 1 \; .
$$

The [complement](/P/prob-comp) of $E$ has probability $1-p(E)=0$. In particular, [random variables](/D/rvar) $X$ and $Y$ are equal almost surely, if

$$ \label{eq:almost-sure-equality}
\mathrm{Pr}(X = Y) = 1 \; .
$$

The [probability distribution](/D/dist) must be specified: For a statement about [data](/D/data) $Y$, this is the distribution of $Y$ under the [stated model](/D/gm).