---
layout: proof
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-12 19:41:00

title: "Expected value of a stationary first-order autoregressive process"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
theorem: "Expected value of a stationary AR(1) process"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Autoregressive Processes"
    in: "Time Series Analysis"
    pages: "section 3.4, pp. 53-54"

proof_id: "P628"
shortcut: "ar1-mean"
username: "kjpetrykowski"
---


**Theorem:** Let $Y_t$, $t \in \mathbb{Z}$, be a [covariance-stationary](/D/ts-stat) [first-order autoregressive process](/D/ar1),

$$ \label{eq:ar1}
Y_t = c + \phi Y_{t-1} + \varepsilon_t \; ,
$$

where $c$ and $\phi$ are constants, $\lvert\phi\rvert<1$ and $\varepsilon_t$ is [white noise](/D/wn). Then, the [expected value](/D/mean) of $Y_t$ is

$$ \label{eq:ar1-mean}
\mathrm{E}(Y_t) = \frac{c}{1-\phi} \; .
$$


**Proof:** Taking expectations on both sides of \eqref{eq:ar1} and using [linearity of the expected value](/P/mean-lin), we obtain

$$ \label{eq:ar1-mean-expand}
\begin{split}
\mathrm{E}(Y_t)
&= c + \phi \mathrm{E}(Y_{t-1}) + \mathrm{E}(\varepsilon_t) \\
&= c + \phi \mathrm{E}(Y_{t-1}) \; ,
\end{split}
$$

since white noise has mean zero. By covariance stationarity, $Y_t$ and $Y\_{t-1}$ have the same mean $\mu$. Thus, \eqref{eq:ar1-mean-expand} gives

$$ \label{eq:ar1-mean-solve}
\begin{split}
\mu &= c + \phi\mu \; , \\
\mu - \phi\mu &= c \; , \\
(1-\phi)\mu &= c \; .
\end{split}
$$

Since $\lvert\phi\rvert<1$, we can divide by $1-\phi$ to obtain \eqref{eq:ar1-mean}.
