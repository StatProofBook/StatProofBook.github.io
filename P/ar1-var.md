---
layout: proof
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-12 20:25:00

title: "Variance of a stationary first-order autoregressive process"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
theorem: "Variance of a stationary AR(1) process"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Autoregressive Processes"
    in: "Time Series Analysis"
    pages: "section 3.4, pp. 54/56"

proof_id: "P630"
shortcut: "ar1-var"
username: "kjpetrykowski"
---


**Theorem:** Let $Y_t$, $t \in \mathbb{Z}$, be a [covariance-stationary](/D/ts-stat) [first-order autoregressive process](/D/ar1),

$$ \label{eq:ar1}
Y_t = c + \phi Y_{t-1} + \varepsilon_t \; ,
$$

where $c$ and $\phi$ are constants, $\lvert\phi\rvert<1$ and $\varepsilon_t$ is [white noise](/D/wn) with variance $\sigma^2$. Then, the [variance](/D/var) of $Y_t$ is

$$ \label{eq:ar1-var}
\mathrm{Var}(Y_t) = \frac{\sigma^2}{1-\phi^2} \; .
$$


**Proof:** The [mean of the process](/P/ar1-mean) satisfies $\mu = c+\phi\mu$. Subtracting this equality from \eqref{eq:ar1} gives

$$ \label{eq:ar1-center}
Y_t-\mu = \phi(Y_{t-1}-\mu) + \varepsilon_t \; .
$$

Squaring both sides and using [linearity of the expected value](/P/mean-lin), we obtain

$$ \label{eq:ar1-var-expand}
\begin{split}
&\mathrm{E}[(Y_t-\mu)^2]
= \phi^2 \mathrm{E}[(Y_{t-1}-\mu)^2] \\
&\quad + 2\phi \mathrm{E}[(Y_{t-1}-\mu)\varepsilon_t]
       + \mathrm{E}(\varepsilon_t^2) \; .
\end{split}
$$

Since $\mathrm{E}(\varepsilon_t)=0$, the expected product in the middle term is a [covariance](/D/cov). The [covariance of the current noise with past observations](/P/ar1-covnoise) is zero. Applying this result at lag $j=1$ gives

$$ \label{eq:ar1-var-cross}
\begin{split}
\mathrm{E}[(Y_{t-1}-\mu)\varepsilon_t]
&= \mathrm{Cov}(Y_{t-1},\varepsilon_t) \\
&= 0 \; .
\end{split}
$$

By covariance stationarity, $Y_t$ and $Y\_{t-1}$ have the same variance $\gamma_0$. With $\mathrm{E}(\varepsilon_t^2)=\sigma^2$, equation \eqref{eq:ar1-var-expand} becomes

$$ \label{eq:ar1-var-solve}
\begin{split}
\gamma_0 &= \phi^2\gamma_0 + \sigma^2 \; , \\
(1-\phi^2)\gamma_0 &= \sigma^2 \; .
\end{split}
$$

Dividing by $1-\phi^2>0$ proves \eqref{eq:ar1-var}.
