---
layout: proof
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-08 21:06:00

title: "Autocorrelation of a first-order moving average process"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
theorem: "Autocorrelation of an MA(1) process"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Moving Average Processes"
    in: "Time Series Analysis"
    pages: "section 3.3, pp. 48-49/51, Figure 3.2"
  - authors: "Enders, Walter"
    year: 2015
    title: "The Autocorrelation Function of an MA(1) Process"
    in: "Applied Econometric Time Series"
    pages: "Fourth edition, section 2.5, p. 62"

proof_id: "P627"
shortcut: "ma1-acorr"
username: "kjpetrykowski"
---


**Theorem:** Let $Y_t$ be a [first-order moving average process](/D/ma),

$$ \label{eq:ma1}
Y_t = \mu + \varepsilon_t + \theta \varepsilon_{t-1} \; ,
$$

where $\mu$ and $\theta$ are real constants and $\varepsilon_t$ is [white noise](/D/wn) with variance $\sigma^2>0$. Then, the [autocorrelation](/D/acorr) at lag $j$ is

$$ \label{eq:ma1-acorr}
\rho_j =
\begin{cases}
1 & \text{if } j=0 \\
\displaystyle \frac{\theta}{1+\theta^2} & \text{if } |j|=1 \\
0 & \text{if } |j|>1 \; .
\end{cases}
$$

In particular, $-1/2 \leq \rho_1 \leq 1/2$.


**Proof:** Writing \eqref{eq:ma1} at two consecutive times and subtracting the [mean](/P/ma-mean) gives

$$ \label{eq:ma1-consecutive}
\begin{split}
Y_t-\mu &= \varepsilon_t+\theta\varepsilon_{t-1} \; , \\
Y_{t-1}-\mu &= \varepsilon_{t-1}+\theta\varepsilon_{t-2} \; .
\end{split}
$$

Only the terms involving $\varepsilon\_{t-1}$ can contribute to the covariance. Products of noise terms at distinct times have expectation zero. At lags greater than one there is no common noise term.

Let $\gamma_j$ denote the autocovariance at lag $j$. Setting $q=1$, $\theta_0=1$ and $\theta_1=\theta$ in the [autocovariance formula for a moving average process](/P/ma-acov), we obtain

$$ \label{eq:ma1-acov}
\begin{split}
\gamma_0 &= \sigma^2(\theta_0^2+\theta_1^2) = \sigma^2(1+\theta^2) \; , \\
\gamma_1 &= \theta\,\mathrm{E}(\varepsilon_{t-1}^2) = \theta\sigma^2 \; , \\
\gamma_j &= 0 \quad \text{for } j>1 \; .
\end{split}
$$

By the [definition of autocorrelation](/D/acorr), $\rho_j=\gamma_j/\gamma_0$. Since $\gamma_0>0$, we have $\rho_0=1$, $\rho_j=0$ for $j>1$ and

$$ \label{eq:ma1-acorr-one}
\rho_1 = \frac{\gamma_1}{\gamma_0}
       = \frac{\sigma^2 \theta}{\sigma^2(1+\theta^2)}
       = \frac{\theta}{1+\theta^2} \; .
$$

The [symmetry of the autocovariance](/P/acov-symm) gives the same values for negative lags. To bound $\rho_1$, use the fact that squares are non-negative:

$$ \label{eq:ma1-acorr-bounds}
\begin{split}
(1-\theta)^2 &= 1+\theta^2-2\theta \geq 0 \; , \\
(1+\theta)^2 &= 1+\theta^2+2\theta \geq 0 \; .
\end{split}
$$

Rearranging these inequalities, we obtain

$$ \label{eq:ma1-acorr-double}
-(1+\theta^2) \leq 2\theta \leq 1+\theta^2 \; .
$$

Dividing by $2(1+\theta^2)>0$ gives

$$ \label{eq:ma1-acorr-range}
-\frac{1}{2} \leq \frac{\theta}{1+\theta^2} \leq \frac{1}{2} \; .
$$
