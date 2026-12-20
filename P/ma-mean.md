---
layout: proof
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-08 19:44:00

title: "Expected value of a moving average process"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
theorem: "Expected value of an MA(q) process"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Moving Average Processes"
    in: "Time Series Analysis"
    pages: "section 3.3, pp. 48/50"

proof_id: "P624"
shortcut: "ma-mean"
username: "kjpetrykowski"
---


**Theorem:** Let $q$ be a positive integer and let $Y_t$ be a [moving average process](/D/ma) of order $q$,

$$ \label{eq:ma}
Y_t = \mu + \sum_{i=0}^q \theta_i \varepsilon_{t-i} \; , \quad \theta_0=1 \; ,
$$

where $\mu$ and the coefficients $\theta_i$ are constants and $\varepsilon_t$ is [white noise](/D/wn). Then, the [expected value](/D/mean) of $Y_t$ is

$$ \label{eq:ma-mean}
\mathrm{E}(Y_t) = \mu \; .
$$


**Proof:** By [linearity of the expected value](/P/mean-lin), we can take the expectation of each term in \eqref{eq:ma} separately:

$$ \label{eq:ma-mean-expand}
\mathrm{E}(Y_t) = \mu + \sum_{i=0}^q \theta_i \mathrm{E}(\varepsilon_{t-i}) \; .
$$

Since white noise has mean zero at every time $t-i$, we obtain

$$ \label{eq:ma-mean-result}
\mathrm{E}(Y_t) = \mu + \sum_{i=0}^q \theta_i \cdot 0 = \mu \; .
$$
