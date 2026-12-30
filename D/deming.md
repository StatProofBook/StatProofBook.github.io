---
layout: definition
mathjax: true

author: "apolmig"
affiliation: ""
e_mail: ""
date: 2026-12-21 00:59:27

title: "Functional Deming regression model"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Deming regression"
definition: "Definition"

sources:
  - authors: "B. G. Francq and B. B. Govaerts"
    year: 2014
    title: "Hyperbolic confidence bands of errors-in-variables regression lines applied to method comparison studies"
    in: "Journal de la Société Française de Statistique"
    pages: "155(1), pp. 23–45, section 4.1.1"
    url: "https://www.numdam.org/item/JSFS_2014__155_1_23_0/"

def_id: "D261"
shortcut: "deming"
username: "apolmig"
---


**Definition:** In functional Deming regression both coordinates of a pair are measured with error. The unobserved inputs $\xi_i$ are fixed unknown parameters. The true points $(\xi_i,a+b\xi_i)$ lie on a common line, and the measurements for $i=1,\ldots,n$ satisfy

$$ \label{eq:deming-model}
\begin{split}
x_i&=\xi_i+\varepsilon_i,\qquad \varepsilon_i\sim\mathcal{N}(0,\sigma^2),\\
y_i&=a+b\xi_i+\delta_i,\qquad \delta_i\sim\mathcal{N}(0,\lambda\sigma^2).
\end{split}
$$

The $2n$ errors are mutually independent. Here $\sigma^2>0$ is the variance of the horizontal error and the known ratio $\lambda=\mathrm{Var}(\delta_i)/\mathrm{Var}(\varepsilon_i)>0$ specifies the relative vertical error variance. For $\lambda=1$ the [likelihood fit](/P/deming-mle) minimizes squared [perpendicular distances](/P/orthreg-ols) over lines of finite slope.
