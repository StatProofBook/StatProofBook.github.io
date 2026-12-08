---
layout: proof
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-08 20:13:00

title: "Variance of a moving average process"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
theorem: "Variance of an MA(q) process"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Moving Average Processes"
    in: "Time Series Analysis"
    pages: "section 3.3, pp. 50-51"

proof_id: "P625"
shortcut: "ma-var"
username: "kjpetrykowski"
---


**Theorem:** Let $q$ be a positive integer and let $Y_t$ be a [moving average process](/D/ma) of order $q$,

$$ \label{eq:ma}
Y_t = \mu + \sum_{i=0}^q \theta_i \varepsilon_{t-i} \; , \quad \theta_0=1 \; ,
$$

where $\mu$ and the coefficients $\theta_i$ are constants and $\varepsilon_t$ is [white noise](/D/wn) with variance $\sigma^2$. Then, the [variance](/D/var) of $Y_t$ is

$$ \label{eq:ma-var}
\begin{split}
\mathrm{Var}(Y_t) &= \sigma^2 \sum_{i=0}^q \theta_i^2 \\
                  &= \sigma^2 (1+\theta_1^2+\ldots+\theta_q^2) \; .
\end{split}
$$


**Proof:** The [expected value of $Y_t$](/P/ma-mean) is $\mu$. By the [definition of the variance](/D/var), we have

$$ \label{eq:ma-var-center}
\begin{split}
\mathrm{Var}(Y_t)
&= \mathrm{E}[(Y_t-\mu)^2] \\
&= \mathrm{E}\left[\left(\sum_{i=0}^q \theta_i \varepsilon_{t-i}\right)^2\right] \; .
\end{split}
$$

To expand the square, write $A_i=\theta_i\varepsilon\_{t-i}$. Each product of two distinct terms occurs twice, once in each order. Counting each pair with $i<k$ only once gives

$$ \label{eq:ma-var-square}
\begin{split}
\left(\sum_{i=0}^q A_i\right)^2
&= \sum_{i=0}^q A_i^2 \\
&\quad + 2\sum_{i=0}^{q-1}\sum_{k=i+1}^q A_i A_k \; .
\end{split}
$$

Substituting for $A_i$ and $A_k$ and using [linearity of the expected value](/P/mean-lin), we obtain

$$ \label{eq:ma-var-expand}
\begin{split}
&\mathrm{Var}(Y_t)
= \sum_{i=0}^q \theta_i^2 \mathrm{E}(\varepsilon_{t-i}^2) \\
&\quad + 2 \sum_{i=0}^{q-1}\sum_{k=i+1}^q
\theta_i \theta_k \mathrm{E}(\varepsilon_{t-i}\varepsilon_{t-k}) \; .
\end{split}
$$

In the second sum, $i<k$, so the two noise terms refer to different times. Their expected product is zero. In the first sum, each expected square equals $\sigma^2$. Thus,

$$ \label{eq:ma-var-result}
\mathrm{Var}(Y_t) = \sum_{i=0}^q \theta_i^2 \sigma^2
                  = \sigma^2 \sum_{i=0}^q \theta_i^2 \; .
$$
