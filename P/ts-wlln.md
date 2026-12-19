---
layout: proof
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-12-20 00:22:00

title: "Weak law of large numbers for a covariance-stationary time series"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Time series models"
theorem: "Weak law of large numbers"

sources:
  - authors: "Hamilton, James D."
    year: 1994
    title: "Limit Theorems for Serially Dependent Observations"
    in: "Time Series Analysis"
    pages: "section 7.2, pp. 186-188, Proposition 7.5(a)"

proof_id: "P634"
shortcut: "ts-wlln"
username: "kjpetrykowski"
---


**Theorem:** Let $Y_t$ be a [covariance-stationary time series](/D/ts-stat) with mean $\mu$ and [autocovariances](/D/acov) $\gamma_j = \mathrm{Cov}(Y_t,Y\_{t-j})$. Suppose the autocovariances are absolutely summable, i.e. the sum of their absolute values over non-negative lags is finite:

$$ \label{eq:ts-summable}
\sum_{j=0}^{\infty} |\gamma_j| < \infty \; .
$$

Let the [sample mean](/D/mean-samp) of $n$ consecutive observations be

$$ \label{eq:ts-mean}
\bar{Y}_n = \frac{1}{n}\sum_{t=1}^n Y_t \; .
$$

Then, $\bar{Y}\_n$ [converges in probability](/D/conv-prob) to $\mu$, i.e. for every $\varepsilon>0$,

$$ \label{eq:ts-wlln}
\lim_{n\to\infty}\mathrm{Pr}(|\bar{Y}_n-\mu| \geq \varepsilon) = 0 \; .
$$


**Proof:** By [linearity of the expected value](/P/mean-lin), $\mathrm{E}(\bar{Y}\_n)=n\mu/n=\mu$. Let $V_n=\mathrm{Var}(\bar{Y}\_n)$. Multiplying the [variance of the sample mean](/P/meansamp-varts) by $n$ gives

$$ \label{eq:ts-wlln-var}
\begin{split}
n V_n
&= \gamma_0+\frac{2}{n}\sum_{j=1}^{n-1}(n-j)\gamma_j \\
&= \gamma_0+2\sum_{j=1}^{n-1}\left(1-\frac{j}{n}\right)\gamma_j \; .
\end{split}
$$

For $1 \leq j < n$, the weight $1-j/n$ lies between zero and one. Thus, replacing $\gamma_j$ by $\lvert\gamma_j\rvert$ gives an upper bound. All terms are now non-negative, so we can bound the weights by one and extend the sum to infinity:

$$ \label{eq:ts-wlln-bound}
\begin{split}
n V_n
&\leq \gamma_0+2\sum_{j=1}^{n-1}
      \left(1-\frac{j}{n}\right)|\gamma_j| \\
&\leq \gamma_0+2\sum_{j=1}^{n-1}|\gamma_j| \\
&\leq \gamma_0+2\sum_{j=1}^{\infty}|\gamma_j| = C \; .
\end{split}
$$

By \eqref{eq:ts-summable}, the constant $C$ is finite and independent of $n$. Dividing by $n$ yields $V_n \leq C/n$. Since $\mathrm{E}(\bar{Y}\_n)=\mu$, this also bounds the expected squared error:

$$ \label{eq:ts-wlln-mse}
\mathrm{E}[(\bar{Y}_n-\mu)^2] = V_n \leq \frac{C}{n} \; .
$$

For any $\varepsilon>0$, the absolute error is at least $\varepsilon$ precisely when the squared error is at least $\varepsilon^2$. Applying [Markov's inequality](/P/mark-ineq) to the non-negative random variable $(\bar{Y}\_n-\mu)^2$ with threshold $\varepsilon^2$ gives

$$ \label{eq:ts-wlln-prob}
\begin{split}
&\mathrm{Pr}(|\bar{Y}_n-\mu|\geq\varepsilon) \\
&\quad = \mathrm{Pr}((\bar{Y}_n-\mu)^2\geq\varepsilon^2) \\
&\quad \leq \frac{\mathrm{E}[(\bar{Y}_n-\mu)^2]}{\varepsilon^2} \\
&\quad = \frac{V_n}{\varepsilon^2}
 \leq \frac{C}{n\varepsilon^2} \; .
\end{split}
$$

For each fixed $\varepsilon>0$, the upper bound tends to zero as $n \to \infty$. Since the [probability is non-negative](/D/prob-ax), it also tends to zero. This proves \eqref{eq:ts-wlln} by the [definition of convergence in probability](/D/conv-prob).
