---
layout: proof
mathjax: true

author: "Artemis Data Desk (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-13 03:52:55

title: "Efron-Stein inequality for independent inputs"
chapter: "General Theorems"
section: "Probability theory"
topic: "Variance"
theorem: "Efron-Stein inequality"

sources:
  - authors: "Dey, Partha S. and Satpathi, Siddhartha"
    year: 2019
    title: "Efron-Stein and Poincaré inequalities"
    in: "Concentration Inequalities and Stein's Method"
    pages: "lecture 10"
    url: "https://psdey.web.illinois.edu/math595fa19/lec10.pdf"

proof_id: "P644"
shortcut: "efron-stein"
username: "theyounganimation-rgb"
---


**Theorem:** Let $X=(X_1,\ldots,X_n)$ have [independent](/D/ind) coordinates and let $Z=f(X)$ have finite second moment. Replace $X_i$ by an independent copy $X_i^{\prime}$ independent of $X$, keeping the other coordinates unchanged, and denote the resulting output by $Z^{(i)}$. Then

$$ \label{eq:efron-stein-bound}
\mathrm{Var}(Z)\le \frac12\sum_{i=1}^n \mathrm{E}[(Z-Z^{(i)})^2] \; .
$$

**Proof:** Write $F_i=(X_1,\ldots,X_i)$ and $M_i=\mathrm{E}(Z\mid F_i)$, with $M_0=\mathrm{E}(Z)$. The increments $D_i=M_i-M_{i-1}$ sum to $Z-\mathrm{E}(Z)$. Averaging $M_i$ over $X_i$ gives $M_{i-1}$ by [iterated expectation](/P/mean-tot), so $\mathrm{E}(D_i\mid F_{i-1})=0$. For $j<i$, $D_j$ is fixed given $F_{i-1}$. Thus

$$ \label{eq:efron-stein-orthogonal}
\begin{split}
\mathrm{E}(D_jD_i)&=\mathrm{E}[D_j\mathrm{E}(D_i\mid F_{i-1})]=0 \; , \\
\mathrm{Var}(Z)&=\mathrm{E}\left[\left(\sum_i D_i\right)^2\right]=\sum_i \mathrm{E}(D_i^2) \; .
\end{split}
$$

Let $X_{-i}$ denote all inputs except $X_i$ and put $G_i=\mathrm{E}(Z\mid X_{-i})$. Averaging $G_i$ given $F_i$ first integrates out the missing coordinate in $f$ and then the future coordinates. Independence makes these the same integrals as averaging $f$ given $F_{i-1}$. Hence $\mathrm{E}(G_i\mid F_i)=M_{i-1}$ and

$$ \label{eq:efron-stein-projection}
\begin{split}
\mathrm{E}(D_i^2)&=\mathrm{E}\left[\left(\mathrm{E}(Z-G_i\mid F_i)\right)^2\right] \\
&\le \mathrm{E}[(Z-G_i)^2] \; .
\end{split}
$$

The inequality follows by dropping the nonnegative conditional variance in the [second moment identity](/P/var-mean) and averaging. Given $X_{-i}$, $Z$ and $Z^{(i)}$ are independent with the same conditional law and mean $G_i$. Expanding their squared difference gives

$$ \label{eq:efron-stein-pair}
\begin{split}
\mathrm{E}[(Z-Z^{(i)})^2\mid X_{-i}]&=2\mathrm{E}(Z^2\mid X_{-i})-2G_i^2 \\
&=2\mathrm{E}[(Z-G_i)^2\mid X_{-i}] \; .
\end{split}
$$

Take expectations and substitute into \eqref{eq:efron-stein-projection}. Summing in \eqref{eq:efron-stein-orthogonal} proves \eqref{eq:efron-stein-bound}.
