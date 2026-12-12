---
layout: proof
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-12 20:50:00

title: "Autocorrelation of a stationary first-order autoregressive process"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
theorem: "Autocorrelation of a stationary AR(1) process"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Autoregressive Processes"
    in: "Time Series Analysis"
    pages: "section 3.4, pp. 54/56"

proof_id: "P631"
shortcut: "ar1-acorr"
username: "kjpetrykowski"
---


**Theorem:** Let $Y_t$, $t \in \mathbb{Z}$, be a [covariance-stationary](/D/ts-stat) [first-order autoregressive process](/D/ar1),

$$ \label{eq:ar1}
Y_t = c + \phi Y_{t-1} + \varepsilon_t \; ,
$$

where $c$ and $\phi$ are constants, $\lvert\phi\rvert<1$ and $\varepsilon_t$ is [white noise](/D/wn) with variance $\sigma^2>0$. Then, for $j=1,2,\ldots$, the [autocorrelation](/D/acorr) is given by

$$ \label{eq:ar1-acorr}
\rho_0 = 1 \; , \quad \rho_j = \rho_{-j} = \phi^j \; .
$$


**Proof:** Let $\mu$ be the [mean of the process](/P/ar1-mean) and let $\gamma_j=\mathrm{Cov}(Y_t,Y\_{t-j})$ be the [autocovariance](/D/acov) at lag $j$. Subtracting $\mu=c+\phi\mu$ from \eqref{eq:ar1}, we have

$$ \label{eq:ar1-center}
Y_t-\mu = \phi(Y_{t-1}-\mu) + \varepsilon_t \; .
$$

For $j \geq 1$, multiply both sides by $Y\_{t-j}-\mu$ and use [linearity of the expected value](/P/mean-lin):

$$ \label{eq:ar1-product}
\begin{split}
\gamma_j
&= \mathrm{E}[(Y_t-\mu)(Y_{t-j}-\mu)] \\
&= \phi \,\mathrm{E}[(Y_{t-1}-\mu)(Y_{t-j}-\mu)] \\
&\quad + \mathrm{E}[(Y_{t-j}-\mu)\varepsilon_t] \; .
\end{split}
$$

Since $Y\_{t-1}$ and $Y\_{t-j}$ have mean $\mu$ and $\varepsilon_t$ has mean zero, the two expected products in \eqref{eq:ar1-product} are [covariances](/D/cov). The first has lag $(t-1)-(t-j)=j-1$. For $j \geq 1$, the [covariance of $Y\_{t-j}$ with the current noise term](/P/ar1-covnoise) is zero. Thus,

$$ \label{eq:ar1-products}
\begin{split}
\gamma_j
&= \phi\,\mathrm{Cov}(Y_{t-1},Y_{t-j}) \\
&\quad + \mathrm{Cov}(Y_{t-j},\varepsilon_t) \\
&= \phi\gamma_{j-1} + 0 \; .
\end{split}
$$

Starting with $\gamma_0$, the first two applications of \eqref{eq:ar1-products} give

$$ \label{eq:ar1-recur}
\begin{split}
\gamma_1 &= \phi\gamma_0 \; , \\
\gamma_2 &= \phi\gamma_1 = \phi^2\gamma_0 \; .
\end{split}
$$

Each increase in lag by one multiplies the preceding autocovariance by $\phi$. After $j$ steps,

$$ \label{eq:ar1-acov}
\gamma_j=\phi^j\gamma_0 \; .
$$

The [variance of the process](/P/ar1-var) is $\gamma_0=\sigma^2/(1-\phi^2)>0$. Thus, $\rho_0=\gamma_0/\gamma_0=1$ and, for $j \geq 1$,

$$ \label{eq:ar1-acorr-result}
\rho_j = \frac{\gamma_j}{\gamma_0}
       = \frac{\phi^j\gamma_0}{\gamma_0} = \phi^j \; .
$$

Finally, $\rho\_{-j}=\rho_j$ by [symmetry of the autocovariance](/P/acov-symm).
