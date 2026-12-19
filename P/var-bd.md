---
layout: proof
mathjax: true

author: "Artemis Data Desk (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-13 03:51:36

title: "Sharp bounds on variance from the range and mean"
chapter: "General Theorems"
section: "Probability theory"
topic: "Variance"
theorem: "Bhatia-Davis inequality"

sources:
  - authors: "Bhatia, Rajendra and Davis, Chandler"
    year: 2000
    title: "A Better Bound on the Variance"
    in: "The American Mathematical Monthly"
    pages: "vol. 107, no. 4, pp. 353-357"
    doi: "10.1080/00029890.2000.12005203"

proof_id: "P640"
shortcut: "var-bd"
username: "theyounganimation-rgb"
---


**Theorem:** Suppose $a\le X\le b$ [almost surely](/D/almost-sure), where $a<b$ are finite. Write $\mu=\mathrm{E}(X)$. Then the [variance](/D/var) satisfies

$$ \label{eq:var-bd-bounds}
\mathrm{Var}(X)\le (b-\mu)(\mu-a)\le\frac{(b-a)^2}{4} \; .
$$

The first bound is attained exactly for distributions supported on the two endpoints, allowing all mass at one endpoint. The last bound on the variance is attained exactly for equal mass at the two endpoints.

**Proof:** Measure the distance from $X$ to each endpoint. The product of these distances is nonnegative. By [linearity](/P/mean-lin) and the [variance identity](/P/var-mean),

$$ \label{eq:var-bd-slack}
\begin{split}
\mathrm{E}[(b-X)(X-a)]&=(a+b)\mu-ab-\mathrm{E}(X^2) \\
&=(a+b)\mu-ab-\mu^2-\mathrm{Var}(X) \\
&=(b-\mu)(\mu-a)-\mathrm{Var}(X) \; .
\end{split}
$$

This proves the first inequality. The product has mean zero precisely when $(b-X)(X-a)=0$ almost surely. Indeed, if a nonnegative variable is positive with positive probability, it exceeds $1/n$ with positive probability for some positive integer $n$, so its expectation is positive.

For the second bound, completing the square in $\mu$ gives

$$ \label{eq:var-bd-center}
(b-\mu)(\mu-a)=\frac{(b-a)^2}{4}-\left(\mu-\frac{a+b}{2}\right)^2 \; .
$$

Both gaps vanish precisely when $X$ is supported on the endpoints and has midpoint mean. If $p=\mathrm{Pr}(X=b)$, this requires $a+(b-a)p=(a+b)/2$, or $p=1/2$. More generally, $p=(\mu-a)/(b-a)$ realizes the first bound at any prescribed mean in $[a,b]$.
