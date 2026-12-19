---
layout: definition
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-19 22:31:00

title: "Berkson error model in simple linear regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Simple linear regression"
definition: "Berkson error model"

sources:
  - authors: "Emmanuel Lesaffre, Andrew B. Lawson"
    year: 2012
    title: "Measurement error"
    in: "Bayesian Biostatistics"
    pages: "section 13.1.2, pp. 376-378"

def_id: "D267"
shortcut: "slr-bem"
username: "kjpetrykowski"
---


**Definition:** Let $W$ denote the assigned exposure and $X$ the true exposure. In the additive Berkson error model, the true exposure varies about the assigned value according to

$$ \label{eq:slr-bem-exposure}
X = W + U \; ,
$$

where $U$ is the exposure error. Here, we assume that $U$ has [mean](/D/mean) zero and is [independent](/D/ind) of $W$.

In [simple linear regression](/D/slr), the outcome $Y$ depends on the true exposure $X$:

$$ \label{eq:slr-bem-outcome}
Y = \alpha + \beta X + \varepsilon \; .
$$

The fixed real numbers $\alpha$ and $\beta$ are the intercept and slope of the [regression line](/D/regline), respectively. We assume that the outcome error $\varepsilon$ has mean zero and is independent of the pair $(W,U)$. In the model of Lesaffre and Lawson, both errors are also [normally distributed](/D/norm).
