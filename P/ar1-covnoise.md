---
layout: proof
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-12 20:03:00

title: "Covariance of a stationary first-order autoregressive process with future noise"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
theorem: "Covariance of past observations and current noise in an AR(1) process"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Autoregressive Processes"
    in: "Time Series Analysis"
    pages: "section 3.4, pp. 54/56"

proof_id: "P629"
shortcut: "ar1-covnoise"
username: "kjpetrykowski"
---


**Theorem:** Let $Y_t$ be a [covariance-stationary](/D/ts-stat) [first-order autoregressive process](/D/ar1) defined for every integer time $t$,

$$ \label{eq:ar1}
Y_t = c + \phi Y_{t-1} + \varepsilon_t \; ,
$$

where $c$ and $\phi$ are constants, $\lvert\phi\rvert<1$ and $\varepsilon_t$ is [white noise](/D/wn) with variance $\sigma^2$. Then, the noise $\varepsilon_t$ added at time $t$ has zero [covariance](/D/cov) with every earlier observation $Y\_{t-j}$:

$$ \label{eq:ar1-covnoise}
\mathrm{Cov}(Y_{t-j},\varepsilon_t) = 0 \; , \quad j=1,2,\ldots \; .
$$


**Proof:** Fix the time $t$. For $j\geq 1$, the white noise assumption gives zero covariance between $\varepsilon_t$ and the earlier noise term $\varepsilon\_{t-j}$. To see why the same holds for $Y\_{t-j}$, we work backwards through the earlier observations.

By covariance stationarity, all observations have the same mean $\mu$ and variance $\gamma_0$. Let $b_j$ denote the covariance we want to calculate. Since $\varepsilon_t$ has mean zero,

$$ \label{eq:ar1-b}
\begin{split}
b_j &= \mathrm{Cov}(Y_{t-j},\varepsilon_t) \\
    &= \mathrm{E}[(Y_{t-j}-\mu)\varepsilon_t] \; .
\end{split}
$$

The [mean of the process](/P/ar1-mean) satisfies $\mu=c+\phi\mu$. Writing \eqref{eq:ar1} at time $t-j$ and then subtracting this mean gives

$$ \label{eq:ar1-earlier}
\begin{split}
Y_{t-j} &= c + \phi Y_{t-j-1} + \varepsilon_{t-j} \; , \\
Y_{t-j}-\mu &= \phi(Y_{t-j-1}-\mu) + \varepsilon_{t-j} \; .
\end{split}
$$

We multiply the second equality by $\varepsilon_t$ and take expectations. By [linearity of the expected value](/P/mean-lin), we obtain

$$ \label{eq:ar1-b-recur}
\begin{split}
b_j &= \phi\,\mathrm{E}[(Y_{t-j-1}-\mu)\varepsilon_t] \\
    &\quad + \mathrm{E}(\varepsilon_{t-j}\varepsilon_t) \\
    &= \phi b_{j+1} + 0 \; .
\end{split}
$$

The first expectation equals $b\_{j+1}$, since $t-j-1=t-(j+1)$. The second is zero by the [white noise property](/D/wn), since $t-j$ and $t$ are distinct.

In \eqref{eq:ar1-b-recur}, the noise term stays at time $t$, while the observation moves back one time step. Each step introduces another factor of $\phi$. Since the process is defined at every integer time, we can take any number of steps $m=1,2,\ldots$:

$$ \label{eq:ar1-b-iter}
\begin{split}
b_j &= \phi b_{j+1} \\
    &= \phi(\phi b_{j+2}) = \phi^2 b_{j+2} \\
    &= \ldots = \phi^m b_{j+m} \; .
\end{split}
$$

Since $\lvert\phi\rvert<1$, the factor $\phi^m$ tends to zero as $m$ increases. The lag $j+m$ also increases, so we need a bound on $\lvert b\_{j+m}\rvert$ that holds for every $m$.

Let $U=Y\_{t-j-m}-\mu$ and $V=\varepsilon_t$. Both variables have mean zero, so their expected squares equal their variances, $\gamma_0$ and $\sigma^2$, respectively. Neither variance depends on $m$.

Expanding $(\lvert U\rvert-\lvert V\rvert)^2\geq 0$ gives $2\lvert UV\rvert\leq U^2+V^2$. Since both expected squares are finite, $\mathrm{E}(\lvert UV\rvert)$ is finite as well. By the [Cauchy-Schwarz inequality](/P/mean-prodsqr), the square of the covariance is bounded by the product of the two variances:

$$ \label{eq:ar1-b-bound}
\begin{split}
b_{j+m}^2 &= [\mathrm{E}(UV)]^2 \\
&\leq \mathrm{E}(U^2)\,\mathrm{E}(V^2) \\
&= \mathrm{Var}(Y_{t-j-m})\,\mathrm{Var}(\varepsilon_t) \\
&= \gamma_0 \sigma^2 \; .
\end{split}
$$

Squaring \eqref{eq:ar1-b-iter} and using \eqref{eq:ar1-b-bound} gives

$$ \label{eq:ar1-b-limit}
0 \leq b_j^2 = \phi^{2m}b_{j+m}^2
  \leq \phi^{2m}\gamma_0\sigma^2 \; .
$$

For a fixed lag $j$, the number $b_j^2$ stays the same as $m$ increases. If it were positive, the upper bound would eventually fall below it, since the bound tends to zero. Thus, $b_j^2=0$ and hence $b_j=0$, which proves \eqref{eq:ar1-covnoise}.
